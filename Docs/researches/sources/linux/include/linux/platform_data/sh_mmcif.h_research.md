# Research: sources/linux/include/linux/platform_data/sh_mmcif.h

## Purpose
Defines SuperH MMCIF platform data, including OCR, bus width, card-detect, write-protect, and DMA configuration.

## Important APIs and Data Structures
- Data structures: `struct sh_mmcif_plat_data`.
- Macros/constants: `MMCIF_CE_CMD_SET`, `MMCIF_CE_ARG`, `MMCIF_CE_ARG_CMD12`, `MMCIF_CE_CMD_CTRL`, `MMCIF_CE_BLOCK_SET`, `MMCIF_CE_CLK_CTRL`, `MMCIF_CE_BUF_ACC`, `MMCIF_CE_RESP3`, `MMCIF_CE_RESP2`, `MMCIF_CE_RESP1`, `MMCIF_CE_RESP0`, `MMCIF_CE_RESP_CMD12`, `MMCIF_CE_DATA`, `MMCIF_CE_INT`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `sh_mmcif_readl()`, `sh_mmcif_writel()`, `sh_mmcif_boot_cmd_send()`, `sh_mmcif_boot_cmd_poll()`, `sh_mmcif_boot_cmd()`, `sh_mmcif_boot_do_read_single()`, `sh_mmcif_boot_do_read()`, `sh_mmcif_boot_init()`.
- `struct sh_mmcif_plat_data` notable fields include `slave_id_tx`, `slave_id_rx`, `sup_pclk`, `caps`, `ocr`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/io.h>`, `<linux/platform_device.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/sh_mmcif.h` is included by legacy board files, platform-device setup code, or the matching MMC/SD driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
