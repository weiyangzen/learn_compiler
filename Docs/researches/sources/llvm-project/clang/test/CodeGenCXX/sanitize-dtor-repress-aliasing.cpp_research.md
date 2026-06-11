# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-repress-aliasing.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-repress-aliasing.cpp`
Ensures the derived-class vtable contains only the derived destructors, not aliased base destructors, under MSan use-after-dtor mode. Its role is to prevent aliasing from bypassing instrumentation or confusing virtual dispatch metadata.
