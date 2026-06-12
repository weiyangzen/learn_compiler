# Research: sources/linux/arch/nios2/boot/compressed/vmlinux.lds.S

## Purpose
Defines the linker-time memory layout, entry point, and section placement rules for `sources/linux/arch/nios2/boot/compressed/vmlinux.lds.S`.

## Important APIs/Data Structures
- linker symbol `_text`
- linker symbol `_etext`
- linker symbol `_got`
- linker symbol `_egot`
- linker symbol `_edata`
- linker symbol `__bss_start`
- linker symbol `_ebss`
- linker symbol `end`
- section `.text`
- section `.rodata`

## Control Flow
- Section placement proceeds in explicit order: `.text` -> `.rodata` -> `.data` -> `.got` -> `.bss`.
- The image entry point is fixed to `_start`.

## Dependencies
- Included headers: `asm-generic/vmlinux.lds.h`.
- Layout depends on linker-script includes: `asm-generic/vmlinux.lds.h`.

## Integration Points
- Integration happens at link time when the linker consumes this script.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Linker scripts encode layout contracts directly; a misplaced section, symbol, or PHDR can create failures that only appear at boot or userspace load time.
- Early boot code runs before normal debugging and memory services exist, so stack, relocation, and decompression mistakes are hard to observe and recover from.

## Test/Build Signals
- The primary signal is whether the link succeeds and the resulting image passes the consumer checks imposed later in the boot or vDSO pipeline.
