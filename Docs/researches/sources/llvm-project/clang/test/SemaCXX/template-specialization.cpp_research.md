# Research: sources/llvm-project/clang/test/SemaCXX/template-specialization.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/template-specialization.cpp`
Purpose: mixed regression suite for template member call resolution and unusual specialization contexts. Important symbols: `A::template bar`, `B::foo<i>`, `GH70375::Outer::Inner<void>`, and `GH89374` matrix-style assignment / invalid partial specialization. Dependencies/integration: checks unresolved template member calls report normal errors, nested explicit specialization inside a class template works sufficiently to instantiate, and bad partial specialization does not derail later overload diagnostics. Risks/study notes: this file is about robustness around already-invalid templates as much as correctness.
