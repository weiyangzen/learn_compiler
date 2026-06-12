# Research: sources/linux/drivers/char/ipmi/ipmi_si_hardcode.c

## Purpose
This file implements boot/module-parameter-based discovery for IPMI SI devices. It lets operators describe up to four hardcoded interfaces by type, port/MMIO address, IRQ, register geometry, and slave address, then converts those descriptions into synthetic platform devices for the shared SI core.

## Important APIs and Data Structures
- Module-parameter arrays: `addrs`, `ports`, `irqs`, `regspacings`, `regsizes`, `regshifts`, `slave_addrs`, and the comma-separated `si_type_str`.
- `ipmi_hardcode_init_one()`: converts one parsed slot into `struct ipmi_plat_data` and calls `ipmi_platform_add("hardcode-ipmi-si", ...)`.
- `ipmi_hardcode_init()`: parses the type string and emits devices for all configured ports and MMIO addresses.
- `ipmi_si_hardcode_exit()`: removes synthetic hardcoded devices by name.
- `ipmi_si_hardcode_match()`: exported helper that lets other discovery paths reject duplicate firmware-enumerated interfaces when a hardcoded one claims the same address.

## Control Flow
- During SI initialization, `ipmi_hardcode_init()` inspects the parameter arrays.
- It first tokenizes `si_type_str` into up to four per-slot strings.
- For each slot, it creates a hardcoded SI device for any nonzero `ports[i]` in I/O space and any nonzero `addrs[i]` in memory space.
- `ipmi_hardcode_init_one()` normalizes defaults, maps the textual SI type through `si_to_str`, fills `struct ipmi_plat_data` with `SI_HARDCODED` provenance, and registers a matching platform device.
- Shutdown removes all devices named `"hardcode-ipmi-si"`.
- Duplicate suppression support is provided through `ipmi_si_hardcode_match()`, which scans the configured hardcoded address arrays.

## Dependencies
- Linux module parameter parsing, including hardware-typed arrays.
- `ipmi_si.h` for SI type strings, address space enums, and teardown helpers.
- `ipmi_plat_data.h` plus `ipmi_platform_add()` for turning parsed configuration into platform devices.

## Integration Points
- Called early from `ipmi_si_intf.c` before firmware/platform scans.
- Affects duplicate-detection policy in `ipmi_si_add_smi()`, where non-hardcoded devices lose to matching hardcoded addresses.

## Risks
- Parameter-driven discovery trusts user input heavily. Bad type strings or mismatched register geometry can create probe failures or miswired devices.
- The same slot can describe both port and memory addresses, producing multiple devices with a shared slot index.
- Defaults are SI-centric and may hide misconfiguration by silently assuming KCS and one-byte register size/spacing.

## Test/Build Signals
- Build signals: multiple `module_param_*` declarations and explicit exported init/exit helpers show this file is configuration glue rather than an autonomous driver.
- Runtime signals include warnings for invalid interface type strings and successful downstream probing of generated `"hardcode-ipmi-si"` devices.
- Useful tests would cover parsing of comma-separated types, default propagation for missing geometry, duplicate-address suppression, and cleanup of generated platform devices.
