# Research: sources/llvm-project/clang/test/Driver/wasm64-unknown-unknown.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/wasm64-unknown-unknown.cpp`
wasm64 equivalent of the prior ABI test. Key differences visible here are 64-bit `long`, pointers, `size_t`, and `va_list`, while `long double` remains `fp128`. Useful side-by-side study material for wasm32 vs wasm64 data models.
