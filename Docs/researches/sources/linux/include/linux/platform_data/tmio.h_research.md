# Research: sources/linux/include/linux/platform_data/tmio.h

## Purpose
Defines TMIO MFD/platform data shared by TMIO subdrivers such as MMC, framebuffer, and NAND blocks.

## Important APIs and Data Structures
- Data structures: `struct tmio_mmc_data`.
- Macros/constants: `TMIO_MMC_BLKSZ_2BYTES`, `TMIO_MMC_SDIO_IRQ`, `TMIO_MMC_MIN_RCAR2`, `TMIO_MMC_HAS_IDLE_WAIT`, `TMIO_MMC_USE_BUSY_TIMEOUT`, `TMIO_MMC_HAVE_CMD12_CTRL`, `TMIO_MMC_SDIO_STATUS_SETBITS`, `TMIO_MMC_32BIT_DATA_PORT`, `TMIO_MMC_CLK_ACTUAL`, `TMIO_MMC_HAVE_CBSY`, `TMIO_MMC_64BIT_DATA_PORT`. These are primarily constant/helper macro, limit/size constant values used by callers and consumers.
- `struct tmio_mmc_data` notable fields include `chan_priv_tx`, `chan_priv_rx`, `hclk`, `capabilities`, `capabilities2`, `flags`, `ocr_mask`, `dma_rx_offset`; these are the fields most likely to define the driver contract.

## Control Flow
There is no executable control flow in this header. Control flow emerges when board setup populates these structures and the matching driver interprets the fields during probe, suspend/resume, interrupt handling, or remove paths.

## Dependencies
The header directly includes `<linux/platform_device.h>`, `<linux/types.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/tmio.h` is included by legacy board files, platform-device setup code, or the matching platform integration driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
