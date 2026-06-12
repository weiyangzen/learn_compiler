# Research: sources/linux/arch/riscv/include/asm/errata_list.h

## Purpose
This header provides errata and alternative patching for the RISC-V Linux port, with its visible interface centered on `ASM_ERRATA_LIST_H`, `ALT_INSN_FAULT`, `ALT_PAGE_FAULT`, `ALT_SFENCE_VMA_ASID`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `ASM_ERRATA_LIST_H`, `ALT_INSN_FAULT`, `ALT_PAGE_FAULT`, `ALT_SFENCE_VMA_ASID`, `ALT_SFENCE_VMA_ADDR`, `ALT_SFENCE_VMA_ADDR_ASID`, `ALT_RISCV_PAUSE`, `ALT_SVPBMT_SHIFT`, `ALT_THEAD_MAE_SHIFT`, `ALT_SVPBMT`, `ALT_THEAD_PMA`, `ALT_CMO_OP`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  ASM_ERRATA_LIST_H, ifdef  __ASSEMBLER__, ifdef  CONFIG_ERRATA_THEAD_MAE.

## Dependencies
- Direct includes: `asm/csr.h`, `asm/insn-def.h`, `asm/hwcap.h`, `asm/vendorid_list.h`, `asm/errata_list_vendors.h`, `asm/vendor_extensions/mips.h`.
- Important build-time gates: `CONFIG_ERRATA_THEAD_MAE`.

## Integration Points
Integration happens through neighbor headers such as `asm/csr.h`, `asm/insn-def.h`, `asm/hwcap.h`, `asm/vendorid_list.h`, `asm/errata_list_vendors.h`; macro-based inclusion sites using `ASM_ERRATA_LIST_H`, `ALT_INSN_FAULT`, `ALT_PAGE_FAULT`, `ALT_SFENCE_VMA_ASID`, `ALT_SFENCE_VMA_ADDR`. In practice this places the file inside the RISC-V errata and alternative patching layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_ERRATA_THEAD_MAE`, so cross-config architecture builds matter here.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
