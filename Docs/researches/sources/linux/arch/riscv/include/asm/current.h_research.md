# Research: sources/linux/arch/riscv/include/asm/current.h

## Purpose
This header provides CPU control and execution context for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_CURRENT_H`, `current`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Important data shapes include structs `struct task_struct`.
- Notable macros/constants: `_ASM_RISCV_CURRENT_H`, `current`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_CURRENT_H, ifndef  __ASSEMBLER__.

## Dependencies
- Direct includes: `linux/bug.h`, `linux/compiler.h`.

## Integration Points
Integration happens through neighbor headers such as `linux/bug.h`, `linux/compiler.h`; type contracts like `struct task_struct`; macro-based inclusion sites using `_ASM_RISCV_CURRENT_H`, `current`. In practice this places the file inside the RISC-V CPU control and execution context layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.

## Test and Build Signals
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
