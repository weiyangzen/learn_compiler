# Research: sources/llvm-project/clang/test/CodeGenCXX/m64-ptr.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/m64-ptr.cpp`
- Purpose: regression that references/pointers stay as pointer-typed IR values on x86_64 rather than being coerced through integers.
- Important symbols/config: `StringRef`, `foo(StringRef)`, `bar(StringRef&)`.
- Dependencies/integration: x86_64 Darwin; `CHECK` just requires a pointer load before the call.
- Risks/study notes: historical miscodegen guard for 64-bit pointer handling.
