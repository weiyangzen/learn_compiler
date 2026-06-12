# Research: sources/linux/include/linux/module_symbol.h

## Purpose
`module_symbol.h` defines small shared helpers for exported module symbol metadata.

## Important APIs/Data Structures
It defines `enum ksym_flags` with `KSYM_FLAG_GPL_ONLY` and the inline `is_mapping_symbol()` filter for ELF mapping-symbol names beginning with `.L`, `L0`, or `$`.

## Control Flow
Symbol-processing code checks export flags to enforce GPL-only imports and uses `is_mapping_symbol()` to skip non-semantic ELF mapping symbols during symbol table handling.

## Dependencies
No external includes are required; callers provide symbol strings and use the flags with module/export infrastructure.

## Integration Points
Used by module symbol resolution, export table processing, and tooling or loader code that must ignore architecture mapping symbols.

## Risks
Over-filtering can hide real symbols; under-filtering can expose assembler mapping artifacts to kallsyms or module resolution. GPL flag values must stay aligned with export metadata producers and consumers.

## Test/Build Signals
Build signals are module export and loader compilation. Runtime signals include GPL-only symbol rejection and clean kallsyms/module symbol output on architectures that emit mapping symbols.
