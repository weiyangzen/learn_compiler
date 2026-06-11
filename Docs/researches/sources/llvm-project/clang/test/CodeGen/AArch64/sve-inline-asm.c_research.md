# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-inline-asm.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-inline-asm.c`
Purpose: verifies inline-asm clobber naming for SVE Z/P registers and SME2.1 PN predicate-as-counter registers.

Important symbols/configuration: `RUN` lines enable `+sve +sve2p1` and check both IR emission and plain assembly generation. `test_sve_asm` clobbers `z0`, `z31`, `p0`, `p15`; `test_sve2p1_asm` uses `pn0`, `pn8`, `pn15`, and `p3`. `FileCheck` validates the IR clobber list spelling such as `~{pn0}` and `~{p3}`.

Dependencies/integration role: depends on Clang inline-asm parser and AArch64 register-name mapping for newer predicate namespace forms introduced with SME2.1/SVE2.1-adjacent support.

Risks: very narrow coverage; it checks clobber plumbing, not operand constraints or instruction encoding. Register-class naming regressions would be caught, but broader asm integration issues would not.

Study notes: the key distinction is between standard predicate registers (`pN`) and PN registers (`pnN`) used by newer architectural features; this file proves both survive through to LLVM IR clobber syntax correctly.
