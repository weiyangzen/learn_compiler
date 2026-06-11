# Research: sources/llvm-project/clang/test/Driver/aarch64-v97a.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-v97a.c`
Purpose: Armv9.7-A coverage for base defaults `+fprcvt` and `+sve2p3`, plus additional suffix-enabled features like `+sme2p3`, `+sve-b16mm`, `+f16mm`, `+lscp`, `+tlbid`, `+mtetc`, and `+gcie`. Dependencies are `%clang` and FileCheck on generic CPU. Study note: together with `aarch64-vfat.c`, this shows the newest visible feature namespace in this subset.
