# Research: sources/linux/drivers/interconnect/qcom/bcm-voter.c

## Purpose
`bcm-voter.c` implements Qualcomm RPMH Bus Clock Manager voter devices. It aggregates BCM votes from RPMH interconnect providers, generates TCS command batches, and sends active, wake, and sleep votes to RPMH.

## Important APIs/Data Structures
Private `struct bcm_voter` stores the RPMH device, OF node, lock, commit list, wake/sleep list, global list node, and `tcs_wait` bucket mask. Exported APIs are `of_bcm_voter_get()`, `qcom_icc_bcm_voter_add()`, and `qcom_icc_bcm_voter_commit()`. It operates on `struct qcom_icc_bcm` and `struct qcom_icc_node` from `icc-rpmh.h`.

## Control Flow
Provider drivers obtain a voter by matching `qcom,bcm-voters` phandles. BCMs needing updates are queued with `qcom_icc_bcm_voter_add()`. Commit aggregates each queued BCM, sorts by VCD, generates AMC commands, invalidates RPMH, writes active-only batches, then conditionally emits wake and sleep batches for BCMs whose wake/sleep votes differ.

## Dependencies
The file depends on RPMH APIs (`rpmh_write_batch()`, `rpmh_invalidate()`), TCS command structures, command DB-derived BCM metadata from RPMH interconnect code, list sorting, OF parsing, and platform driver support.

## Integration Points
RPMH SoC descriptor drivers select `INTERCONNECT_QCOM_BCM_VOTER` and use BCM arrays through the RPMH provider implementation. The voter binds to `qcom,bcm-voter` OF nodes.

## Risks
Batch construction must avoid splitting BCMs in the same VCD before the commit bit; mistakes would leave resources uncommitted. Vote calculations saturate TCS fields and use minimum one-unit votes for small nonzero requests, which can affect power. Wake/sleep list persistence is stateful and relies on correct list initialization in BCM descriptors.

## Test/Build Signals
Build requires RPMH and TCS headers. Runtime errors appear as AMC, WAKE, or SLEEP RPMH request failures. Hardware validation should check both normal bandwidth changes and low-power transition votes.
