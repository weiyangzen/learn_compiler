# Research: sources/llvm-project/clang/test/Parser/declspec-recovery.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/declspec-recovery.c`
- Purpose: ensures parser recovery when `__declspec` syntax is used without enabling Microsoft/declspec support.
- Key details: function and property declarations both emit the same “not enabled” diagnostic under an i386 triple. `struct S` confirms recovery continues to later members.
- Integration/risk/study notes: narrow feature-gating test; useful for checking disabled-extension diagnostics happen early and cleanly.
