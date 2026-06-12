# Research: sources/linux/arch/riscv/include/asm/alternative-macros.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `__ASM_ALTERNATIVE_MACROS_H`, `__ALTERNATIVE_CFG`, `__ALTERNATIVE_CFG_2`, `ALT_ENTRY`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `__ASM_ALTERNATIVE_MACROS_H`, `__ALTERNATIVE_CFG`, `__ALTERNATIVE_CFG_2`, `ALT_ENTRY`, `ALT_NEW_CONTENT`, `_ALTERNATIVE_CFG`, `_ALTERNATIVE_CFG_2`, `ALTERNATIVE`, `ALTERNATIVE_2`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  __ASM_ALTERNATIVE_MACROS_H, ifdef  CONFIG_RISCV_ALTERNATIVE, ifdef  __ASSEMBLER__, ifdef  __ASSEMBLER__.

## Dependencies
- Direct includes: `asm/asm.h`, `linux/stringify.h`.
- Important build-time gates: `CONFIG_RISCV_ALTERNATIVE`.

## Integration Points
Integration happens through neighbor headers such as `asm/asm.h`, `linux/stringify.h`; macro-based inclusion sites using `__ASM_ALTERNATIVE_MACROS_H`, `__ALTERNATIVE_CFG`, `__ALTERNATIVE_CFG_2`, `ALT_ENTRY`, `ALT_NEW_CONTENT`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- Alternative patching and text-rewrite paths are sensitive to instruction length, patch metadata, and boot stage ordering.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_ALTERNATIVE`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
