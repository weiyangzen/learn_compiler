# Research: sources/llvm-project/clang/test/SemaCXX/wchar_t.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/wchar_t.cpp`
Basic builtin-type regression for `wchar_t`: cannot be signed/unsigned, works in template/operator contexts, wide string literal concatenation is fine, and assigning `wchar_t*` to `char*` diagnoses without crashing. `SKIP_ERROR_TESTS` gates only the pointer-conversion regression.
