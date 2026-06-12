# Research: sources/linux/drivers/dma/qcom/Makefile

## Purpose
This Makefile binds Qualcomm DMA-related Kconfig symbols to object files. For the BAM subset, it is the direct build mapping from `CONFIG_QCOM_BAM_DMA` to `bam_dma.o`.

## Important APIs and Data Structures
- `obj-$(CONFIG_QCOM_BAM_DMA) += bam_dma.o`: the key line for this work item.
- Neighboring mappings show related drivers in the same directory: `qcom_adm.o`, `gpi.o`, `hidma_mgmt.o hidma_mgmt_sys.o`, and `hidma_ll.o hidma.o hidma_dbg.o`.
- Composite object definitions (`hdma_mgmt-objs`, `hdma-objs`) show that not every directory entry is single-file, while BAM is built from one source file.

## Control Flow
- Makefiles do not affect runtime control flow, but they determine whether the BAM implementation enters the kernel build at all.
- If `CONFIG_QCOM_BAM_DMA=y` or `m`, `bam_dma.o` is linked into the built-in kernel or a module respectively.
- The file also establishes that BAM has no per-driver object aggregation step; all logic resides in `bam_dma.c`.

## Dependencies
- Depends on Kconfig symbols defined in the sibling `Kconfig`.
- Uses standard kbuild object-selection conventions.
- Indirectly depends on the rest of the dmaengine subsystem because `bam_dma.c` selects and consumes it through Kconfig.

## Integration Points
- Connects configuration to the driver implementation and places BAM alongside other Qualcomm DMA controllers in the same subsystem directory.
- The one-to-one mapping makes it easy to trace build issues for BAM directly back to `bam_dma.c`.

## Risks
- Minimal file, so direct risk is low, but incorrect symbol/object mapping would silently drop the driver from the build.
- Because BAM is a single-object build product, any compile failure in `bam_dma.c` completely disables the feature.

## Test and Build Signals
- The build signal is explicit: successful BAM compilation depends on this line being active under `CONFIG_QCOM_BAM_DMA`.
- Module versus built-in behavior is controlled by the Kconfig tristate value, not by any extra Makefile logic.
- No tests are defined here; it is purely build plumbing.
