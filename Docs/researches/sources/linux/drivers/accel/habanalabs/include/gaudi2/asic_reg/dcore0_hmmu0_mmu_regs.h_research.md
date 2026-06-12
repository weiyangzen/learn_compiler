# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_mmu_regs.h

## Purpose
This header maps the `DCORE0_HMMU0_MMU` MMIO bank, the main MMU control/fault/status register surface for HMMU0.

## Important APIs/data structures
- Global policy registers: `mmDCORE0_HMMU0_MMU_MMU_ENABLE`, `FORCE_ORDERING`, `FEATURE_ENABLE`, `VA_ORDERING_MASK_*`, `LOG2_DDR_SIZE`, `SCRAMBLER`.
- Fault/interrupt capture: `SPI_SEI_MASK`, `SPI_SEI_CAUSE`, `PAGE_ERROR_CAPTURE*`, `ACCESS_ERROR_CAPTURE*`, `INTERRUPT_CLR`, `INTERRUPT_MASK`, `SPI_CAUSE_CLR`.
- Capacity and bypass: `PIPE_CREDIT`, `MMU_BYPASS`, `STATIC_MULTI_PAGE_SIZE`, `CORE_SEP_CACHE_RNG`, `CORE_SEP_SLICE_CRDT`, `TOTAL_SLICE_CREDIT`.
- Fault IDs: `PAGE_FAULT_ID_*`, `PAGE_ACCESS_ID_*`, `MMU_SRC_NUM`.
- Address-range arrays: secure and privileged min/max registers over eight slots each.
- Illegal/RAZWI capture: `ILLEGAL_ADDR_*`, `RAZWI_WRITE_*`, `RAZWI_READ_*`, `RAZWI_ADDR_*`.
- Address span: `0x408000C` through `0x4080324`, 107 registers.

## Control flow
The bank supports:
1. MMU initialization and feature selection.
2. Protected-range and privilege-window setup.
3. Steady-state fault monitoring and capture.
4. Post-fault analysis using captured IDs, offending addresses, and RAZWI state.

## Dependencies
- Field encodings come from `dcore0_hmmu0_mmu_masks.h`.
- STLB/cache control is separated into `dcore0_hmmu0_stlb_regs.h`.
- Consumed by HMMU initialization and ISR code.

## Integration points
- Virtual-memory subsystem bring-up for Gaudi2.
- Kernel fault handlers that decode page/access faults and illegal accesses.
- Debug dumps for MMU state after DMA or compute faults.

## Risks
- Fault-handling code must preserve the temporal relationship between `CAUSE`, `*_CAPTURE`, and clear registers.
- The many range registers benefit from table-driven programming; manual writes are hard to audit.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: successful translation setup, correct interrupt generation, and accurate capture of fault metadata.
