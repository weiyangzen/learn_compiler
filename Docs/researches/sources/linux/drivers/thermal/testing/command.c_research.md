# Research: sources/linux/drivers/thermal/testing/command.c

## Purpose
This file implements the debugfs command front end for the thermal core testing facility. It creates `debugfs/thermal-testing/command` and dispatches small text commands to zone-template operations.

## Important APIs and Data Structures
`d_testing` is the debugfs root shared with `zone.c`. `enum tt_commands` identifies `addtz`, `deltz`, `tzaddtrip`, `tzreg`, and `tzunreg`. `tt_command_strings[]` maps command text to enum indexes. The file uses `tt_add_tz()`, `tt_del_tz()`, `tt_zone_add_trip()`, `tt_zone_reg()`, `tt_zone_unreg()`, and `tt_zone_cleanup()` from `thermal_testing.h`.

## Control Flow
Module init creates the `thermal-testing` debugfs directory and a write-only `command` file. Writes are accepted only at offset zero and capped to 15 bytes plus terminator. `tt_command_process()` trims the input, splits an optional `command:arg` suffix, finds the command string, and dispatches to the matching helper. Module exit removes debugfs and asks the zone layer to clean up all templates and registered test zones.

## Dependencies
The file depends on debugfs, user-copy helpers, module init/exit, and the zone-template implementation in `zone.c`.

## Integration Points
The command file is the user-facing control plane for the testing facility. It drives creation and deletion of debugfs zone directories, addition of trip templates, and registration/unregistration of real thermal zones with the generic thermal core.

## Risks
The command buffer is intentionally small; longer command strings fail with `-E2BIG`. Commands requiring an argument return `-EINVAL` if the colon suffix is missing or malformed. `debugfs_create_dir()` errors are only checked with `IS_ERR`, so debugfs-unavailable behavior follows debugfs conventions rather than hard module failure.

## Test and Build Signals
Build requires `CONFIG_THERMAL_CORE_TESTING`. Runtime tests should write `addtz`, `tzaddtrip:<id>`, `tzreg:<id>`, `tzunreg:<id>`, and `deltz:<id>` to the command file and observe corresponding debugfs directories and thermal-zone registration behavior.
