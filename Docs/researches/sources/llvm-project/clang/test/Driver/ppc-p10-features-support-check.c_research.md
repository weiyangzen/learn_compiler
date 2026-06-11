# Research: sources/llvm-project/clang/test/Driver/ppc-p10-features-support-check.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-p10-features-support-check.c`
Feature-gating suite for Power10-only options: `-mpaired-vector-memops`, `-mprefixed`, and `-mpcrel`, including the dependency that `-mpcrel` requires both `-mcpu=pwr10` and `-mprefixed`. Integration role is tight option validation plus IR feature emission (`+paired-vector-memops`, `+prefix-instrs`, `+pcrelative-memops`). Study note: this file is the clearest source for the dependency chain among new P10 memory/addressing features.
