# Research: sources/llvm-project/clang/test/CodeGenCXX/wasm-reftypes-typeinfo.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/wasm-reftypes-typeinfo.cpp`
Purpose: verify RTTI/typeinfo name emission for `__externref_t` under Wasm reference types. Important symbols are `typeid(__externref_t)`, `_ZTSu11externref_t`, and `_ZTIu11externref_t`. Dependencies are RTTI generation and mangling for Wasm builtin reference types. Study note: the key observation is that these builtins participate in fundamental-type RTTI rather than requiring custom object-model handling.
