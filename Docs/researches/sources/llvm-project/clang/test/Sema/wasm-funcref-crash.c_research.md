# Research: sources/llvm-project/clang/test/Sema/wasm-funcref-crash.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/wasm-funcref-crash.c`
WebAssembly reference-types regression ensuring misuse of `__funcref` on non-function-pointer types emits semantic errors instead of crashing. It covers parameters, typedefs, globals, locals, and pointers-to-non-function types. Integration role is parser/Sema robustness for wasm-specific type attributes.
