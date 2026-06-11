# Research: sources/llvm-project/clang/test/Sema/vfprintf-invalid-redecl.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/vfprintf-invalid-redecl.c`
- Purpose: ensures an incompatible redeclaration of builtin `vfprintf` only warns, matching autoconf expectations.
- Important symbols: `char vfprintf();` is intentionally wrong relative to the library builtin.
- Dependencies/integration: simple `-verify` test for builtin function redeclaration diagnostics.
- Risks/study notes: integration value is compatibility, not correctness; front-end must avoid hard failure even when the builtin signature is clearly mismatched.
