# Research: sources/llvm-project/clang/test/SemaCXX/align-x86-abi7.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/align-x86-abi7.cpp`
Purpose: locks down legacy x86 Darwin alignment behavior under `-fclang-abi-compat=7`. `check_alignment<T, Preferred>` uses `static_assert` on `__alignof__` and `alignof` for scalars, arrays, and large enums. Integration role is ABI-compat semantic surface rather than codegen; study note: this file exists to prevent modern x86 alignment logic from breaking old ABI modes.
