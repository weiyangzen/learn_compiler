# Research: sources/linux/include/linux/platform_data/usb-musb-ux500.h

## Purpose
Defines UX500 MUSB platform data, carrying DMA, mode, and PHY information into the MUSB controller driver.

## Important APIs and Data Structures
- Data structures: `struct ux500_musb_board_data`.
- Macros/constants: `UX500_MUSB_DMA_NUM_RX_TX_CHANNELS`. These are primarily limit/size constant values used by callers and consumers.
- Functions/prototypes: `ux500_add_usb()`.
- Callback hooks carried in data structures include `dma_filter()`.
- `struct ux500_musb_board_data` notable fields include `dma_rx_param_array`, `dma_tx_param_array`, `dma_filter() callback`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header directly includes `<linux/dmaengine.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/usb-musb-ux500.h` is included by legacy board files, platform-device setup code, or the matching USB driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
