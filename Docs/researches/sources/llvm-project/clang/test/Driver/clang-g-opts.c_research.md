# Research: sources/llvm-project/clang/test/Driver/clang-g-opts.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/clang-g-opts.c`
- Purpose: checks debug-info defaults and DWARF version policy under `-g`.
- Key coverage: no debug by default or with `-g0`, last-option-wins for `-g`/`-g0`, DWARF v5 on Linux, v4 on FreeBSD/Haiku, v2 on old Darwin/OpenBSD, and standalone debug on old Darwin.
- Dependencies/integration: `%clang -### -S`.
- Risks/study notes: platform-default DWARF policy is explicit here and may need adjustment as toolchain defaults evolve.
