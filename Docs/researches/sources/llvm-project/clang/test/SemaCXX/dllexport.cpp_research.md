# Research: sources/llvm-project/clang/test/SemaCXX/dllexport.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dllexport.cpp`
Purpose: master suite for `dllexport` semantics across variables, functions, templates, classes, members, inheritance propagation, deleted/defaulted members, lambdas, and target-specific behavior across MSVC/MinGW/Itanium/PS. Important symbols span the entire file: export/import precedence cases, exported templates and specializations, `ExportMembers`, `ExportDefaulted*`, `MemFunTmpl`, `ExportClassTmplMembers`, and inherited-constructor warnings; config matrix is extensive and warning-sensitive. Integration role: cornerstone ABI/Sema test for Windows-style DLL attributes and propagation rules; risk is very high because changes affect linkage checks, template instantiation, attribute merging, and target-specific diagnostics.
