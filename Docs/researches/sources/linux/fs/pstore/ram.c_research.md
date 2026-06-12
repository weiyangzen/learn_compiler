# Research: sources/linux/fs/pstore/ram.c

## Purpose
`ram.c` implements the `ramoops` pstore backend that stores dmesg, console, ftrace, and pmsg records in reserved persistent RAM zones.

## Important APIs/Data Structures
The central structure is `struct ramoops_context`, containing dmesg, console, ftrace, and pmsg `persistent_ram_zone` pointers plus a `struct pstore_info`. Important callbacks are `ramoops_pstore_open()`, `ramoops_pstore_read()`, `ramoops_pstore_write()`, `ramoops_pstore_write_user()`, and `ramoops_pstore_erase()`. Platform configuration comes from module parameters, `struct ramoops_platform_data`, or device tree parsing.

## Control Flow
Probe validates platform data or parses device tree, normalizes sizes to powers of two, partitions the reserved RAM into dmesg, console, pmsg, and ftrace zones, allocates the dmesg write buffer, sets pstore frontend flags, and registers with pstore core. Reads reset per-type counters, then return valid old dmesg records, console, pmsg, and ftrace data; per-CPU ftrace logs can be combined into one record. Writes route by record type: console/ftrace append directly, pmsg uses the user-copy path, and dmesg writes only part 1 with a ramoops timestamp/compression header. Erase frees old copies and zaps the selected zone.

## Dependencies
The file depends on platform devices, device tree resources, reserved memory lookup by name, pstore core, and persistent RAM helpers from `ram_core.c`/`ram_internal.h`.

## Integration Points
It registers as a platform driver named `ramoops`, creates a dummy platform device from module parameters when needed, and exposes pstore frontend capabilities through `pstore_register()`. It uses `pstore_name_to_type()` and `pstore_ftrace_combine_log()` from pstore core/frontends.

## Risks
Reserved-memory sizing and ordering are critical because all zones are carved linearly from one physical region. Invalid headers cause dmesg records to be zapped. Per-CPU ftrace uses no-lock zones, so ordering and consistency are best-effort. The backend intentionally stores only the first split dmesg part.

## Test/Build Signals
Build requires `CONFIG_PSTORE_RAM`, I/O memory, and Reed-Solomon support. Runtime signals include successful platform probe, printed memory range and ECC size, visible pstore files after reboot, valid dmesg headers, pmsg user writes, and proper cleanup on driver removal.
