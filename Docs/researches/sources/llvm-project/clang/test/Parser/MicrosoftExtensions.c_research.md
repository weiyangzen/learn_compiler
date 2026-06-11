# Research: sources/llvm-project/clang/test/Parser/MicrosoftExtensions.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/MicrosoftExtensions.c`
Purpose: C-mode parser coverage for a wide range of Microsoft extensions. It exercises calling conventions, `__declspec`, pointer qualifiers (`__ptr32`, `__sptr`, `__w64`), SAL-style attributes, `__noop`/`__assume`/`__debugbreak`, `_alignof`, charify `#@`, alignment before record keys, and scope rules in switch statements. Integration role is syntax acceptance/rejection and diagnostic quality under `-fms-extensions`.
