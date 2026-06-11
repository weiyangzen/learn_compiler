# Research: sources/llvm-project/clang/test/SemaCXX/vla-construct.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/vla-construct.cpp`
Purpose: runtime-ish semantic test for constructing/destructing C++ VLAs with exceptions enabled, including correct `sizeof` behavior and unwind-safe destructor execution. Important symbols are `S` with side-effecting ctor/dtor, `print`, `test`, and `main`; integration role is Sema acceptance of Clang VLA extension plus codegen-relevant layout/cleanup behavior. Risks/study notes: GNU extension acceptance is contrasted with `-pedantic-errors`, and this test is ABI-relevant because destructor ordering for VLA elements must be synthesized correctly.
