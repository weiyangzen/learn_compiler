# Research: sources/llvm-project/clang/test/SemaCXX/has_unique_object_reps_member_ptr.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/has_unique_object_reps_member_ptr.cpp`
Purpose: checks `__has_unique_object_representations` for member-function-pointer types and structs containing them across Linux/Windows and 32/64-bit ABIs. Symbols/config: virtual inheritance hierarchy `Base`/`A`, member pointer `p = &A::n`, and structs `B`, `C`. Dependencies/integration: ABI-sensitive trait test with different expectations on Win32 due to padding. Risks/study: good example that the trait depends on representation details, not just source-level type shape.
