# Research: sources/llvm-project/clang/test/Driver/wasm32-unknown-unknown.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/wasm32-unknown-unknown.cpp`
IR-level ABI test for wasm32 data model: alignments, hidden globals by default, `_GNU_SOURCE` / `_REENTRANT`, return type lowering, and `sizeof` expectations via template instantiations. Important study notes: `long` and pointer are 32-bit, `long double` is `fp128`, and `pthread` defines `_REENTRANT`.
