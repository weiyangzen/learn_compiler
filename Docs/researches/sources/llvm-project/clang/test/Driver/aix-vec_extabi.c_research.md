# Research: sources/llvm-project/clang/test/Driver/aix-vec_extabi.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-vec_extabi.c`
Purpose: tests PowerPC AIX vector ABI selection, ensuring `-mabi=vec-extabi` is forwarded and default/`vec-default` modes do not emit it. Integration role: ABI-switch passthrough coverage. Visible risk: the prompt shows a stray `/` line before `EXTABI`, which is worth checking in the actual source because it could be an accidental typo.
