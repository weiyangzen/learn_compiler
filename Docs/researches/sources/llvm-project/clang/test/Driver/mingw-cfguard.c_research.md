# Research: sources/llvm-project/clang/test/Driver/mingw-cfguard.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mingw-cfguard.c`
Purpose: tests MinGW control-flow-guard option mapping from `-mguard=` to cc1 and linker flags. `cf` enables `-cfguard` plus `--guard-cf`, `cf-nochecks` uses `-cfguard-no-checks` plus `--guard-cf`, and `none` adds `--no-guard-cf`. Integration role: Windows security flag plumbing for GNU toolchains. Study note: invalid values are rejected in the driver.
