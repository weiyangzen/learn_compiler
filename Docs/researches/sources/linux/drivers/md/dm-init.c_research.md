# Research: sources/linux/drivers/md/dm-init.c

## Purpose

`dm-init.c` implements early boot creation of Device Mapper devices from the `dm-mod.create=` module parameter and optional dependency waiting from `dm-mod.waitfor=`. It parses a compact boot-time device/table format, validates allowed targets, waits for required block devices, and invokes `dm_early_create()`.

## Important APIs/Data Structures

- Module parameters: `create` holds the full boot-time mapping string; `waitfor[]` lists block devices that must appear before creation.
- `struct dm_device` stores a `dm_ioctl`, up to `DM_MAX_TARGETS` target specs, target argument strings, and a list node.
- `dm_allowed_targets[]` restricts early-created targets to `crypt`, `delay`, `linear`, `snapshot-origin`, `striped`, and `verity`.
- Parser helpers include `str_field_delimit()`, `dm_parse_table_entry()`, `dm_parse_table()`, `dm_parse_device_entry()`, and `dm_parse_devices()`.
- `dm_init_init()` is registered with `late_initcall()`.

## Control Flow

- If `create` is unset, `dm_init_init()` exits without work. Otherwise it rejects overlong input, duplicates the string, and parses one or more device entries separated by semicolons.
- Each device entry is parsed as `name,uuid,minor,flags,table`. A non-empty minor sets `DM_PERSISTENT_DEV_FLAG`; flags must be `ro` or `rw`.
- Each table entry is parsed as `start_sector num_sectors target_type target_args`, with multiple entries separated by commas. Target type is checked against the early-boot allowlist.
- After parsing, the code waits for device probing, then loops over `waitfor[]` and calls `early_lookup_bdev()` until each requested device appears.
- Finally, each parsed device is passed to `dm_early_create()` with its ioctl metadata, target specs, and target argument strings. Cleanup frees all parsed table specs and strings.

## Dependencies

- Device Mapper APIs and UAPI structures: `dm_ioctl`, `dm_target_spec`, flags, and `dm_early_create()`.
- Linux initcall, module parameter, list, string, ctype/trim, device probing, early block-device lookup, and sleep helpers.
- Documentation contract is referenced in `Documentation/admin-guide/device-mapper/dm-init.rst`.

## Integration Points

- Kernel command line or module parameters supply `dm-mod.create=` and `dm-mod.waitfor=`.
- Early-created devices integrate with selected dm targets only through the allowlist.
- The parser stores target arguments separately from `dm_target_spec`, matching the `dm_early_create()` call contract.

## Risks

- The parser is delimiter based and explicitly lacks escaped-character support, so target arguments cannot safely contain unescaped separators used by this format.
- Only allowlisted targets work at init time; adding a target requires updating `dm_allowed_targets[]` and ensuring it is safe for early creation.
- The `waitfor` loop sleeps indefinitely until devices appear, which can stall boot if a required path is wrong or unavailable.
- Partial parse failures rely on cleanup after list insertion; parser functions must avoid leaking allocated target specs or strings on error.

## Test/Build Signals

- Build signal is successful late initcall registration and module parameter exposure.
- Parser tests should cover multiple devices, multiple table entries, persistent minor handling, ro/rw flags, invalid separators, invalid target types, too many devices/targets, and maximum string length.
- Boot/runtime signals include log messages for parsing, waiting for devices, all devices available, and success or failure from `dm_early_create()`.
