# Research: sources/linux/arch/riscv/include/asm/linkage.h

## Purpose
This header centralizes simple assembler alignment directives used by low-level RISC-V code. Its purpose is small but broad: keep assembly call sites consistent about section alignment.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_LINKAGE_H`, `__ALIGN`, `__ALIGN_STR`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_LINKAGE_H.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through macro-based inclusion sites using `_ASM_RISCV_LINKAGE_H`, `__ALIGN`, `__ALIGN_STR`. In practice this places the file inside the RISC-V instruction encoding and assembler support layer.

## Risks
- The file is intentionally minimal, so the main risk is breaking compatibility expectations by removing or overcomplicating a shim header.

## Test and Build Signals
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
