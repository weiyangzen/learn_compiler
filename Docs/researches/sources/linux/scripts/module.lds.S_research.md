# Research: sources/linux/scripts/module.lds.S

## Purpose
`module.lds.S` is the common linker script fragment used when linking kernel modules.

## Important APIs/Data Structures
It defines discarded sections, sorted ksym/kcrc/kflags tables, constructors, init arrays, alternative instruction tables, bug/jump/exception tables, patchable function entries, livepatch init sections, optional KCFI traps, text/data/bss/rodata aggregation, and codetag sections.

## Control Flow
The linker evaluates section rules and then includes `<asm/module.lds.h>` for architecture-specific additions.

## Dependencies
It depends on the C preprocessor, linker script syntax, `asm-generic/codetag.lds.h`, and architecture-provided `asm/module.lds.h`.

## Integration Points
All modules link through this script, with architecture scripts combined automatically by the linker.

## Risks
Discarding `.export_symbol` and `.no_trim_symbol` is intentional after modpost processing; incorrect placement could break exports, livepatch metadata, exception handling, or CFI traps.

## Test/Build Signals
Successful module links preserve expected sections such as `__ksymtab`, `__ex_table`, `.init.klp_funcs`, and configured architecture sections.
