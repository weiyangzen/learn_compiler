# Research: sources/linux/scripts/gendwarfksyms/examples/kabi_ex.h

## Purpose
`examples/kabi_ex.h` defines concrete example types demonstrating stable kABI cases handled by `gendwarfksyms`, including declarations-only types, enum changes, reserved fields, replacements, ignored members, and type-string overrides.

## Important APIs/Data Structures
The header includes `kabi.h`, defines baseline `struct s` and `enum e`, and declares groups such as `ex0a/b/c`, `ex1a/b/c`, `ex2a/b/c`, `ex3a/b/c`, `ex4a`, `ex5a/b`, and `ex6a`. It applies macros including `KABI_DECLONLY`, `KABI_ENUMERATOR_IGNORE`, `KABI_ENUMERATOR_VALUE`, `KABI_BYTE_SIZE`, `KABI_RESERVE`, `KABI_USE`, `KABI_USE2`, `KABI_USE_ARRAY`, `KABI_IGNORE`, and `KABI_TYPE_STRING`.

## Control Flow
There is no runtime flow. The file encodes compile-time layouts and rule declarations that produce DWARF and `.discard.gendwarfksyms.kabi_rules` entries. The examples compare original, changed, and stabilized type variants.

## Dependencies
The header depends on `kabi.h` and compiler support for anonymous unions/structs, attributes, and static assertions used by the macros.

## Integration Points
`kabi_ex.c` instantiates these types. `kabi.c`, `dwarf.c`, and `types.c` consume the emitted rule and DWARF information when running `gendwarfksyms --stable`.

## Risks
The examples are demonstration contracts, not runtime validation. If compiler DWARF emission changes for anonymous unions or macro-expanded members, the intended kABI behavior may need updated examples or parser handling.

## Test/Build Signals
Compile the examples with debug info and compare `gendwarfksyms` output across the `a/b/c` variants. Expected signals are stable CRCs where macros promise compatibility and changed CRCs where layout/type changes remain visible.
