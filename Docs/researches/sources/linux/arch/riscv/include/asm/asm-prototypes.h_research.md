# Research: sources/linux/arch/riscv/include/asm/asm-prototypes.h

## Purpose
This header provides kernel entry and binary interface support for the RISC-V Linux port, with its visible interface centered on `xor_regs_2_`, `xor_regs_3_`, `xor_regs_4_`, `xor_regs_5_`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `xor_regs_2_`, `xor_regs_3_`, `xor_regs_4_`, `xor_regs_5_`.
- Important data shapes include structs `struct pt_regs`.
- Notable macros/constants: `_ASM_RISCV_PROTOTYPES_H`, `DECLARE_DO_ERROR_INFO`.

## Control Flow
This file exposes behavior through helpers such as `xor_regs_2_`, `xor_regs_3_`, `xor_regs_4_`, `xor_regs_5_`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_PROTOTYPES_H, ifdef  CONFIG_RISCV_ISA_V, ifdef  CONFIG_MMU, ifdef  CONFIG_RISCV_ISA_V_PREEMPTIVE.

## Dependencies
- Direct includes: `linux/ftrace.h`, `asm-generic/asm-prototypes.h`.
- Important build-time gates: `CONFIG_RISCV_ISA_V`, `CONFIG_MMU`, `CONFIG_RISCV_ISA_V_PREEMPTIVE`.

## Integration Points
Integration happens through callers of `xor_regs_2_`, `xor_regs_3_`, `xor_regs_4_`, `xor_regs_5_`; neighbor headers such as `linux/ftrace.h`, `asm-generic/asm-prototypes.h`; type contracts like `struct pt_regs`. In practice this places the file inside the RISC-V kernel entry and binary interface support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_ISA_V`, `CONFIG_MMU`, `CONFIG_RISCV_ISA_V_PREEMPTIVE`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `xor_regs_2_`, `xor_regs_3_`, `xor_regs_4_`, `xor_regs_5_`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
