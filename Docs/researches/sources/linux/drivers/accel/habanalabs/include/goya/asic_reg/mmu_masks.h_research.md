# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mmu_masks.h

## Purpose
This auto-generated header defines bitfield masks for the Goya `MMU` block. It captures configuration of request-source FIFO thresholds, translation enablement, ordering policy, optional MMU features, address-ordering masks, memory scrambler settings, and fault-capture registers.

## Important APIs/data structures
The file exports only `SHIFT` and `MASK` macros.

- `MMU_INPUT_FIFO_THRESHOLD_*`: per-source thresholds for PCI, PSOC, DMA, CPU, MME, TPC, and other traffic classes.
- `MMU_MMU_ENABLE_R`: global enable for translation.
- `MMU_FORCE_ORDERING_*`: weak/strong ordering controls broken out by traffic source.
- `MMU_FEATURE_ENABLE_*`: toggles for VA ordering, link-list cleaning, hop offseting, OBI ordering, strong-ordering reads, and tracing.
- `MMU_VA_ORDERING_MASK_*`: split high/low parts of the ordering mask across address bits 31:7 and 49:32.
- `MMU_LOG2_DDR_SIZE`, `MMU_SCRAMBLER`, `MMU_MEM_INIT_BUSY`: memory-topology and init-state controls.
- `MMU_SPI_MASK`, `MMU_SPI_CAUSE`: interrupt/event interface.
- `MMU_PAGE_ERROR_CAPTURE*` and `MMU_ACCESS_ERROR_CAPTURE*`: captured virtual-address fragments plus entry-valid bits for fault diagnosis.

## Control flow
The header itself is declarative. A likely operational flow is:

1. Program threshold, ordering, and feature controls early during device bring-up.
2. Enable the MMU once supporting state is initialized.
3. Poll initialization-busy and interrupt/fault capture registers during startup and fault handling.
4. Decode captured address fields to attribute translation or access failures.

## Dependencies
- Register addresses from `mmu_regs.h`.
- Driver MMIO helpers and page-table/MMU management logic elsewhere in the HabanaLabs stack.
- Hardware semantics for each traffic source and feature bit.

## Integration points
- Used during global memory-management initialization for Goya.
- Intersects directly with traffic sources named in the fields, including `MME`, `TPC`, CPU, DMA, PCI, and PSOC.
- Fault-capture fields likely feed higher-level error logging and recovery paths.

## Risks
- Ordering misconfiguration can create subtle coherency or performance bugs rather than immediate failures.
- Fault capture is split across multiple registers, so partial or inconsistent reads can misreport the failing VA if callers are careless.
- Bitfield-only interfaces require disciplined packing and masking in callers.
- Auto-generated headers should not be manually curated when specs evolve.

## Test/build signals
- Build signal: successful compilation of MMU setup code against the macro set.
- Runtime signal: MMU enablement, cleared init-busy state, and meaningful page/access error captures are the main validation surfaces.
- The source-specific threshold and ordering fields suggest integration tests should exercise multiple request origins, not only one path.
