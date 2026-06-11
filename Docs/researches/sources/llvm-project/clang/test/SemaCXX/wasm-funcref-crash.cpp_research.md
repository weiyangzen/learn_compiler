# Research: sources/llvm-project/clang/test/SemaCXX/wasm-funcref-crash.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/wasm-funcref-crash.cpp`
Crash regression for invalid `__funcref` usage on non-function-pointer types in C++. It expects real semantic errors instead of an ICE for globals, typedefs, locals, and malformed parameters. Integration role is robust attribute validation on the wasm reference-types path.
