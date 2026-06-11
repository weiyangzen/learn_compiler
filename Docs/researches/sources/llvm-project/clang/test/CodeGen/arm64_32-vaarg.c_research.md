# Research: sources/llvm-project/clang/test/CodeGen/arm64_32-vaarg.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64_32-vaarg.c`
Purpose: arm64_32 Darwin varargs ABI test. Important symbols are `OneInt`, `OneLongLong`, `HFA`, `BigStruct`, `ThreeShorts` and the probes `test_int`, `test_longlong`, `test_hfa`, `test_hfa_return`, `test_bigstruct`, `test_threeshorts`; checks show 4-byte slot minimums, 8-byte realignment for `long long`, direct 16-byte HFA consumption, indirect passing for large structs, and `[N x i32]` coercion for under-aligned small structs. Dependency is `stdarg.h` and `llvm.ptrmask` for alignment. Integration role: preserves watchOS/arm64_32 compatibility rules distinct from normal AArch64. Risk/study note: this target’s slot-sizing rules are non-obvious and easy to accidentally “fix” toward generic AArch64 behavior.
