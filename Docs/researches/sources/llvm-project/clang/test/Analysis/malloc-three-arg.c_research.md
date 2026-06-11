# Research: sources/llvm-project/clang/test/Analysis/malloc-three-arg.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-three-arg.c`
- Purpose: FreeBSD triple-specific regression for 3-argument `malloc` with zeroing flag semantics.
- Key configuration: `x86_64-unknown-freebsd`.
- Important symbols: `M_ZERO`, `malloc(size, NULL, flags)`, `struct test`, `foo`.
- Dependencies: simulator header for base declarations.
- Integration role: parallels `kmalloc-linux.c` but for FreeBSD ABI/prototype conventions.
- Risks/study notes: expected warning text here says `undefined` rather than `uninitialized`, so it also locks diagnostic wording.
