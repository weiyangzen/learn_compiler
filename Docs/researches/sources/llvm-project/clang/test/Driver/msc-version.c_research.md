# Research: sources/llvm-project/clang/test/Driver/msc-version.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/msc-version.c`
- Purpose: validates parsing and lowering of MS compatibility version flags.
- Important symbols/configuration: `-fms-compatibility-version=` formats populate `_MSC_VER`, `_MSC_FULL_VER`, `_MSC_BUILD`; `-fmsc-version` is converted to compatibility-version spelling; using both is rejected.
- Dependencies/integration: driver option normalization plus preprocessor macro emission on Windows targets.
- Risks/study notes: build/patch components beyond `_MSC_FULL_VER` precision are intentionally truncated in the macro mapping.
