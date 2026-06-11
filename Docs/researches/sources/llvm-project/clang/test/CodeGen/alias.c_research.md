# Research: sources/llvm-project/clang/test/CodeGen/alias.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alias.c`
Purpose: comprehensive alias codegen test for variables/functions/TLS/weak aliases, calling conventions, visibility/linkage inheritance, and asm output. Important symbols/config: `g0/g1`, `TL_WITH_ALIAS/__libc_errno`, `f0/f1`, `foo1/foo`, `inner/inner_a`, `test8_*`, `test10_foo`, `test12_alias`, `test13_alias`, plus prefixes `CHECKBASIC/CHECKCC/CHECKASM/CHECKGLOBALS`; integration role is GNU alias lowering to LLVM aliases and symbol emission. Risks/study notes: aliases must preserve aliasee emission, TLS-ness, linkage, CC, and avoid emitting misleading `.size` directives for assembly aliases.
