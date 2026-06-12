# Research: sources/linux/fs/isofs/joliet.c

## Purpose
This file converts Microsoft Joliet UTF-16BE filenames into Linux-visible byte strings. It supports either UTF-8 output or conversion through a configured NLS table.

## Important APIs and Data Structures
The exported API is `get_joliet_filename`. Internal `uni16_to_x8` converts big-endian 16-bit characters using `struct nls_table::uni2char`. The function uses the Joliet name field of `struct iso_directory_record` and the mount's `s_nls_iocharset`.

## Control Flow
`get_joliet_filename` selects conversion mode: if no NLS table is loaded, it calls `utf16s_to_utf8s`; otherwise it calls `uni16_to_x8`. After conversion, it strips a trailing `;1` version suffix and removes trailing periods to match Windows/Joliet behavior. The converted length is returned to lookup and readdir paths.

## Dependencies
Dependencies include `linux/nls.h`, UTF-16 conversion helpers, `isofs.h`, and Joliet mount state initialized in `inode.c`.

## Integration Points
`dir.c` and `namei.c` call `get_joliet_filename` when `s_joliet_level` is set and Rock Ridge did not provide a name. `inode.c` conditionally loads the NLS table during mount.

## Risks
Output must fit the scratch page supplied by callers. Failed NLS conversions degrade characters to `?`, which can create lookup ambiguities. Stripping suffixes and periods must remain consistent between lookup and readdir.

## Test and Build Signals
Requires `CONFIG_JOLIET`. Tests should cover UTF-8 default, explicit `iocharset`, non-ASCII names, names ending in `;1`, names ending in `.`, and lookup/readdir consistency.
