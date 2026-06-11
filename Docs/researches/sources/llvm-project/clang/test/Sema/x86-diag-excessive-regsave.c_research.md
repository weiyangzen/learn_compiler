# Research: sources/llvm-project/clang/test/Sema/x86-diag-excessive-regsave.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/x86-diag-excessive-regsave.c`
Tests warnings for calls from `no_caller_saved_registers` and `interrupt` functions into ordinary callees on x86_64, with variants suppressing diagnostics when `NO_CALLER_SAVED_REGS` or `GPRONLY` is active. Core symbols are `foo`, `no_caller_saved_registers`, and `interrupt`; risk is target-feature-sensitive warning gating rather than semantics.
