# Research: sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/dtor.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/dtor.cpp`
Purpose: C++20/C++23 test for constexpr destructors: virtual-base prohibition, body-content restrictions before C++23, and subobject destructor requirements. Symbols/config: namespaces `vbase`, `contents`, `subobject`, with mode-split expected warnings/errors. Integration/risk/study: modern constant-evaluation semantics test; risks are version gating and recursive subobject checks.
