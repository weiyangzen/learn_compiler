# Research: sources/llvm-project/clang/test/CodeGenCXX/wasm-sanitize-vptr.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/wasm-sanitize-vptr.cpp`
Purpose: ensure `-fsanitize=vptr` inserts dynamic type cache miss checks correctly on wasm32-emscripten for invalid `static_cast` to a derived reference. Important symbols are polymorphic `S`, derived `T`, and `bad_static_cast`. Dependencies are UBSan vptr instrumentation and Wasm codegen. Study note: this is small but ABI-relevant because it proves RTTI/vptr sanitizer hooks still compose on Wasm.
