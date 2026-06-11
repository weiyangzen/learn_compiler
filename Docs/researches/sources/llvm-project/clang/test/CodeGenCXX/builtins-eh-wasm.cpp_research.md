# Research: sources/llvm-project/clang/test/CodeGenCXX/builtins-eh-wasm.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtins-eh-wasm.cpp`
- Purpose: checks WebAssembly exception-handling builtins inside `try` regions use EH-aware call lowering.
- Key pieces: `throw_in_try` uses `__builtin_wasm_throw`, `rethrow_in_try` uses `__builtin_wasm_rethrow`; RUN line enables wasm EH features explicitly.
- Integration / risks / study notes: asserts `invoke` to `llvm.wasm.throw` / `llvm.wasm.rethrow` rather than plain calls; tightly coupled to wasm target-feature configuration.
