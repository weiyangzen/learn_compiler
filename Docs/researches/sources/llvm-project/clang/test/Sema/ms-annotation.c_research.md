# Research: sources/llvm-project/clang/test/Sema/ms-annotation.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms-annotation.c`
- Purpose: verifies target support and argument validation for `__annotation`.
- Key config: Windows/UEFI targets versus unsupported Linux target, `-fms-extensions`; acceptable arguments must be wide string constants.
- Integration/risk/study: builtin availability is target-gated, so the same source intentionally produces either semantic argument errors or “builtin not supported” errors.
