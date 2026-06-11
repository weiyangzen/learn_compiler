# Research: sources/llvm-project/clang/test/CodeGen/regparm.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/regparm.c`
Purpose: smaller regression around `regparm` combined with `stdcall`, typedef’d function pointers, and PR7025. Important symbols are macro `FASTCALL`, typedef `FType`, global `bar`, external `reduced`, and `f1`/`main`; checks confirm regparm affects direct calls and that the function-pointer call keeps `x86_stdcallcc` with `inreg` parameters. Dependencies are i386 cc1 and `FileCheck`; integration role is to cover convention composition, not just standalone regparm lowering. Risk/study notes: mixed calling conventions on function pointers are an easy place for ABI mismatches.
