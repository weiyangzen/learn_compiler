# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_regs.h

## Purpose
This auto-generated header defines the top-level control and status registers for the first Gaudi2 rotator engine (`ROT0`). It sits above the descriptor block and queue manager, exposing engine mode, completion queues, error handling, buffer/scoreboard tuning, interrupt state, and basic QMAN coordination.

## Important APIs/data structures
The register map naturally groups into:
- Engine/completion setup: `KMD_MODE`, `CPL_QUEUE_*`, `CPL_MSG_THRESHOLD`, `CPL_MSG_AXI`, `AXI_WB`.
- Error handling: `ERR_CFG`, `ERR_STATUS`.
- Writeback controller: `WBC_*`.
- Read/scoreboard buffering: `RSB_*` and `MRSB_*`.
- Interrupt and halt state: `MSS_HALT`, `MSS_SEI_STATUS`, `MSS_SEI_MASK`, `MSS_SPI_STATUS`, `MSS_SPI_MASK`, `MSS_STS`.
- Misc controls: `DISABLE_PAD_CALC`, `QMAN_CFG`, `CLK_EN`.

No functions, enums, or masks are defined in this file.

## Control flow
The file itself is declarative. Inferred runtime flow:
1. Configure engine mode and completion queue/message destinations.
2. Tune writeback and scoreboard limits before submitting descriptors.
3. Optionally configure interaction with QMAN using `QMAN_CFG`.
4. Poll or service error and interrupt status during execution.

The presence of both `RSB` and `MRSB` suggests separate internal buffering paths, likely for regular and mesh-related traffic.

## Dependencies
- Paired with `rot0_masks.h` for field-level access.
- Works with `rot0_desc_regs.h` for per-job descriptor programming.
- Connects to `rot0_qm_regs.h` through `QMAN_CFG` and shared completion behavior.

## Integration points
- Driver initialization can use this block to establish completion delivery and AXI policy.
- Runtime fault handling can read `ERR_STATUS`, halt state, and interrupt summaries here before drilling into descriptor or QMAN-specific diagnostics.
- Performance tuning can adjust outstanding limits and rate limiters in WBC/RSB/MRSB.

## Risks
- Completion queue addressing spans multiple registers and interacts with AXI attributes, so misconfiguration can silently lose completions.
- The header exposes summary-level engine control but not per-field semantics; consumers must rely on `rot0_masks.h` or external documentation.
- Top-level halt and interrupt state likely gates lower-level progress, so incorrect mask programming can make the engine appear stuck.

## Test/build signals
- Build signal: macro header with a compact, coherent engine-level register map.
- Runtime signal: expected behavior includes valid completion traffic, sensible buffer occupancy values, and clear error summaries when descriptor execution fails.
