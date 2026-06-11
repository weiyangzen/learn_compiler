# Research: sources/llvm-project/clang/test/CodeGenCXX/wasm-args-returns.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/wasm-args-returns.cpp`
Purpose: verify WebAssembly C++ ABI lowering for parameter passing and returns of small aggregates, nontrivial copy-ctor types, aligned aggregates, empty types, and bit-field carriers on both wasm32 and wasm64. Important symbols are the `test(T)` macro-generated `forward`, `use`, `def_*`, and structs `one_field`, `two_fields`, `copy_ctor`, `aligned_copy_ctor`, `empty`, and `one_bitfield`. Dependencies are Clang’s Wasm ABI classifier and LLVM IR attributes like `sret`, `byval`, `returned`, and alignment. Study note: the file is a compact map of when Wasm scalarizes vs spills to memory.
