# Research: sources/llvm-project/clang/test/SemaCXX/qualified-names-diag.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/qualified-names-diag.cpp`
Diagnostic-quality test for printing deeply qualified names and incomplete-type references in errors. It uses `foo::wibble::x`, `::foo::wibble::bar::wonka::x::y`, and `bar::incomplete` to force readable types in binary-operator and `sizeof` diagnostics, plus a fully-qualified pointer-to-member declaration at file scope. Integration role is user-facing diagnostic formatting; risk is mostly churn in pretty-printing output.
