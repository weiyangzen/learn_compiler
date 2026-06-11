# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-inline-asm-clobber.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-inline-asm-clobber.c`
- Purpose: checks RISC-V-specific inline asm clobber names lower to LLVM asm clobber strings.
- Important symbols/config: functions use clobbers `fflags`, `frm`, `vtype`, `vl`, `vxsat`, `vxrm`.
- Dependencies: no headers; `FileCheck` looks for `asm sideeffect "", "~{...}"()`.
- Integration role: verifies target-specific register/state names are accepted and mapped consistently for both RV32 and RV64.
- Risks: narrow coverage, but exact clobber spelling is the contract.
- Study notes: these are CSR/state clobbers, not general-purpose registers, so this test sits at the frontend constraint parser boundary.
