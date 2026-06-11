# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/x86_64-arguments.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/x86_64-arguments.cpp`
Purpose: broad ABI classification suite for x86_64 Itanium argument passing and returns with inheritance, empty bases, member pointers, packed structs, unions, small aggregates, non-trivial types, and sret cases. Important symbols are the many `f0`–`f11` and namespace cases, with `OGCG` checks documenting concrete ABI lowering such as coerced scalars/vectors, `byval`, and `sret`; dependencies are `-no-enable-noundef-analysis`, target ABI rules, and Clang’s C++ aggregate classification. Integration role: serves as a parity/reference suite for CIR function signatures against classic codegen behavior; risk/study note: many CIR checks stop at function labels, so the classic LLVM checks remain the clearest guide to the exact ABI surface being matched.
