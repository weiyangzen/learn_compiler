# Research: sources/llvm-project/clang/test/Sema/alias-unused.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/alias-unused.cpp`
ELF-side counterpart to the previous file for alias and ifunc usage tracking. It verifies that aliases/ifuncs can mark specific statics as used, but only when the demangled target can be resolved; overloads, namespaces, templates, and resolver overloads expose edge cases and current limitations. Integration role is warning suppression logic tied to alias target lookup.
