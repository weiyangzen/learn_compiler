# Research: sources/llvm-project/clang/test/Driver/aix-rtlib.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-rtlib.c`
Purpose: confirms `-print-libgcc-file-name` on AIX resolves to compiler-rt builtins archives, including per-target runtime dir layouts. Important checks distinguish `lib/aix/libclang_rt.builtins-powerpc{,64}.a` from `lib/<triple>/libclang_rt.builtins.a`. Integration role: guards runtime lookup policy and naming conventions.
