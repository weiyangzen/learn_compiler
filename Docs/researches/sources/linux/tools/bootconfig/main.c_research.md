# Research: sources/linux/tools/bootconfig/main.c

## Purpose
This file implements the `bootconfig` command-line tool. It can show a bootconfig tree or list, apply a bootconfig file to an initrd image, and delete an existing bootconfig footer and payload from an initrd.

## Important APIs/Data Structures
Key APIs come from `<linux/bootconfig.h>`: `xbc_init()`, `xbc_exit()`, `xbc_calc_checksum()`, `xbc_get_info()`, `xbc_root_node()`, `xbc_for_each_key_value()`, `xbc_array_for_each_value()`, and node accessors. `BOOTCONFIG_FOOTER_SIZE` describes the appended `[size][checksum][magic]` footer. `apply_xbc()` constructs a packed footer with little-endian `size` and `csum`.

## Control Flow
`main()` parses `-a`, `-d`, and `-l`, rejects incompatible mode combinations, and dispatches to apply, delete, or show. Showing first tries `load_xbc_from_initrd()`; if no bootconfig footer exists and the file is small enough, it treats the path as a standalone config. Applying loads and parses the config, prints node/size/checksum information, deletes any prior bootconfig, pads to `BOOTCONFIG_ALIGN`, appends data plus footer, and rolls back on partial write. Deleting loads an existing footer and truncates it away.

## Dependencies
The file depends on POSIX file APIs, endian conversion, libc allocation, and the shared bootconfig parser. It assumes the bootconfig magic, maximum data size, alignment, and checksum rules from the shared header/library.

## Integration Points
It is built by `tools/bootconfig/Makefile` with `lib/bootconfig.c`. Shell scripts under `tools/bootconfig/scripts` call `bootconfig -l` to consume list-format data. `test-bootconfig.sh` validates apply/delete/show behavior.

## Risks
Partial reads are not retried in `load_xbc_fd()`. Applying uses `strlen(buf) + 1`, so embedded NUL bytes in a config file are not represented beyond the first NUL. Initrd validation is intentionally TODO-level. Rollback only handles partial write errors after opening with append.

## Test/Build Signals
`make -C tools/bootconfig` should build the binary and run the shell test suite. Strong signals include checksum mismatch detection, parse error line/column output, exact size restoration after delete, and expected good/bad sample outcomes.
