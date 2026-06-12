# Research: sources/linux/arch/sparc/kernel/sparc_ksyms.c

## Purpose
This file provides SPARC-specific exported kernel symbols. In the current source it exists solely to export `saved_command_line` for consumers that need boot arguments after early init.

## Important APIs/data structures
- `EXPORT_SYMBOL(saved_command_line)`: exposes the global boot command-line buffer to loadable or built-in code outside the defining compilation unit.

## Control flow
- There is no runtime control flow; the file contributes only symbol export metadata at build/link time.

## Dependencies
- `<linux/export.h>` for export macros.
- The global `saved_command_line` definition from generic kernel code.

## Integration points
- The comment explicitly names `drivers/sbus/char/openprom.c` as a consumer, so this export supports OpenPROM-related SPARC code that inspects boot arguments.
- Participates in module symbol tables and the final vmlinux export list.

## Risks
- Minimal functional risk in this file itself; the main risk is ABI surface expansion through symbol export.
- If the consumer assumptions about `saved_command_line` lifetime or mutability changed, this export could become stale.

## Test/build signals
- Build signal is the presence of the export in the final symbol table.
- No runtime tests exist here; validation is indirect through dependent drivers linking and resolving the symbol correctly.
