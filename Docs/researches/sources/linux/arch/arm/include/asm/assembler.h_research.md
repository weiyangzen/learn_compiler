# Research: sources/linux/arch/arm/include/asm/assembler.h

## Purpose
Collects the core ARM assembly macros used throughout the architecture for mode switching, endian handling, alternative patching, per-CPU access, user access fixups, and various low-level helper sequences.

## Important APIs/data structures
- Includes low-level ABI headers such as `ptrace.h`, `opcodes-virt.h`, `asm-offsets.h`, `page.h`, `pgtable.h`, `thread_info.h`, `uaccess-asm.h`.
- Macro families like `ARM_BE8`, `THUMB`, `ALT_SMP`, `ALT_UP`, `USER/USERL`, and `_ASM_NOKPROBE`.
- Many helper macros for per-CPU data access, domain/TTB manipulation, return-mode handling, and exception-safe loads/stores.

## Control flow
This header is purely macro-based, but its macros encode significant control-flow templates: alternative-instruction patch points for SMP vs UP, user-access sequences that branch to fixup labels, and mode-specific instruction emission for ARM vs Thumb and BE8 vs LE builds.

## Dependencies
Depends on many architecture-private headers and on generated offsets. It is the shared foundation for assembly sources like `mcpm_head.S`, `secure_cntvoff.S`, and the crypto backends.

## Integration points
Widely included by ARM assembly files across the architecture. It is effectively part of the assembly ABI for low-level startup, traps, cache/TLB code, and fast-path helpers.

## Risks
Changes here have architecture-wide blast radius because the macros are reused everywhere. Alternative-patching and user-fixup macros are especially sensitive: a small textual change can alter runtime patchability or exception semantics.

## Test/build signals
The main signal is successful assembly of many dependent ARM `.S` files. Runtime validation is distributed across all low-level ARM paths that rely on these macros.
