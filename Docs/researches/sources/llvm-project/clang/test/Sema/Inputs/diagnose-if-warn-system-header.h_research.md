# Research: sources/llvm-project/clang/test/Sema/Inputs/diagnose-if-warn-system-header.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/diagnose-if-warn-system-header.h`
Purpose: system-header fixture for `diagnose_if` warnings. Key symbol is `system_header_func` carrying `__attribute__((diagnose_if(..., "warning")))`, plus a local call expected to warn. Role: ensures warnings from a system header can still surface with the right note provenance.
