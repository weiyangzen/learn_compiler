# Research: sources/llvm-project/clang/test/Sema/pragma-export-failing.cpp

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-export-failing.cpp`
C++ counterpart for failing `#pragma export` handling on z/OS. It stresses parser ambiguities around function-like names in namespaces, unresolved overload lookup, and illegal use inside a template/class scope. Integration is C++ name parsing plus z/OS pragma semantics; study missing-`)` warnings and scope restrictions.
