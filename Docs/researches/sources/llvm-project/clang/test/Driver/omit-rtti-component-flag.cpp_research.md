# Research: sources/llvm-project/clang/test/Driver/omit-rtti-component-flag.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/omit-rtti-component-flag.cpp`
- Purpose: checks forwarding of frontend-only experimental flag `-fexperimental-omit-vtable-rtti`.
- Important configuration: with `-fno-rtti`, `-Xclang -fexperimental-omit-vtable-rtti` should reach cc1; `-Xclang -fno-experimental-omit-vtable-rtti` should suppress it.
- Dependencies/integration: relies on `-Xclang` passthrough.
- Risks/study notes: option is intentionally experimental and not exposed as a normal driver flag.
