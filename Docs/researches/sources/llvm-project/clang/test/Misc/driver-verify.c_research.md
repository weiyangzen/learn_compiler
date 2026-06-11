# Research: sources/llvm-project/clang/test/Misc/driver-verify.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/driver-verify.c`
- Purpose/integration: checks that `-verify` is rejected by the driver and only accepted through `-Xclang -verify`, while `clang_cc1` still accepts it directly.
- Risks/study notes: important front-end/driver interface boundary.
