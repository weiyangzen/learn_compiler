# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-incomplete-typo-suggested-error-limit.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-incomplete-typo-suggested-error-limit.cpp`
Purpose: regression for typo correction to an incomplete type (`String` -> `string`) under `-ferror-limit=1`, ensuring no assertion after the primary diagnostic. Key symbols are `single<SetKeyType>` and typoed `String`; integration is typo correction + error-limit behavior.
