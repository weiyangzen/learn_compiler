# Research: sources/llvm-project/clang/test/PCH/cxx-explicit-specifier.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-explicit-specifier.cpp`
Purpose: large regression for C++20 `explicit(bool)` on constructors, conversion functions, deduction guides, and inheriting constructors through PCH. Important symbols span namespaces `inheriting_constructor`, `basic`, `templ`, and `guide`, with AST-print checks and expected overload-resolution diagnostics after import. Dependencies/integration: evaluated explicit specifiers, CTAD, conversion ranking, template dependence, and inheriting-constructor propagation. Risk/study note: high semantic density; this is one of the strongest C++20 PCH stress tests in the set.
