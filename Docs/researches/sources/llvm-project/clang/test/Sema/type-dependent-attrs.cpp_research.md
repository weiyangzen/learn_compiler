# Research: sources/llvm-project/clang/test/Sema/type-dependent-attrs.cpp

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/type-dependent-attrs.cpp`
- Purpose: C++ counterpart for type-dependent attribute checking, here using `[[gnu::init_priority]]` with `auto` and template instantiations.
- Important symbols/configuration: namespaces `InitPriorityAttribute`, `S1/S2`, template `ST<T>`, and invalid cross-type initializations.
- Dependencies/integration: `%clang_cc1 -verify`; mostly validates that init-priority parsing coexists with normal type deduction and conversion diagnostics.
- Risks/study notes: attribute itself is not the failure source in invalid cases; this file ensures attribute presence does not mask ordinary conversion errors.
