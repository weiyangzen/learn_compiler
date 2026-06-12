# Research: sources/linux/arch/parisc/include/asm/text-patching.h

## Purpose
Declares the safe text patching interfaces used to modify kernel instructions at runtime on PA-RISC.

## Important APIs/Data Structures
Key callable interfaces are `patch_text`, `patch_text_multiple`, `__patch_text`, `__patch_text_multiple`. Important macros/constants include `_PARISC_KERNEL_PATCH_H`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Dependencies are mostly architectural convention and nearby PA-RISC source files rather than direct include relationships within this file.

## Integration Points
These declarations integrate with PA-RISC jump-label, alternative patching, kgdb, and any code that needs to rewrite executable text after boot while preserving instruction-cache correctness.

## Risks
This file sits close to architecture internals, so mismatches with the corresponding assembly, CPU conventions, or generic kernel expectations can cause low-level failures that are hard to diagnose.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
