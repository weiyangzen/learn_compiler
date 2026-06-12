# Research: sources/linux/arch/riscv/include/asm/text-patching.h

## Purpose
Provides RISC-V architecture-specific definitions for `text-patching.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `patch_insn_write`, `patch_text_nosync`, `patch_text_set_nosync`, `patch_text`.
- Notable constants or macros include `_ASM_RISCV_PATCH_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `patch_insn_write`, `patch_text_nosync`, `patch_text_set_nosync`, `patch_text` to fold RISC-V policy directly into the call site.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `text-patching.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `text-patching.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.
