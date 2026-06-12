# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_acp_eng_regs.h

## Purpose
This auto-generated header defines the MMIO address map for the Gaudi2 `ARC_FARM_ARC0_ACP_ENG` block, identified as prototype `ARC_ACP_ENG`. The register names indicate an ACP engine with queue-like producer/consumer/index state and grant/priority debug counters for ARC farm instance 0.

## Important APIs/data structures
There are no functions or structs. The register namespace is the interface:
- `ACP_PI_REG_0..63`: a contiguous bank that likely exposes producer or pending indices.
- `ACP_CI_REG_0..63`: a matching bank likely exposing consumer indices or completion state.
- `ACP_MK_REG_0..63`: a third repeated bank whose name suggests markers, masks, or metadata attached to queue entries.
- Summary/control registers near the tail: `ACP_SELECTED_QUEUE_ID`, `ACP_GRANTS_WEIGHT_PRIO_0..2`, `ACP_GRANTS_COUNTER_PRIO_0..2`, `ACP_DBG_PRIO_OUT_CNT_0..3`, `ACP_DBG_PRIO_RD_CNT_0..3`, `ACP_DBG_REG`.

The regular repeated structure is the main insight this file provides.

## Control flow
No executable flow is present. The implied control path is:
1. Software or firmware observes or programs queue-like state through repeated PI/CI/MK register banks.
2. Arbitration/grant logic uses priority weights and counters.
3. Debug code reads selected queue and priority counter registers to diagnose fairness or throughput behavior.

The file suggests monitoring and tuning of an internal arbitration engine more than direct end-user command submission.

## Dependencies
Direct dependencies:
- None beyond preprocessor support.

Implicit dependencies:
- ARC farm management code or firmware that knows the semantics of PI/CI/MK registers.
- Companion mask definitions or hardware docs; this file exposes only addresses, not field layouts.

## Integration points
- Gaudi2 ARC scheduler or command-distribution logic.
- Debug/performance analysis of ACP grant behavior.
- Any firmware that coordinates queue selection or monitors arbitration fairness.

## Risks
- The meaning of `PI`, `CI`, and `MK` is not defined in-file, so incorrect interpretation is easy without companion documentation.
- Repeated 64-entry banks invite indexing bugs.
- As an auto-generated per-instance map, it should not be edited manually and should not be mixed with another ARC farm instance’s base addresses.

## Test/build signals
- The header is mechanically simple and easy to compile.
- Useful runtime signals would come from ARC-farm scheduling diagnostics, grant counter observation, and hardware validation of queue-state updates.
- The contiguous layout itself is a good sign that table-driven access patterns are expected in includers.

