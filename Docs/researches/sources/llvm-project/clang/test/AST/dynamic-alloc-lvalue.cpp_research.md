# Research: sources/llvm-project/clang/test/AST/dynamic-alloc-lvalue.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/dynamic-alloc-lvalue.cpp`
PCH-only crash regression for serialization of `DynamicAllocLValue` APValues. The file is intentionally tiny: `const A &w = A{ new int(10) };` exists solely to ensure deserialization does not crash.
