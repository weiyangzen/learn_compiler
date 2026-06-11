# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-rotate.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-rotate.c`
- Purpose/config: Verifies builtin rotate lowering for `__builtin_rotateleft32` and `__builtin_rotateleft64` on wasm32/wasm64. The checks expect `llvm.fshl.i32`/`llvm.fshl.i64` after masking and, on wasm32, widening/truncation around `unsigned long`.
- Integration/risks/study notes: Important detail is ABI-dependent `unsigned long`: `test64` returns `i32` on wasm32 and `i64` on wasm64. This is a canonical example of builtin-to-generic-LLVM intrinsic lowering rather than wasm-specific intrinsics.
