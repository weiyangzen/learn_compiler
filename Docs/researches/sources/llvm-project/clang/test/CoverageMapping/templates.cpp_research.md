# Research: sources/llvm-project/clang/test/CoverageMapping/templates.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/templates.cpp`
Purpose: confirms coverage mapping for instantiated function templates and a structural-value non-type template crash case. Key symbols are `func<T>`, `unused<T>`, `tpl_fn<arr>()`, and `tpl_fn<&arr[1]>()`; integration is template instantiation-driven coverage emission. Study note: only instantiated `func<int>`/`func<bool>` should matter for mapping, while the structural-value namespace is primarily a no-crash guard.
