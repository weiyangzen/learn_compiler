# Research: sources/linux/include/linux/platform_data/media/mmp-camera.h

## Purpose
Defines MMP camera platform data and DMA/bus parameters used to instantiate the MMP camera host.

## Important APIs and Data Structures
- Data structures: `struct mmp_camera_platform_data`.
- Enums: `enum dphy3_algo`.
- `struct mmp_camera_platform_data` notable fields include `bus_type`, `mclk_src`, `mclk_div`, `dphy`, `dphy3_algo`, `lane`, `lane_clk`; these are the fields most likely to define the driver contract.

## Control Flow
There is no executable control flow in this header. Control flow emerges when board setup populates these structures and the matching driver interprets the fields during probe, suspend/resume, interrupt handling, or remove paths.

## Dependencies
The header directly includes `<media/v4l2-mediabus.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/media/mmp-camera.h` is included by legacy board files, platform-device setup code, or the matching camera/media, and media driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
