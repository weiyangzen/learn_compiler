# Research: sources/linux/arch/riscv/include/asm/csr.h

## Purpose
This header provides instruction encoding and assembler support for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_CSR_H`, `SR_SIE`, `SR_MIE`, `SR_SPIE`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_CSR_H`, `SR_SIE`, `SR_MIE`, `SR_SPIE`, `SR_MPIE`, `SR_SPP`, `SR_MPP`, `SR_SUM`, `SR_SPELP`, `SR_MPELP`, `SR_ELP`, `SR_FS`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_CSR_H, ifdef  CONFIG_RISCV_M_MODE, ifndef  CONFIG_64BIT, ifdef  CONFIG_64BIT, ifndef  CONFIG_64BIT, ifdef  CONFIG_64BIT.

## Dependencies
- Direct includes: `asm/asm.h`, `linux/bits.h`.
- Important build-time gates: `CONFIG_RISCV_M_MODE`, `CONFIG_64BIT`.

## Integration Points
Integration happens through neighbor headers such as `asm/asm.h`, `linux/bits.h`; macro-based inclusion sites using `_ASM_RISCV_CSR_H`, `SR_SIE`, `SR_MIE`, `SR_SPIE`, `SR_MPIE`. In practice this places the file inside the RISC-V instruction encoding and assembler support layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_M_MODE`, `CONFIG_64BIT`, so cross-config architecture builds matter here.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
