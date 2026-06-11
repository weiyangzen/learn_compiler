# Research: sources/llvm-project/clang/test/OpenMP/task_depend_template_call_ast_print.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_depend_template_call_ast_print.cpp`
- Purpose: AST-printing regression for template-dependent calls inside `depend(iterator(...), in: ...)` on a task directive.
- Important configuration: uses `-ast-print` plus a PCH round-trip; `expected-no-diagnostics` means the printed form is the assertion surface.
- Symbols/dependencies: template `vector<T>::at(long)`, templated `foo(int n)`, and `FileCheck` lines that require canonical printed spelling `iterator(int i = 0:n)`.
- Integration role: ensures parsed OpenMP clauses survive template instantiation and serialization, then print back in a stable form.
- Risks/study notes: mostly a pretty-print/serialization guard; useful when investigating AST node preservation for `OMPDependClause` with iterator variables.
