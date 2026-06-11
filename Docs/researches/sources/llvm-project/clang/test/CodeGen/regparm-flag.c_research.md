# Research: sources/llvm-project/clang/test/CodeGen/regparm-flag.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/regparm-flag.c`
Purpose: verifies i386 `-mregparm` flag effects on normal calls and on sanitizer runtime declarations. Important symbols are `f1`, `f2`, `f0`, `access`, and the `RUNTIME0/1/2` checks that show how `__ubsan_handle_out_of_bounds_abort` parameters acquire `inreg` as regparm increases. Dependencies are cc1 i386 codegen plus array-bounds UBSan; integration role is to ensure frontend attributes/flags propagate consistently into both user calls and compiler-emitted runtime hooks. Risk/study notes: sanitizer helper ABI must match the compilation unit’s calling convention or runtime calls will be wrong in instrumented code.
