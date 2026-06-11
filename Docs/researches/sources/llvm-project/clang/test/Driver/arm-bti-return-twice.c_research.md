# Research: sources/llvm-project/clang/test/Driver/arm-bti-return-twice.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arm-bti-return-twice.c`
Purpose: checks that `-mno-bti-at-return-twice` adds target feature `+no-bti-at-return-twice` when branch protection `bti` is enabled, and that it is absent otherwise. Integration role: narrow regression test for a security-related Arm feature knob. Risk is only target-feature naming drift.
