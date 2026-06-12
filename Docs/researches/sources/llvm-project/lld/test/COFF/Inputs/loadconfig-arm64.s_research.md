# Research: sources/llvm-project/lld/test/COFF/Inputs/loadconfig-arm64.s

## Purpose
Defines an ARM64-oriented `_load_config_used` structure for `/guard:cf` tests. It provides guard function, IAT, and longjmp table pointers in a fixed load-config layout.

## Important APIs/Data Structures
Important symbols are `_load_config_used`, `__guard_fids_table`, `__guard_fids_count`, `__guard_flags`, `__guard_iat_table`, `__guard_iat_count`, `__guard_longjmp_table`, and `__guard_longjmp_count`. The structure uses `.word`, `.xword`, `.fill`, and 8-byte alignment.

## Control Flow
The linker sees `_load_config_used` in read-only data and patches or validates guard-related fields while building the PE load config directory. Referenced guard symbols are supplied or synthesized by guard-cf machinery.

## Dependencies
Depends on ARM64/COFF object emission, PE load config layout size `0x140`, and lld's guard-cf table generation.

## Integration Points
Integrated into ARM64 guard-cf tests alongside objects contributing guarded functions and import/longjmp tables.

## Risks
The offsets are encoded with fill counts, so small changes break the load-config field layout. Missing guard symbols may produce unresolved references unless the parent test enables the right lld features.

## Test/Build Signals
Expected signals are a PE load config directory with correctly populated guard table/count/flag fields and no unresolved guard symbols.

