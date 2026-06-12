# Research: sources/linux/drivers/input/serio/i8042-acpipnpio.h

## Purpose
`i8042-acpipnpio.h` supplies the x86/LoongArch/IA64-style platform backend for `i8042.c`. It defines the register I/O accessors, IRQ variables, DMI quirks, PNP discovery, and platform init/exit hooks used by the common i8042 driver.

## Important APIs/data structures
The header defines `I8042_KBD_IRQ`, `I8042_AUX_IRQ`, `I8042_*_REG`, and inline `i8042_read_*()`/`i8042_write_*()` functions. On x86 it declares a large `i8042_dmi_quirk_table` whose flags map to module-option-like booleans. Under `CONFIG_PNP`, it defines PNP keyboard and AUX drivers, PNP ID tables, firmware ID buffers, and resource capture variables.

## Control flow
`i8042_platform_init()` initializes default IRQs/registers, applies DMI quirks, runs PNP discovery if enabled, and issues x86 firmware compatibility commands. PNP probe callbacks record port, IRQ, names, firmware IDs, and keyboard fwnode data. `i8042_pnp_init()` validates discovered resources, falls back to defaults or disables AUX when firmware data is incomplete, and can reject systems where no controller is expected.

## Dependencies
The header depends on ACPI, PNP, DMI, x86 legacy platform state, ISA IRQ mapping on IA64, and basic I/O port access. It is included by `i8042.h`, then compiled into `i8042.c`.

## Integration points
The common i8042 code consumes the macros and `i8042_platform_init()/exit()` exactly like other platform backends. DMI quirks directly alter `i8042.c` globals such as `i8042_nomux`, `i8042_reset`, `i8042_noloop`, `i8042_noaux`, and `i8042_forcenorestore`.

## Risks
The quirk table is order-sensitive and can change probing, reset, PNP, and suspend behavior. Incorrect PNP data can disable AUX or select wrong IRQs. This header reaches into `i8042.c` static globals, making it tightly coupled to declaration order.

## Test/build signals
Build coverage needs x86 or LoongArch i8042 configuration, optionally PNP. Runtime signals include `PNP: PS/2 Controller ...` or direct-probe logs, active quirk debug output, expected serio firmware IDs, and successful keyboard/AUX probing in `i8042.c`.
