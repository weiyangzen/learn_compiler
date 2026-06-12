# Research: sources/linux/scripts/mod/file2alias.c

## Purpose
`file2alias.c` converts `MODULE_DEVICE_TABLE()` data embedded in objects into generated `MODULE_ALIAS()` strings for module autoloading.

## Important APIs/Data Structures
The central public entry is `handle_moddevtable(struct module *, struct elf_info *, Elf_Sym *, const char *)`. Generated constants from `devicetable-offsets.h` drive `DEF_FIELD` and `DEF_FIELD_ADDR`. `struct devtable` maps device table names to element sizes and per-entry formatter functions. `struct module_alias` records generated aliases.

## Control Flow
`handle_moddevtable()` filters symbols with the `__mod_device_table__` prefix, extracts builtin module name, device type, and table name, obtains table bytes from ELF data or zero-filled BSS, selects the matching `devtable` entry, validates size and NULL terminator via `do_table()`, then iterates entries to append aliases. For vmlinux, it tags aliases with builtin module names.

## Dependencies
It depends on `modpost.h`, target endian conversion helpers, generated device offsets, kernel device-id constants, and list/xalloc helpers.

## Integration Points
`modpost.c` calls it while reading symbols. Its output is later emitted into `.mod.c` files or builtin alias metadata, feeding depmod and module autoload matching.

## Risks
Alias correctness depends on exact target struct sizes, terminator validation, endian conversion, and bus-specific wildcard rules. New bus types need synchronized changes in `mod_devicetable.h`, offsets generation, and `devtable[]`.

## Test/Build Signals
Good signals are generated `MODULE_ALIAS()` lines in module `.mod.c` output and modpost errors for malformed or unterminated device tables.
