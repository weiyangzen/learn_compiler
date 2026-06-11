# Research: sources/llvm-project/clang/test/DebugInfo/CXX/codeview-template-type.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-template-type.cpp`
Purpose: confirms non-type template args in CodeView names are canonicalized by value, so `foo<true>()` appears as `foo<1>`. Key symbol is `instantiate_foo`. Integration is debugger-facing template pretty-printing.
