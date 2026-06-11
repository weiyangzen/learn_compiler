# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-sve-typeinfo.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-sve-typeinfo.cpp`
Purpose: checks RTTI/type-name emission for the raw scalable SVE builtin types and `__SVCount_t`. Each `typeid` must produce `fundamental_type_info` entries with the exact builtin-type name strings like `u10__SVInt8_t`. This is the scalable-type counterpart to the fixed-length test; risk is unstable builtin spelling or missing RTTI support for target-only fundamental types.
