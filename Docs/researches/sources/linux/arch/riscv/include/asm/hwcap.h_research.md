# Research: sources/linux/arch/riscv/include/asm/hwcap.h

## Purpose
This header provides CPU feature discovery and capability plumbing for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_HWCAP_H`, `RISCV_ISA_EXT_a`, `RISCV_ISA_EXT_c`, `RISCV_ISA_EXT_d`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_HWCAP_H`, `RISCV_ISA_EXT_a`, `RISCV_ISA_EXT_c`, `RISCV_ISA_EXT_d`, `RISCV_ISA_EXT_f`, `RISCV_ISA_EXT_h`, `RISCV_ISA_EXT_i`, `RISCV_ISA_EXT_m`, `RISCV_ISA_EXT_q`, `RISCV_ISA_EXT_v`, `RISCV_ISA_EXT_BASE`, `RISCV_ISA_EXT_SSCOFPMF`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_HWCAP_H, ifdef  CONFIG_RISCV_M_MODE.

## Dependencies
- Direct includes: `uapi/asm/hwcap.h`.
- Important build-time gates: `CONFIG_RISCV_M_MODE`.

## Integration Points
Integration happens through neighbor headers such as `uapi/asm/hwcap.h`; macro-based inclusion sites using `_ASM_RISCV_HWCAP_H`, `RISCV_ISA_EXT_a`, `RISCV_ISA_EXT_c`, `RISCV_ISA_EXT_d`, `RISCV_ISA_EXT_f`. In practice this places the file inside the RISC-V CPU feature discovery and capability plumbing layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_M_MODE`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
