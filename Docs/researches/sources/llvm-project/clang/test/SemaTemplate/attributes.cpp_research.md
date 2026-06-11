# Research: sources/llvm-project/clang/test/SemaTemplate/attributes.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/attributes.cpp`
Broad template+attribute suite. `attribute_aligned` tests dependent alignment and layout, `PR9049` covers CoreFoundation ownership attributes on templates, `attribute_annotate` is an extensive AST/FileCheck contract for `clang::annotate` on templates/statements/partial specializations/redeclarations with packs, and `preferred_name` validates diagnostics plus AST behavior for `clang::preferred_name`; `gh169072` adds a crash regression for templated `constructor`/`destructor` attributes. Integration role is template instantiation and attribute propagation across declarations and specializations; the main risk is either dropped instantiated attribute payloads or duplicate/inconsistent inheritance across redeclarations.
