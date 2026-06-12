# Research: sources/linux/drivers/infiniband/hw/irdma/icrdma_hw.h

## Purpose
`icrdma_hw.h` defines generation 2 ice RDMA hardware register offsets, CQP bitfield masks/shifts, doorbell offsets, and core capability constants used by `icrdma_hw.c`.

## Important APIs/Data Structures
- PF and VF register offset macros cover CQP, CQ, AEQ, WQE allocation, dynamic interrupt control, VSI PE control, HMC invalidation, critical error, and interrupt rate registers.
- `ICRDMA_*` mask/shift macros define CCQP status, STAG PDID, CQ CEQID/CQID, FPM CQ count, and HMC function id fields.
- `enum icrdma_device_caps_const` defines stats count, IRD/ORD limits, minimum WQ size, and push page count.
- `icrdma_init_hw()` is declared for the common generation selection path.

## Control Flow
The header has no executable control flow. Its constants are loaded into arrays by `icrdma_hw.c`, which then populates `struct irdma_sc_dev` register, mask, shift, and capability fields.

## Dependencies
The file includes `irdma.h` for common register enums, bit macros, hardware attribute structures, and shared generation declarations. It depends on Linux bitfield macros being available in the including context.

## Integration Points
`icrdma_hw.c` is the direct consumer. `icrdma_if.c` drives the gen2 probe path that ultimately requires these constants for common hardware initialization. `hw.c` uses the initialized register pointers and masks for CQP, CEQ, AEQ, and HMC work.

## Risks
This is hardware ABI data; wrong offsets or field masks can break queue programming, CQP status decoding, doorbell writes, and HMC/FPM commits. The duplicate `VFPE_CQARM1` define is harmless if identical but can obscure future edits.

## Test/Build Signals
Build failures would expose missing shared definitions or macro conflicts. Runtime validation is through gen2 probe, interrupt routing, CQP command completion, statistics collection, and resource sizing behavior.
