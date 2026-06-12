# Research: sources/linux/include/linux/platform_data/serial-sccnxp.h

## Purpose
Defines platform data for SCCNXP serial devices, including UART clock and modem/line-control integration.

## Important APIs and Data Structures
- Data structures: `struct sccnxp_pdata`.
- Macros/constants: `SCCNXP_MAX_UARTS`, `LINE_OP0`, `LINE_OP1`, `LINE_OP2`, `LINE_OP3`, `LINE_OP4`, `LINE_OP5`, `LINE_OP6`, `LINE_OP7`, `LINE_IP0`, `LINE_IP1`, `LINE_IP2`, `LINE_IP3`, `LINE_IP4`. These are primarily constant/helper macro, limit/size constant values used by callers and consumers.
- `struct sccnxp_pdata` notable fields include `reg_shift`, `mctrl_cfg`, `poll_time_us`; these are the fields most likely to define the driver contract.

## Control Flow
There is no executable control flow in this header. Control flow emerges when board setup populates these structures and the matching driver interprets the fields during probe, suspend/resume, interrupt handling, or remove paths.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/serial-sccnxp.h` is included by legacy board files, platform-device setup code, or the matching serial driver so both sides agree on the platform data layout.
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
