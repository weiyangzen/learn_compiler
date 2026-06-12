# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc_constants.h

## Purpose
`bnx2fc_constants.h` defines firmware HSI constants for FCoE flows: HSI version numbers, KWQ/KCQ opcodes and statuses, task states/types, timer resolutions, connection/hash limits, and firmware error-code numbers.

## Important APIs/Data Structures
The file contains preprocessor constants only. Key groups are:

- HSI versioning: `FCOE_HSI_MAJOR_VERSION`, `FCOE_HSI_MINOR_VERSION`.
- Firmware work/completion opcodes: `FCOE_KWQE_OPCODE_*` and `FCOE_KCQE_OPCODE_*`.
- Completion status values: `FCOE_KCQE_COMPLETION_STATUS_*`.
- CQE classifications: `FCOE_PENDING_CQE_TYPE`, `FCOE_UNSOLIC_CQE_TYPE`, and unsolicited subtypes.
- Timer constants: E_D_TOV and REC timer resolutions and default wraparound values.
- Task constants: TX/RX task states, task types, device types, and FC class types.
- FCoE protocol limits: Ethernet type, hash table row size, cached T2 entries, session log count, ABTS payload size.
- Error code constants for slow path, XFER, FCP response/data, middle path, ABTS, common, unsolicited, read/write task, and timer failures.

## Control Flow
There is no executable control flow. Other files compare firmware completion opcodes/statuses against these constants, fill KWQE headers with opcode/layer/version values, set task-context states, and interpret firmware error bitmaps.

## Dependencies
The header is self-contained. It is included by `bnx2fc.h`, which makes these constants available to the driver implementation files.

## Integration Points
Integration points include:

- `bnx2fc_hwi.c` firmware initialization, session offload/enable/disable/destroy, KCQ dispatch, task initialization, and completion interpretation.
- `bnx2fc_fcoe.c` resource sizing and firmware lifecycle decisions through shared `bnx2fc.h` constants.
- `bnx2fc_els.c` recovery behavior when task state and error reporting drive REC/SRR/ABTS/cleanup decisions.

## Risks
These numeric values are firmware protocol ABI. Changing opcodes, version numbers, task state values, or error-code assignments without firmware agreement can make initialization fail or cause completions to be misrouted. Some constants encode hardware timing units, so incorrect values alter timeout behavior in firmware-managed recovery.

## Test/Build Signals
Compile-time signal is that all `bnx2fc` objects build. Runtime signals include successful HSI version negotiation, valid KCQE opcode/status dispatch, correct task completion states, and meaningful firmware error reporting. There are no direct tests in this constants header.
