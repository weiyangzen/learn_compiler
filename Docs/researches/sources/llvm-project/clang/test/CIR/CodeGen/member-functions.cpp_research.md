# Research: sources/llvm-project/clang/test/CIR/CodeGen/member-functions.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/member-functions.cpp`
- Purpose: checks basic non-virtual member function definitions and calls.
- Important symbols/configuration: `struct C`, `C::f`, `C::f2`, and caller `test1`; CIR models implicit `this` as the first parameter and stack-allocates named parameter slots.
- Dependencies/integration: baseline C++ method ABI coverage in CIR, including mangled names and instance-call syntax lowering to ordinary calls with `this`.
- Risks/study notes: intentionally simple; good reference for reading more complex member-call tests elsewhere.
