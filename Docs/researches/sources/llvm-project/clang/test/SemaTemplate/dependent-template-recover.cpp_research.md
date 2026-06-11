# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-template-recover.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-template-recover.cpp`
Purpose: recovery test for missing `template` keyword before dependent template names, especially in ambiguous `<` parsing contexts. Key symbols are `X::f`, `not_missing_template`, `Y::g`, `PR9401`, and `templ_spec`; integration is parser/Sema error recovery under `-verify`, with risk in choosing the right tokenization heuristic and preferring “missing `template`” over unrelated parse errors.
