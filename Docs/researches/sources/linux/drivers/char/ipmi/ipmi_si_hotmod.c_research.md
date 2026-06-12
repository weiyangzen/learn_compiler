# Research: sources/linux/drivers/char/ipmi/ipmi_si_hotmod.c

## Purpose
This file provides a write-only module parameter interface for dynamically adding or removing IPMI SI interfaces at runtime. It parses colon-separated hotmod commands, translates them into `ipmi_plat_data`, and creates or removes synthetic platform devices.

## Important APIs and Data Structures
- `module_param_call(hotmod, hotmod_handler, ...)`: sysfs/module-parameter entry point for runtime requests.
- `enum hotmod_op`: `HM_ADD` or `HM_REMOVE`.
- `struct hotmod_vals` plus lookup tables `hotmod_ops`, `hotmod_si`, and `hotmod_as`: string-to-enum parsing tables.
- `parse_hotmod_str()`: converts one command fragment like `add,kcs,mem,0x...,...` into an operation and `struct ipmi_plat_data`.
- `hotmod_handler()`: top-level parser/executor that can process multiple `:`-separated operations in one write.
- `hotmod_nr`: atomic instance counter used for naming added devices.

## Control Flow
- A write to the `hotmod` parameter enters `hotmod_handler()`, which duplicates and strips the input string, then walks each colon-separated subcommand.
- Each subcommand is parsed by `parse_hotmod_str()`:
  - operation (`add` or `remove`)
  - SI type (`kcs`, `smic`, `bt`)
  - address space (`mem` or `i/o`)
  - base address
  - optional integer options `rsp`, `rsi`, `rsh`, `irq`, `ipmb`
- Parsed additions become `IPMI_PLAT_IF_SI` records with `SI_HOTMOD` address source and are registered through `ipmi_platform_add("hotmod-ipmi-si", ...)`.
- Parsed removals call `ipmi_si_remove_by_data()` to find and unregister a matching interface; if the returned device is a platform device named `"hotmod-ipmi-si"`, it is explicitly unregistered.
- The handler returns the input string length on success or a negative parse/allocation error on failure.
- Module shutdown removes all remaining `"hotmod-ipmi-si"` devices.

## Dependencies
- Linux module parameter and string parsing helpers.
- Shared SI declarations from `ipmi_si.h`.
- Synthetic platform-device creation through `ipmi_plat_data.h` and `ipmi_platform_add()`.

## Integration Points
- Extends the SI subsystem with operator-driven dynamic add/remove without needing firmware tables or reboot-time module parameters.
- Removal path relies on `ipmi_si_intf.c` to map `(addr_space, si_type, addr)` to a live interface and return its owning device.

## Risks
- The parser mutates the duplicated buffer in place and is strict; small syntax mistakes abort the whole operation sequence.
- Remove semantics are address-based and may target any matching SI interface, though the code only unregisters platform devices named `"hotmod-ipmi-si"` after lookup.
- There is no rollback across multi-operation strings, so an early add may persist even if a later fragment fails.

## Test/Build Signals
- Build signals: parameter-only interface with no probe logic of its own; it exists to drive the shared SI/platform paths.
- Runtime signals include warnings for missing tokens, invalid enum strings, malformed numeric options, and unknown option keys.
- Good tests would cover add/remove parsing, multiple operations in one write, option propagation into created devices, and cleanup of all hotmod devices on module exit.
