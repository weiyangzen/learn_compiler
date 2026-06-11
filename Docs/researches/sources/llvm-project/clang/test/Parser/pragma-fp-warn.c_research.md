# Research: sources/llvm-project/clang/test/Parser/pragma-fp-warn.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-fp-warn.c`
- Purpose: target-support warning test for FP-related pragmas.
- Key details: on unsupported targets, `#pragma float_control`, `#pragma STDC FENV_ACCESS`, and `#pragma STDC FENV_ROUND` must warn as ignored; on supported targets (`EXPOK`) there are no diagnostics.
- Integration/risk/study notes: target gating rather than syntax.
