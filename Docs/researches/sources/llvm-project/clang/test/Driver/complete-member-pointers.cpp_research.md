# Research: sources/llvm-project/clang/test/Driver/complete-member-pointers.cpp

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/complete-member-pointers.cpp`
- Purpose: checks propagation and cancellation of `-fcomplete-member-pointers`.
- Important config: GCC-style and `clang_cl` invocations; `NOFLAG-NOT` ensures negation removes the flag.
- Integration role: tiny C++ ABI/semantics option-lowering regression.
- Risk/study note: narrow precedence test only.
