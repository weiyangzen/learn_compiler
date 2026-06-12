# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mmu_regs.h

## Purpose
This auto-generated header defines the MMIO register addresses for the Goya `MMU` block. It is the address map used by driver code to enable translation, tune request ordering, inspect initialization state, and capture MMU faults.

## Important APIs/data structures
The file exports a small, focused set of register-offset macros.

- `mmMMU_INPUT_FIFO_THRESHOLD`: source-specific ingress threshold control.
- `mmMMU_MMU_ENABLE`: global MMU enable register.
- `mmMMU_FORCE_ORDERING` and `mmMMU_FEATURE_ENABLE`: ordering and feature toggles.
- `mmMMU_VA_ORDERING_MASK_31_7` and `_49_32`: address ordering-mask registers.
- `mmMMU_LOG2_DDR_SIZE`, `mmMMU_SCRAMBLER`, `mmMMU_MEM_INIT_BUSY`: memory topology and initialization state.
- `mmMMU_SPI_MASK`, `mmMMU_SPI_CAUSE`: event/interrupt signaling.
- `mmMMU_PAGE_ERROR_CAPTURE*` and `mmMMU_ACCESS_ERROR_CAPTURE*`: fault-address capture registers.

## Control flow
There is no executable control flow in the header. The typical usage path is:

1. Configure thresholds, ordering, and optional features.
2. Enable the MMU.
3. Observe initialization and interrupt/fault registers during runtime.
4. Read fault-capture registers when translation or access errors occur.

## Dependencies
- Field masks from `mmu_masks.h`.
- MMIO access helpers and higher-level MMU management code.
- The hardware MMU implementation and its page-table contract.

## Integration points
- Global memory-management setup for the accelerator.
- Interacts with every engine named in the threshold/ordering controls, including MME and TPC traffic.
- Supplies the low-level fault telemetry that upper layers would use for logging, reset, or recovery decisions.

## Risks
- Address-only macros offer no help with field encoding or sequencing mistakes.
- MMU programming bugs can impact all clients simultaneously, making this a high-blast-radius interface despite the header’s small size.
- The split fault-capture registers require careful coordinated reads in callers.
- Since the file is generated, any hardware-spec mismatch should be resolved upstream in generation inputs.

## Test/build signals
- Compile-time validation is limited to symbol lookup.
- Runtime validation centers on successful MMU enablement, sane init-busy transitions, and useful fault-address capture when errors are induced.
- The compact register set suggests most correctness burden lies in integration tests and hardware bring-up rather than static verification.
