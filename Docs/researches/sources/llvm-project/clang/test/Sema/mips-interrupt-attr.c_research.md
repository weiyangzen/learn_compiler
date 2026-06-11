# Research: sources/llvm-project/clang/test/Sema/mips-interrupt-attr.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/mips-interrupt-attr.c`
- Purpose: validates MIPS `interrupt` attribute parsing, argument checking, target-specific accepted strings, and incompatibility with `mips16`.
- Key symbols: many `foo*` functions with `interrupt(...)`, plus invalid application to variable `test`.
- Integration/risk/study: this is target ABI policy encoded in Sema; diagnostics distinguish parse errors, unsupported arguments, wrong return/parameter shape, and mutually exclusive attributes.
