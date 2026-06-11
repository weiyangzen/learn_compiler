# Research: sources/llvm-project/clang/test/CodeCompletion/template-signature.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/template-signature.cpp`
Purpose: exercises how template argument lists and overload signatures are rendered in completion results. Key symbols are overloaded function templates, variable template `n`, template-template parameter `Collection`, and multiple `OPENING_PAREN_LOC` / `OVERLOAD` checks; integration is signature printing rather than semantic correctness alone; risk is regressions in placeholder elision, defaulted template args, or non-type parameter formatting.
