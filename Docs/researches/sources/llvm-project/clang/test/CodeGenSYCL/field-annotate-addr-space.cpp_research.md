# Research: sources/llvm-project/clang/test/CodeGenSYCL/field-annotate-addr-space.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/field-annotate-addr-space.cpp`
- Purpose: Regression test for `[[clang::annotate]]` on a field whose pointer type lives in SYCL generic AS4.
- Important symbols/config: `HasField::a`, annotation string constant in AS1, expected `llvm.ptr.annotation.p4.p1`.
- Dependencies/integration/risk: Guards an earlier assertion around mismatched bitcast address spaces. Study note: the key detail is annotation intrinsic specialization by source and annotation pointer address spaces.
