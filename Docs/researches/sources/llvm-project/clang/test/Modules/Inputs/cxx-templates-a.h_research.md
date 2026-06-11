# Research: sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-a.h`
One half of a broad template-merge fixture: overloaded templates, partial/explcit specializations, ADL/deferred lookup, enum uses, alias templates, anonymous decls, and injected-class-name tests. Depends on `cxx_templates_common`; role is cross-module template-merging baseline. Risk/study: nearly every construct is there to probe delayed lookup or specialization merging.
