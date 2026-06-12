# Research: sources/linux/arch/loongarch/kernel/efi-header.S

## Purpose
Emits the PE/COFF header fragments and image metadata needed when a LoongArch kernel is built as an EFI-loadable image.

## Important APIs/Data Structures
Assembly labels/macros: `__EFI_PE_HEADER`.

## Control Flow
Primary assembly entry labels are `__EFI_PE_HEADER`. This file is purely declarative assembly: it emits the PE/COFF structures and symbol references that the EFI stub and firmware loader expect, rather than executing runtime logic itself. Conditional assembly paths are gated by `CONFIG_32BIT`.

## Dependencies
Direct dependencies visible in this file include `linux/pe.h`, `linux/sizes.h`. Important configuration gates are `CONFIG_32BIT`. Assembly dependencies are particularly sensitive to matching offsets/macros from architecture headers such as register definitions, CSR bit encodings, and stack-frame layout macros.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
This code is tightly ABI-coupled: register-save order, offsets, and unwind metadata must stay synchronized with C-visible layouts and tooling expectations. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_32BIT`.

## Test/Build Signals
Build confidence comes from successful assembly plus boot/exception smoke tests, because many failures only surface when the CPU actually enters the corresponding vector or save/restore path.
