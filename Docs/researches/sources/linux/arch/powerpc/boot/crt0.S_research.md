# Research: sources/linux/arch/powerpc/boot/crt0.S

## Purpose
This is the standalone boot-wrapper entry code. It performs self-relocation, cache synchronization, BSS clearing, optional custom stack setup, firmware transition support, and the final jump into `platform_init` and then `start`.

## Important APIs / Data Structures
Important symbols include `_zimage_start`, `_zimage_start_lib`, `prom`, and the position-relative anchor `p_base`. The file encodes relocation tag constants for dynamic RELA processing and stores link-time addresses for `_start`, `_etext`, `__bss_start`, `_end`, optional platform stack, and on PPC64 the TOC and firmware entry pointer.

## Control Flow
Execution begins at `_zimage_start`, computes runtime-versus-link offset, applies `R_PPC_RELATIVE` or `R_PPC64_RELATIVE` relocations when needed, flushes caches over the text range, clears BSS, optionally installs a custom stack, calls `platform_init`, and then branches to `start`. On PPC64, `prom` saves registers, switches endianness/firmware context as needed, executes `rfid` into firmware, and restores processor state on return.

## Dependencies
It depends on `ppc_asm.h`, linker-provided symbols, the boot-wrapper runtime entry `start`, and a `platform_init` implementation supplied by the selected board wrapper.

## Integration Points
Every boot-wrapper image relies on this file. It bridges the raw firmware handoff and the C runtime used by the rest of `arch/powerpc/boot`, and it is paired with `crtsavres.S` or linker-provided save/restore helpers depending on ABI.

## Risks
This code is highly ABI- and firmware-sensitive. Errors in relocation handling, cache invalidation, stack setup, or firmware return sequencing can prevent boot long before higher-level diagnostics are available.

## Test / Build Signals
Build signals include successful assembly for both PPC32 and PPC64 wrapper modes. Runtime signals are boot images that can relocate, zero BSS, initialize C code correctly, and transition into and back from firmware on PPC64 platforms.
