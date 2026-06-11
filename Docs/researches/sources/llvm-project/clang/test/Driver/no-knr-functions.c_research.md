# Research: sources/llvm-project/clang/test/Driver/no-knr-functions.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/no-knr-functions.c`
- Purpose: ensures old K&R-function mode cannot be re-enabled and that the accepted spelling is only `-fno-knr-functions`.
- Important configuration: `-fknr-functions` and doubled-negative `-fno-no-knr-functions` are unknown; `-fno-knr-functions` is accepted and not warned unused.
- Dependencies/integration: option surface validation only.
- Risks/study notes: this is a command-line contract test, not a language behavior test.
