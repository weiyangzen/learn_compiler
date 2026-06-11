# Research: sources/llvm-project/clang/test/Driver/ppc-cpus.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-cpus.c`
Validates PowerPC CPU-name normalization and tuning. It covers `-mcpu=native`, unknown CPU pass-through and backend rejection, aliases like `power9 -> pwr9`, `-mtune`, generic-equivalent CPUs, and explicit rejection of `-march=generic`; integration role is driver normalization of PPC CPU strings before cc1. Study note: this file distinguishes driver acceptance from backend validation very clearly.
