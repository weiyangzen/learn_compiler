# Research: sources/llvm-project/clang/test/CodeGenCXX/int64_uint64.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/int64_uint64.cpp`
- Purpose: tests mangling of `int64_t` / `uint64_t` across ARM and AArch64 where the typedef underlying type differs.
- Important symbols/config: includes `arm_neon.h`; functions `f1`..`f4` over scalar and pointer forms.
- Dependencies/integration: ARM and AArch64 targets, with and without experimental constant interpreter.
- Risks/study notes: ABI spelling test driven by typedef canonicalization per target.
