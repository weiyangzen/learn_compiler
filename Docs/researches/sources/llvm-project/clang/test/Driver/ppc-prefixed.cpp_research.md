# Research: sources/llvm-project/clang/test/Driver/ppc-prefixed.cpp

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-prefixed.cpp`
Parallel to `ppc-pcrel.cpp`, but for `-mprefixed`/`-mno-prefixed`. It locks both driver feature flags and IR attribute `+/-prefix-instrs`, serving as the narrow regression test for prefixed-instruction enablement.
