# Research: sources/linux/include/linux/platform_data/i2c-omap.h

## Purpose
Defines OMAP I2C controller platform data, including IP revision constants, hardware quirk flags, clock rate, and a wakeup-latency callback used by OMAP board or hwmod setup code.

## Important APIs and Data Structures
- Data structures: `struct omap_i2c_bus_platform_data`.
- Macros/constants: `OMAP_I2C_IP_VERSION_1`, `OMAP_I2C_IP_VERSION_2`, `OMAP_I2C_FLAG_NO_FIFO`, `OMAP_I2C_FLAG_SIMPLE_CLOCK`, `OMAP_I2C_FLAG_16BIT_DATA_REG`, `OMAP_I2C_FLAG_ALWAYS_ARMXOR_CLK`, `OMAP_I2C_FLAG_FORCE_19200_INT_CLK`, `OMAP_I2C_FLAG_BUS_SHIFT_NONE`, `OMAP_I2C_FLAG_BUS_SHIFT_1`, `OMAP_I2C_FLAG_BUS_SHIFT_2`, `OMAP_I2C_FLAG_BUS_SHIFT__SHIFT`. These are primarily constant/helper macro, flag/quirk values used by callers and consumers.
- Callback hooks carried in data structures include `set_mpu_wkup_lat()`.
- `struct omap_i2c_bus_platform_data` notable fields include `clkrate`, `rev`, `flags`, `set_mpu_wkup_lat() callback`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code.

## Dependencies
The header directly includes `<linux/platform_device.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/i2c-omap.h` is included by legacy board files, platform-device setup code, or the matching I2C driver so both sides agree on the platform data layout.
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
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
