# Research: sources/llvm-project/clang/test/Driver/debug-unsupported.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/debug-unsupported.c`
Purpose: ensures unsupported debug format flags (`-gstabs`, `-gcoff`, `-gxcoff`, etc.) are rejected. Role: diagnostic coverage for non-supported debug formats. Risk: unknown-option handling could become inconsistent.
