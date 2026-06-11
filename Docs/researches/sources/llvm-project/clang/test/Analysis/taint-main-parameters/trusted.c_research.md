# Research: sources/llvm-project/clang/test/Analysis/taint-main-parameters/trusted.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/trusted.c`
Purpose: verifies `assume-controlled-environment=true` suppresses taint seeding for `argc/argv`, so any eventual sink warning must attribute taint to `scanf`, not startup parameters. The test deliberately propagates taint from user input into `filename` and then into `cmd`. Integration role: checks diagnostic origin selection under trusted-environment mode. Risk is stale origin notes still pointing to `argv`.
