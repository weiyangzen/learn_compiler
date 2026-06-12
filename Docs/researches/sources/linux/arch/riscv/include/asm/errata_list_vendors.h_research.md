# Research: sources/linux/arch/riscv/include/asm/errata_list_vendors.h

## Purpose
This header provides errata and alternative patching for the RISC-V Linux port, with its visible interface centered on `ASM_ERRATA_LIST_VENDORS_H`, `ERRATA_ANDES_NO_IOCP`, `ERRATA_ANDES_NUMBER`, `ERRATA_SIFIVE_CIP_453`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `ASM_ERRATA_LIST_VENDORS_H`, `ERRATA_ANDES_NO_IOCP`, `ERRATA_ANDES_NUMBER`, `ERRATA_SIFIVE_CIP_453`, `ERRATA_SIFIVE_CIP_1200`, `ERRATA_SIFIVE_NUMBER`, `ERRATA_THEAD_MAE`, `ERRATA_THEAD_PMU`, `ERRATA_THEAD_GHOSTWRITE`, `ERRATA_THEAD_NUMBER`, `ERRATA_MIPS_P8700_PAUSE_OPCODE`, `ERRATA_MIPS_NUMBER`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  ASM_ERRATA_LIST_VENDORS_H, ifdef  CONFIG_ERRATA_ANDES, ifdef  CONFIG_ERRATA_SIFIVE, ifdef  CONFIG_ERRATA_THEAD, ifdef  CONFIG_ERRATA_MIPS.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_ERRATA_ANDES`, `CONFIG_ERRATA_SIFIVE`, `CONFIG_ERRATA_THEAD`, `CONFIG_ERRATA_MIPS`.

## Integration Points
Integration happens through macro-based inclusion sites using `ASM_ERRATA_LIST_VENDORS_H`, `ERRATA_ANDES_NO_IOCP`, `ERRATA_ANDES_NUMBER`, `ERRATA_SIFIVE_CIP_453`, `ERRATA_SIFIVE_CIP_1200`. In practice this places the file inside the RISC-V errata and alternative patching layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_ERRATA_ANDES`, `CONFIG_ERRATA_SIFIVE`, `CONFIG_ERRATA_THEAD`, `CONFIG_ERRATA_MIPS`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
