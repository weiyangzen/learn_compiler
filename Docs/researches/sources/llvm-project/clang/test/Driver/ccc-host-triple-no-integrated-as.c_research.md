# Research: sources/llvm-project/clang/test/Driver/ccc-host-triple-no-integrated-as.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/ccc-host-triple-no-integrated-as.c`
- Purpose: ensures `-no-integrated-as` works for Mach-O Win32 host triples.
- Key coverage: `-cc1` still runs, no `-cc1as` job appears, and correct `-arch` is passed for i386/x86_64.
- Dependencies/integration: `%clang -### -c -target *-pc-win32-macho`.
- Risks/study notes: corner-case host/target combination.
