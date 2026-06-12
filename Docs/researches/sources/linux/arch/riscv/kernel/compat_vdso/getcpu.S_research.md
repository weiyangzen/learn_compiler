# Research: sources/linux/arch/riscv/kernel/compat_vdso/getcpu.S

## Purpose
Provides the compat VDSO `getcpu` entry by including the shared RISC-V VDSO implementation.

## Important APIs/Data Structures
- Thin wrapper around `../vdso/getcpu.S`.

## Control Flow
No standalone control flow exists here; runtime behavior is inherited from the generic VDSO implementation.

## Dependencies
Depends on the generic getcpu VDSO assembly and compat build rules.

## Integration Points
Exports one of the compat VDSO symbols named in the local Makefile.

## Risks
- ABI compatibility depends on the included generic implementation remaining valid for RV32 compat mode.

## Test/Build Signals
- Included in `obj-compat_vdso` and therefore part of the generated compat VDSO symbol-offset pipeline.
