# Research: sources/llvm-project/clang/test/OpenMP/allocate_messages.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/allocate_messages.cpp`
Purpose: broad negative test suite for `#pragma omp allocate` placement, name lookup, syntax, and storage-class restrictions. Important scenarios include malformed syntax, non-identifiers, undeclared names, references, incomplete types, member-scope requirements, namespace lookup/ambiguity, static local scope rules, immediate-substatement prohibition, and invalid use on `parallel allocate(...)`. Dependencies are OpenMP parser/Sema, C++ name lookup, and scope tracking. Risk/study note: this is the main semantic fence for what variables are legally attachable to `omp allocate`.
