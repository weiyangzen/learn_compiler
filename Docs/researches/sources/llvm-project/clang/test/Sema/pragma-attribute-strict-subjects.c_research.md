# Research: sources/llvm-project/clang/test/Sema/pragma-attribute-strict-subjects.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-attribute-strict-subjects.c`
- Purpose: extensive validation of `#pragma clang attribute` subject matcher logic, including redundancy, contradiction, strict-subject-set enforcement, and language-mode-specific subjects.
- Key symbols: many `push` directives using `apply_to = any(...)`, attributes `annotate`, `abi_tag`, `objc_subclassing_restricted`.
- Integration/risk/study: this is the main semantic test for attribute subject matchers; valuable if studying how pragma-applied attributes are filtered before attachment.
