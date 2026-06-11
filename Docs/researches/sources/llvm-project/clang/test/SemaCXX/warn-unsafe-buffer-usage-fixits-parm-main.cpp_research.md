# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-main.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-main.cpp`
Purpose: confirms that unsafe pointer parameters of `main` are diagnosed but never auto-fixed. The only target is `argv`, used as a 2D pointer via `argv[5][5]`. Integration role is policy: `main` has ABI/signature constraints, so fix-it suppression is intentional. Study note: this is a simple guardrail test.
