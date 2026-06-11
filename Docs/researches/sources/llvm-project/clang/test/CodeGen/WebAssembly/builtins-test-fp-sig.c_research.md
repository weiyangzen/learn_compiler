# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-test-fp-sig.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-test-fp-sig.c`
- Purpose/config: Tests `__builtin_wasm_test_function_pointer_signature` under GC-enabled WebAssembly (`+gc`), across `wasm32`, `wasm64`, and experimental multivalue ABI; also verifies the diagnostic when GC is absent. Important symbols are the function-pointer typedefs spanning plain functions, varargs, pointers, `__externref_t`, `__funcref`, and single-value struct/union ABI cases.
- Integration/risks/study notes: The key integration point is lowering to variadic `@llvm.wasm.ref.test.func` with poison/type tokens that encode the canonicalized function signature. Good study target for frontend ABI lowering because struct and union cases rely on normal calling-convention lowering rather than builtin-specific logic; risk is brittleness if ABI lowering conventions or token encoding change.
