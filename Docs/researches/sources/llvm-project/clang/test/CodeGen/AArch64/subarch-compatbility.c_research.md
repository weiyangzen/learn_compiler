# Research: sources/llvm-project/clang/test/CodeGen/AArch64/subarch-compatbility.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/subarch-compatbility.c`
Purpose: checks that AArch64 subarchitecture target attributes are considered compatible in successor-to-predecessor inline chains.

Important symbols/configuration: a sequence of `__attribute__((__always_inline__, target("v8a")))` through `target("v9.3a")` functions each calls the previous generation. The `RUN` line compiles for `-march=armv9.3-a` and `CHECK-NOT` ensures no target-feature inline incompatibility diagnostics or unrecognized-feature errors appear.

Dependencies/integration role: depends on Clang target-attribute parsing and compatibility rules for Arm subarch evolution. This is a frontend attribute/diagnostic regression test, not an IR-shape test.

Risks: the file is intentionally negative-only; it checks absence of errors, so accidental weakening of the test signal is possible. There is also a typo in the filename/content (“compatbility” / “ableto”), but it does not affect behavior.

Study notes: the chain demonstrates the intended monotonic compatibility relation: newer architecture targets may inline older-target functions when features are a superset.
