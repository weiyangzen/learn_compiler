# Research: sources/llvm-project/clang/test/Sema/patchable-function-entry-attr.cpp

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/patchable-function-entry-attr.cpp`
- Purpose: verifies C++11 attribute spelling `[[gnu::patchable_function_entry(0)]]` across many targets, especially unsupported AIX behavior.
- Key config: multiple triples with `verify=silence` and special `AIX` expectations.
- Integration/risk/study: target-support gate plus spelling support.
