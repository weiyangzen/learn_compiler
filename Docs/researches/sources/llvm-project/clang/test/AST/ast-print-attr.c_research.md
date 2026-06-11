# Research: sources/llvm-project/clang/test/AST/ast-print-attr.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-attr.c`
Purpose: broad AST-print regression for attribute spelling/preservation in Objective-C++ mode. Important symbols include type aliases `A/B/C`, asm labels on `fun_asm`/`var_asm`, enum attribute `ns_error_domain`, ownership attributes on `fun_returns`/`fun_holds`, and a local `unused` variable. Risks/study notes: the file records known printer bugs for `cdecl` spelling/parentheses, so it doubles as executable documentation of current imperfections.
