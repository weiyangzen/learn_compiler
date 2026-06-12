# Research: sources/linux/drivers/infiniband/hw/irdma/i40iw_hw.h

## Purpose
`i40iw_hw.h` defines generation 1 i40e RDMA register offsets, field masks/shifts, doorbell offsets, queue interrupt constants, and device capability constants used by `i40iw_hw.c`.

## Important APIs/Data Structures
- Register macros cover PF/VF CQP, CQ, AEQ, WQE allocation, interrupt, HMC invalidation, PE status, critical error, and statistics registers.
- Field definitions such as `I40E_CQPSQ_STAG_PDID`, `I40E_CQPSQ_CQ_CEQID`, and `I40E_COMMIT_FPM_CQCNT` feed common mask/shift tables.
- `enum i40iw_device_caps_const` defines max SGE/read SGE, inline size, IRD/ORD, WQ entries, PDs, stats count, CQ size, message size, and minimum WQ size.
- `i40iw_init_hw()` is declared as the file's only function export.

## Control Flow
The header itself has no runtime control flow. Its macros are consumed by `i40iw_hw.c` to build register arrays and configure gen1 interrupt, doorbell, and stat behavior. Capability constants are assigned into `struct irdma_hw_attrs` during hardware initialization.

## Dependencies
The header depends on common Linux bit macros such as `GENMASK`, `GENMASK_ULL`, and `BIT_ULL`, available through the including files. It also depends on common IRDMA constants such as `IRDMA_SQ_RSVD` for `I40IW_MAX_QP_WRS`.

## Integration Points
`i40iw_hw.c` is the primary consumer. `i40iw_if.c` includes this header while filling gen1 device information. The common `irdma.h` register enum provides the positional contract used to map these offsets into `dev->hw_regs`.

## Risks
This header encodes fixed hardware ABI values. Any incorrect offset, field width, or queue constant can break interrupt routing, CQP completion handling, stats reads, or resource sizing. The register array in `i40iw_hw.c` assumes these macros are stable and ordered correctly.

## Test/Build Signals
Build errors would surface missing bit macros or stale constants. Runtime validation is indirect: gen1 probe, CEQ/AEQ interrupts, CQP command completion, and statistics collection rely on these definitions being correct.
