# Research: sources/llvm-project/clang/test/Driver/biarch.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/biarch.c`
- Purpose: verifies `-m32/-m64` triple rewriting for NetBSD biarch targets.
- Key coverage: x86, SPARC, MIPS family remaps; ARMv6 NetBSD default CPU/triple; sparcel linker gets `-EL`.
- Dependencies/integration: `%clang -###`, `FileCheck`.
- Risks/study notes: combines compile-triple and linker-endianness checks, so canonicalization changes can have wide fallout.
