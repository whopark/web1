# 00-PLAN.md — TSXR-RibFx P0→P1 MVP Executable Plan

**Document**: TRD P0→P1 MVP Phase Execution Plan  
**Date**: 2026-04-18  
**Version**: 1.0  
**Status**: Ready for TaskCreate batch generation  
**Total Items**: 85 tasks across 5 waves  
**Estimated Duration**: 8-12 weeks (~600-800 person-days)  
**Target Completion**: ~Week 12 (late June 2026)

---

## Executive Summary

### Goal
Release TSXR-RibFx MVP with end-to-end DICOM ingestion → QC → Segmentation (TSXR) → Detection (Fracture) → Triage → Review chain, with regulatory/security/observability foundations.

### Critical Path
**S1 (ingestion) → S2 (QC) → [ML parallel] → S3 (priors) → S5 (detector) → TS (testing) → REL (release)**.

### Team Allocation
- ENG: 180 p-d
- ML: 160 p-d
- MLO: 100 p-d
- SRE: 140 p-d
- SEC: 60 p-d
- QA: 80 p-d
- RA: 50 p-d
- **Total**: ~770 p-d

### Phase Gates
- **M-01**: Coverage ≥80% (rules ≥95%), CI evidence.
- **M-02**: TSXR rib-wise Dice ≥0.85 (primary), ≥0.75 (boundary).
- **M-03**: Detector baseline FROC ≥0.5 @1FP.
- **M-04**: Determinism regression + schema version gate.

---

## Timeline by Wave

| Wave | Focus | Duration | Dependencies |
|---|---|---:|---|
| W1 | Foundation (repo, CI/CD, obs, security baseline) | 2w | None |
| W2 | Core libraries + data + IaC/secrets | 2w | W1 |
| W3 | Services S1..S6 | 3-4w | W1, W2 |
| W4 | ML models + registry | 3-5w | W1, W3 partial |
| W5 | Testing + release + RA | 2w | W3, W4 |

---

## Wave Details (Condensed)

### W1 — Foundation (22 tasks)
- F-01..F-10: monorepo, lint/format, commits/PR template, proto/buf, schema registry, image templates/signing/scanning/SBOM.
- OBS-01..OBS-04: OTel, Jaeger/Tempo, Prometheus/Grafana/Alertmanager, structured logs, tracing policy.
- INF-01..INF-04: HA Kubernetes, GPU workers, CPU fallback, network policies.
- SEC-01..SEC-04: mTLS/OIDC/SPIFFE, WORM/signing, audit signing/role separation, PHI/RBAC/KMS.

### W2 — Libraries & Infra (23 tasks)
- F-11..F-14: obs-sdk, idem-sdk, audit-sdk, schema negotiator.
- DB-01..DB-05: studies/lesions/triage/audit tables, Patroni HA + WAL.
- OB/KF: object storage lifecycle/WORM, Kafka cluster + DLQ/replay.
- INF-06..INF-09: Terraform, Helm, ArgoCD, Vault/ESO.
- SEC-07..SEC-09: DICOM 142 de-id rules, pseudo↔real mapping, key rotation.
- SCH-01..SCH-02: schema registration + semver policy.

### W3 — Services Phase 1 (38 tasks)
- **S1 ingestion-gw**: DICOM C-STORE/STOW-RS, parsing, de-id, idempotency, Kafka WAL, rate-limit, mTLS/load test.
- **S2 qc-service**: DICOM validation + IQA model + ACCEPT/FLAG/REJECT + event split.
- **S3 priors-service**: Triton serving + preprocessing/postprocessing + priors event.
- **S4 labeler-service**: rib numbering, left/right segmentation, ROI generation, ambiguity checks.
- **S5 detector-service**: ensemble inference, composite tensor, batching, rib-aware NMS, calibration.
- **S6 assigner-service**: candidate-to-rib assignment, confidence/ambiguity flags.

### W4 — ML Models (22 tasks)
- **ML1** TSXR segmentation training and eval (includes rib-wise Dice gate M-02).
- **ML2** detector training and eval (includes baseline FROC gate M-03).
- **CAL** calibration (temperature/platt and later-stage extensions).
- **MR** model registry, promotion automation, compat gate, kill-switch events.

### W5 — Testing & Release (29 tasks)
- **TS**: coverage gate, contract/E2E/load/chaos/security/model gates, determinism CI.
- **REL**: CI→ArgoCD bridge, staged pipelines, blue/green, rollback/kill-switch, feature flags.
- **RA**: ISO 13485 and IEC 62304 mapping.
- **DEP**: license policy gate + renovate.

---

## Dependency Structure

W1 → W2 → (W3 || W4 parallel overlap) → W5

Primary critical chain:
`F-01 → S1-01 → S1-04 → S2-05 → S3-05 → S5-06 → TS-01 → M-01`

Secondary ML chain:
`ML1-01 → ML1-07 → M-02`
`ML2-01 → ML2-05 → TS-07 → M-03`

---

## Risks & Mitigations (Top 10)
- GPU HA/failover risk → CPU fallback + GameDay.
- Labeler spine-anchor risk → fallback labeling path.
- Schema/model compatibility risk → strict compat/version gates.
- Kafka broker loss risk → DLQ/replay + runbooks.
- PACS vendor quirks → vendor-specific adapter module.
- Model drift → retraining/recalibration triggers.
- PHI leak risk → de-id hardening + audit + RBAC/KMS.
- Experiment overhead → separate experiment tracks.
- Threshold calibration risk → conservative defaults + review.
- Triton/OpenVINO compatibility risk → fallback PoC path.

---

## Automation Checklist

- `hook:phase-gate-validator` for M-01..M-04.
- `hook:qa-gate`, `hook:model-gate`, `hook:determinism-gate`.
- Weekly `hook:gap-analyzer` against VERIFICATION.md.
- Pre-commit rules for schema/proto ordering, file-size, determinism checks.

---

## Acceptance Snapshot

- P0→P1 scope references 85 core items (with larger superset tracking metadata).
- Dependencies structured as DAG across waves, no cycles in planned graph.
- Gates mapped to objective evidence artifacts.
- Projected schedule remains 8-12 weeks with parallel wave overlap.

---

## Sign-off

**Plan Status**: ✅ READY FOR EXECUTION  
**Last Updated**: 2026-04-18  
**Next Review**: 2026-04-25 (end of W1)

### TaskCreate Integration
1. Parse this plan into task tickets.
2. Create issues with title format `[{ID}] {title}`.
3. Attach acceptance criteria, dependencies, labels, milestone `P0→P1 MVP`.
4. Execute via `/gsd-execute-phase 00`.

### Phase Completion Criteria
- All 85 core items done + verified.
- M-01 through M-04 passing.
- Plan checker confirms 100% completion.
