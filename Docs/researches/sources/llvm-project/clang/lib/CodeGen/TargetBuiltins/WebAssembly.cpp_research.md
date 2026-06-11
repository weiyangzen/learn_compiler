# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/WebAssembly.cpp

Source group: `group-004894-4e11d74efa31`
Grouped report: `Docs/researches/groups/group-004894-4e11d74efa31_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/WebAssembly.cpp`
- Purpose: lowers WebAssembly-specific builtins spanning memories, tables, TLS, exceptions, atomics, numeric conversions, SIMD/Relaxed SIMD, reference types, and table operations.
- Important symbols: `EmitWebAssemblyBuiltinExpr`; notable special cases include `__builtin_wasm_throw`/`rethrow` using `EmitRuntimeCallOrInvoke`, `__builtin_wasm_test_function_pointer_signature` encoding function type info as poison varargs, and table builtins selecting externref vs funcref intrinsics from static types.
- Dependencies: `CGBuiltin.h`, `llvm/IR/IntrinsicsWebAssembly.h`, standard LLVM intrinsics like `minimum`, `maximum`, `fptosi_sat`, `sqrt`, plus array-to-pointer decay for wasm table builtins.
- Integration role: maps Clang’s wasm builtin API directly onto LLVM wasm intrinsics and synthesizes a few operations in generic IR (`abs` for integer SIMD, shuffle result widening for some truncation builtins).
- Risks: many cases rely on static type assertions, especially table/reference builtins; shuffle lanes are expected to be constant integer expressions; `table_copy` visibly passes `{TableX, TableY, SrcIdx, DstIdx, NElems}`, so operand order must match the intrinsic exactly.
- Study notes: this file is broad rather than deep. The most non-obvious part is reference/table lowering, where the static C type is used to choose the intrinsic or to smuggle signature metadata into IR.
