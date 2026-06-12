# Research: sources/linux/arch/riscv/include/asm/fence.h

## Purpose
This header provides atomic operations and ordering primitives for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_FENCE_H`, `RISCV_FENCE_ASM`, `RISCV_FENCE`, `RISCV_ACQUIRE_BARRIER`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_FENCE_H`, `RISCV_FENCE_ASM`, `RISCV_FENCE`, `RISCV_ACQUIRE_BARRIER`, `RISCV_RELEASE_BARRIER`, `RISCV_FULL_BARRIER`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_FENCE_H, ifdef  CONFIG_SMP.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_SMP`.

## Integration Points
Integration happens through macro-based inclusion sites using `_ASM_RISCV_FENCE_H`, `RISCV_FENCE_ASM`, `RISCV_FENCE`, `RISCV_ACQUIRE_BARRIER`, `RISCV_RELEASE_BARRIER`. In practice this places the file inside the RISC-V atomic operations and ordering primitives layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_SMP`, so cross-config architecture builds matter here.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
