# Research: sources/linux/arch/riscv/kernel/vdso_cfi/Makefile

## Purpose
This Kbuild fragment controls how `sources/linux/arch/riscv/kernel/vdso_cfi/Makefile` contributes objects, flags, and generated artifacts to the RISC-V kernel build.

## Important APIs/Data Structures
Important build declarations include `VDSO_CFI_BUILD := 1`; `src := $(srctree)/arch/riscv/kernel/vdso`; `vdso_c_sources := $(wildcard $(src)/*.c)`; `vdso_S_sources := $(wildcard $(src)/*.S)`; `vdso_c_objects := $(addprefix $(obj)/, $(notdir $(vdso_c_sources)))`; `vdso_S_objects := $(addprefix $(obj)/, $(notdir $(vdso_S_sources)))`; `clean-files += $(notdir $(vdso_c_sources)) $(notdir $(vdso_S_sources))`.

## Control Flow
The file is declarative: Kbuild evaluates symbol lists and per-object flags in order, then uses the generated target rules to produce the final arch objects.

## Dependencies
The file relies on assembler directives, shell context, or Kbuild/Kconfig state more than ordinary C include dependencies. The surrounding configuration directly decides whether these objects, tests, or generated outputs are materialized.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
Build-rule drift can disable coverage or emit the wrong artifact without any runtime code path making the problem obvious.

## Test/Build Signals
Build-facing lines include `VDSO_CFI_BUILD := 1`; `src := $(srctree)/arch/riscv/kernel/vdso`; `vdso_c_sources := $(wildcard $(src)/*.c)`; `vdso_S_sources := $(wildcard $(src)/*.S)`; `vdso_c_objects := $(addprefix $(obj)/, $(notdir $(vdso_c_sources)))`.
