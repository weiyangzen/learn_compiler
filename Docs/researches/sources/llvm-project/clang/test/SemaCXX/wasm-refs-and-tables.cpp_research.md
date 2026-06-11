# Research: sources/llvm-project/clang/test/SemaCXX/wasm-refs-and-tables.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/wasm-refs-and-tables.cpp`
Semantic restrictions test for WebAssembly reference and table types in C++. Globals are allowed, but exception specifications, throwing/catching, and returning tables/ref types are rejected. This is ABI/toolchain-relevant because wasm references are sizeless and have nonstandard restrictions.
