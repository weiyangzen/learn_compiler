# Research: sources/linux/arch/arm64/kernel/image-vars.h

## Purpose
Defines linker-script aliases and exported symbol names needed after section layout is finalized, especially for EFI stub code, PI startup code, and KVM nVHE symbol namespaces.

## Important APIs/Data Structures
Important macros are `PI_EXPORT_SYM()` and `__PI_EXPORT_SYM()`, plus a large set of `PROVIDE(...)` and `KVM_NVHE_ALIAS(...)` linker aliases. The file exports image layout symbols, feature-override symbols, PI memcpy/memset entry points, and many KVM/nVHE-visible section boundaries.

## Control Flow
There is no runtime control flow; the file is consumed by `vmlinux.lds.S`. Its logic is in linker assertions and alias generation, such as preventing PI exports of BSS symbols and working around older `ld.lld` behavior.

## Dependencies
Requires linker-script context (`LINKER_SCRIPT`) and depends on KVM, EFI, KASAN, and earlycon/sysfb build options to decide which aliases exist. It references numerous kernel and hypervisor section symbols declared elsewhere.

## Integration Points
This file is a glue layer between the final linked image and early/isolated consumers that cannot directly resolve ordinary kernel symbols, including the EFI stub, position-independent startup objects, and nVHE hyp code.

## Risks
Incorrect aliases break boot long before normal C diagnostics exist. Exporting a BSS symbol to PI code would be unsafe because startup code can run before relocations/clearing are complete. KVM aliases must also respect hyp mapping constraints.

## Test/Build Signals
Build signals are linker assertions, conditional alias blocks, and the computed `kimage_limit` workaround for old LLD convergence issues.
