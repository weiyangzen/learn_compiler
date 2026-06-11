# Research: sources/llvm-project/clang/test/Sema/vfprintf-valid-redecl.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/vfprintf-valid-redecl.c`
- Purpose: checks that a compatible `vfprintf` redeclaration is accepted, while also guarding a prior null-`TypeSourceInfo` crash path.
- Important symbols: optional `PREDECLARE` block defines `int vfprintf(void) { return 0; }`; later `int vfprintf();` triggers prototype deprecation plus header-inclusion guidance.
- Dependencies/integration: tested in C99 with and without `-DPREDECLARE`; exercises builtin redeclaration handling and missing-header notes for known libc functions.
- Risks/study notes: the key subtlety is interaction between builtins and user declarations before any real header is included.
