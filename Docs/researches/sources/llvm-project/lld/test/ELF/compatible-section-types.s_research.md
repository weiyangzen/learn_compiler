# Research: sources/llvm-project/lld/test/ELF/compatible-section-types.s

## Purpose
Verifies that lld can merge selected section types with `SHT_PROGBITS` and emits `SHT_PROGBITS` for the output section.

## Important APIs/Data Structures
Creates same-named unique sections using `@progbits`, `@init_array`, `@preinit_array`, `@fini_array`, `@note`, and `@nobits`, with `.foo`, `.foo1`, and `.foo2` output groups.

## Control Flow
The object is linked as a shared object and inspected with `llvm-readelf -S` to ensure mixed-type sections are accepted and the output type/flags/sizes match expectations.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`.

## Integration Points
Covers input-section compatibility checks and output-section type selection for unusual but accepted type combinations.

## Risks
Over-strict validation would reject valid mixes; under-specified merging could emit array/note/nobits output types with wrong semantics.

## Test/Build Signals
`.foo`, `.foo1`, and `.foo2` all appear as `PROGBITS` with the checked writable/alloc or alloc flags and sizes.
