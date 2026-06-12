# Research: sources/linux/arch/riscv/include/asm/asm-extable.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `__ASM_ASM_EXTABLE_H`, `EX_TYPE_NONE`, `EX_TYPE_FIXUP`, `EX_TYPE_BPF`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `__ASM_ASM_EXTABLE_H`, `EX_TYPE_NONE`, `EX_TYPE_FIXUP`, `EX_TYPE_BPF`, `EX_TYPE_UACCESS_ERR_ZERO`, `EX_TYPE_LOAD_UNALIGNED_ZEROPAD`, `__ASM_EXTABLE_RAW`, `_ASM_EXTABLE`, `EX_DATA_REG_ERR_SHIFT`, `EX_DATA_REG_ERR`, `EX_DATA_REG_ZERO_SHIFT`, `EX_DATA_REG_ZERO`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  __ASM_ASM_EXTABLE_H, ifdef  CONFIG_MMU, ifdef  __ASSEMBLER__.

## Dependencies
- Direct includes: `linux/bits.h`, `linux/stringify.h`, `asm/gpr-num.h`.
- Important build-time gates: `CONFIG_MMU`.

## Integration Points
Integration happens through neighbor headers such as `linux/bits.h`, `linux/stringify.h`, `asm/gpr-num.h`; macro-based inclusion sites using `__ASM_ASM_EXTABLE_H`, `EX_TYPE_NONE`, `EX_TYPE_FIXUP`, `EX_TYPE_BPF`, `EX_TYPE_UACCESS_ERR_ZERO`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_MMU`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
