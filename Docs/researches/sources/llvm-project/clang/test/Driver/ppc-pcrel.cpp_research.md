# Research: sources/llvm-project/clang/test/Driver/ppc-pcrel.cpp

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-pcrel.cpp`
Focused toggle test for `-mpcrel`/`-mno-pcrel`. It checks cc1 `-target-feature +/-pcrel` and matching LLVM attribute `+/-pcrelative-memops`; integration role is simple flag plumbing once higher-level gating is already satisfied.
