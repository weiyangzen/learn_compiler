# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme_regs.h

## Purpose
This auto-generated header defines the register address map for the core `MME` execution block in Goya. It gives software the symbolic offsets needed to program operand descriptors, issue commands, inspect status, and manage multiple shadow descriptor banks.

## Important APIs/data structures
The interface is a large set of address macros.

- `mmMME_ARCH_*`: primary execution descriptor registers for operand base addresses, header/control flags, ROI geometry, quantization/scaling, sync messaging, and iteration/padding settings.
- `mmMME_CMD`, `mmMME_RESET`, `mmMME_STALL`: top-level execution-control registers.
- `mmMME_SM_BASE_ADDRESS_*`, `mmMME_DBGMEM_*`, `mmMME_LOG_SHADOW`: debug and shadow-management facilities.
- `mmMME_STORE_MAX_CREDIT`, `mmMME_AGU`, `mmMME_SBA/SBB/SBC/WBC`, `*_CONTROL_DATA`, `mmMME_TE`, `mmMME_TE2DEC`: internal transport/datapath tuning points.
- `mmMME_REI_*`, `mmMME_SEI_*`, `mmMME_SPI_*`: status and mask registers for interrupt/event reporting.
- `mmMME_SHADOW_0_*` through `mmMME_SHADOW_3_*`: four alternate descriptor banks, each mirroring most of `mmMME_ARCH_*`.

## Control flow
The header has no executable logic but encodes the MME programming lifecycle:

1. Software writes the main or shadow descriptor registers with operand layout and execution parameters.
2. A command register triggers execution or scheduling of the prepared descriptor.
3. Status, interrupt, and debug-memory registers are read to monitor progress or diagnose faults.
4. Shadow banks allow multiple descriptors to be prepared or retained concurrently.

## Dependencies
- Field definitions in `mme_masks.h`.
- Driver code that performs MMIO writes/reads and decides sequencing.
- Queue-management layers that eventually feed work into the MME.

## Integration points
- Fundamental to any MME workload submission path in the Goya driver.
- Closely coupled with `mme_masks.h`, plus QM/CMDQ headers that transport or schedule work before it reaches execution.
- Shadow register banks imply integration with higher-level batching or pipelining logic.

## Risks
- The sheer size of the map makes review and maintenance error-prone.
- Primary and shadow register families are nearly identical, so wrong-bank writes are a realistic bug class.
- Many registers are opaque without the mask header and hardware spec, making semantic mistakes easy when composing values.
- Because the file is generated, any discrepancy should be fixed in the generator/spec rather than by local manual edits.

## Test/build signals
- Compile-time checks are limited to symbol resolution.
- Real validation must come from successful command execution, expected status transitions, and coherent debug-memory/shadow observations.
- The replicated shadow-bank layout is a strong hint that tests should cover bank selection and state isolation, not just the primary descriptor path.
