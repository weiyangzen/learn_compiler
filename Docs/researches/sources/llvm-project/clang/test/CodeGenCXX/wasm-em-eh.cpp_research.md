# Research: sources/llvm-project/clang/test/CodeGenCXX/wasm-em-eh.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/wasm-em-eh.cpp`
Purpose: ensure Emscripten-style EH still lowers `noexcept` throws through the JS-style landingpad path, calling `__clang_call_terminate`. Important symbols are `noexcept_throw` and the expected `landingpad { ptr, i32 }` sequence. Dependencies are the wasm32-emscripten target and legacy EH model rather than native Wasm EH. Study note: useful contrast with `wasm-eh.cpp`, since the personality/control-flow model is completely different.
