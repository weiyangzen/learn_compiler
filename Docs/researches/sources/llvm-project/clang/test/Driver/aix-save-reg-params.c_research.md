# Research: sources/llvm-project/clang/test/Driver/aix-save-reg-params.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-save-reg-params.c`
Purpose: checks that `-msave-reg-params` is forwarded only when requested on AIX XCOFF targets. Integration role: small driver passthrough test for a PPC/AIX ABI-affecting option. Risk is only cc1 printout changes.
