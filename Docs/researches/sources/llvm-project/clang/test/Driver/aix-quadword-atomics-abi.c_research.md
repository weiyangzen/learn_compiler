# Research: sources/llvm-project/clang/test/Driver/aix-quadword-atomics-abi.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-quadword-atomics-abi.c`
Purpose: tests acceptance of `-mabi=quadword-atomics` only on 64-bit AIX and rejection on 32-bit AIX. Important checks use emitted cc1 args and unsupported-option diagnostics. Integration role: ABI-option gating for target width. Risk is low, but it depends on exact option spelling in diagnostics.
