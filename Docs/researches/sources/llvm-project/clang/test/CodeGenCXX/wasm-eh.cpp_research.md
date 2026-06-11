# Research: sources/llvm-project/clang/test/CodeGenCXX/wasm-eh.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/wasm-eh.cpp`
Purpose: extensive regression suite for WebAssembly native exception handling codegen under `-exception-model=wasm`, including catches, catch-all, cleanups, nested try/catch, rethrow, `noexcept`, and warning behavior for dynamic exception specs. Important symbols are `may_throw`, `dont_throw`, `Cleanup`, many test functions, and checks for `catchswitch`, `catchpad`, `cleanuppad`, `llvm.wasm.get.exception`, `llvm.wasm.rethrow`, and `__gxx_wasm_personality_v0`. Dependencies are Wasm EH backend support, C++ EH lowering, and warning flags like `-Wwasm-exception-spec`. Risk/study note: this file covers control-flow shape more than symbol linkage; it is the local reference for funclet-based Wasm EH lowering.
