# Research: sources/linux/arch/riscv/kernel/vdso/Makefile

## Purpose
This Kbuild fragment controls how `sources/linux/arch/riscv/kernel/vdso/Makefile` contributes objects, flags, and generated artifacts to the RISC-V kernel build.

## Important APIs/Data Structures
Important build declarations include `vdso-syms += vgettimeofday`; `vdso-syms += getcpu`; `vdso-syms += flush_icache`; `vdso-syms += hwprobe`; `vdso-syms += sys_hwprobe`; `vdso-syms += getrandom`; `ccflags-y += -DVDSO_CFI=1`; `asflags-y += -DVDSO_CFI=1`.

## Control Flow
The file is declarative: Kbuild evaluates symbol lists and per-object flags in order, then uses the generated target rules to produce the final arch objects.

## Dependencies
The file relies on assembler directives, shell context, or Kbuild/Kconfig state more than ordinary C include dependencies. The surrounding configuration directly decides whether these objects, tests, or generated outputs are materialized.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Build-rule drift can disable coverage or emit the wrong artifact without any runtime code path making the problem obvious.

## Test/Build Signals
Build-facing lines include `vdso-syms += vgettimeofday`; `vdso-syms += getcpu`; `vdso-syms += flush_icache`; `vdso-syms += hwprobe`; `vdso-syms += sys_hwprobe`. vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.
