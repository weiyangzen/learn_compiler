# Research: sources/linux/arch/powerpc/platforms/ps3/exports.c

## Purpose
This file exports the low-level PS3 LV1 hypercall wrapper symbols so loadable modules can use them.

## Important APIs/Data Structures
- `LV1_CALL(name, in, out, num)` is redefined here to declare `extern s64 _lv1_<name>(...)` and then `EXPORT_SYMBOL(_lv1_<name>)`.
- `<asm/lv1call.h>` is included under that macro definition, so every hypercall signature listed there is processed into an export.

## Control Flow
There is no runtime control flow. The file is compile-time metaprogramming: it reuses the same `lv1call.h` hypercall list that `hvcall.S` uses for implementation generation, but maps it into symbol exports instead of assembly stubs.

## Dependencies
- Depends entirely on the hypercall manifest in `<asm/lv1call.h>`.
- Must stay in sync with `hvcall.S`, which generates the actual `_lv1_*` functions.

## Integration Points
- Enables PS3 platform modules to call raw LV1 wrappers without duplicating declarations.
- Couples the assembly hypercall implementation file and module namespace together.

## Risks
- Any mismatch between the function list seen here and the implementation list in `hvcall.S` would create unresolved or wrongly exported symbols.
- Because the exports are raw low-level interfaces, module consumers bypass any safer higher-level abstraction the PS3 platform might otherwise provide.

## Test/Build Signals
- Successful linkage requires every exported `_lv1_*` symbol to be emitted by `hvcall.o`.
- The file is intentionally tiny because the real source of truth is `asm/lv1call.h`.
