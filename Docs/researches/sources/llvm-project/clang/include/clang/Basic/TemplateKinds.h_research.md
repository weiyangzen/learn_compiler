# Research: sources/llvm-project/clang/include/clang/Basic/TemplateKinds.h

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/TemplateKinds.h`
- Purpose: defines `TemplateNameKind`, the parser/Sema-facing classification of what an identifier names in template syntax.
- Important symbols/configuration: cases distinguish non-template, function/type/variable templates, dependent template names, undeclared assumed templates, and concept templates.
- Dependencies/integration: standalone enum in `clang`; comments tie it directly to diagnostics and C++20 parsing behavior.
- Risks/study notes: enum stability matters because comments state diagnostics depend on it; `TNK_Undeclared_template` encodes recovery/mandatory parsing behavior for ADL-only specialization parsing in C++20.
