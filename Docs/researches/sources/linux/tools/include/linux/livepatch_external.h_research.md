# Research: sources/linux/tools/include/linux/livepatch_external.h

## Purpose
Defines compact external livepatch metadata structures and callback naming conventions for patch creation tooling.

## Important APIs/data structures
Section/name prefixes `KLP_RELOC_SEC_PREFIX`, `KLP_SYM_PREFIX`, callback prefix macros, callback typedefs, `struct klp_callbacks`, `struct klp_func_ext`, and `struct klp_object_ext`.

## Control flow
No runtime logic in the header; structures describe old symbol names, replacement function pointers, symbol positions, callback sets, and function counts.

## Dependencies
Includes `linux/types.h` and relies on `__stringify` from the broader kernel macro environment for prefix string macros.

## Integration points
Used by objtool or livepatch generation tools to emit metadata that a livepatch module can translate into kernel livepatch structures.

## Risks
Structure layout is an external contract; changes can break producer/consumer compatibility. Callback execution semantics are documented but not enforced here.

## Test/build signals
Build metadata producers and validate emitted structures against livepatch consumers; ABI/layout checks are useful.
