# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-debug-names-main.s

## Purpose
This main fixture stresses DWARF v5 `.debug_names` for a richer C++ compile unit. It combines templates, an anonymous namespace, global `v1`, local variables in `main`, multiple similarly shaped structures, and an included `Foo2a` type.

## Important APIs/data structures
The exported code symbol is `main`; the exported data symbol is `v1`. Debug data includes structures `t1`, `t2<&fooint>`, `t3`, `Foo`, `Foo2`, and `Foo2a`; namespace DIEs; template value parameter metadata referencing `fooint`; formal parameters `argc` and `argv`; locals `f`, `f2`, and `f3`; pointer/base types; `.debug_addr` entries for `fooint`, `v1`, and `main`; and `.debug_names` with eleven indexed names.

## Control flow
`main` sets up a frame, stores its parameters, zeros `%eax`, and returns. Most complexity is debug-only: local variables and types are present to populate DIEs and name-index relationships, not to drive runtime behavior.

## Dependencies
The file references external `fooint`, which is supplied by the helper fixture. It depends on C++ template debug metadata, anonymous namespace representation, DWARF v5 address tables, and LLVM's `.debug_names` augmentation.

## Integration points
BOLT must preserve or update the name index so entries for `main`, `v1`, `t3`, `t2<&fooint>`, `(anonymous namespace)`, `Foo`, `Foo2`, `Foo2a`, `int`, and `char` still point at valid DIE offsets after rewriting. The external address reference to `fooint` is also part of address-table handling.

## Risks
The `.debug_names` parent references are fragile, especially for `t1` under the anonymous namespace. Type deduplication or DIE offset movement without index updates can leave the index internally inconsistent. Missing `fooint` at link time breaks address resolution.

## Test/build signals
Expected signals are successful link with the helper object, BOLT completion, `main` and `v1` present, and `llvm-dwarfdump --debug-names` showing valid entries for all eleven names, including namespace parent relationships.
