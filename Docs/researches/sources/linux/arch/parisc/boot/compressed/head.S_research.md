# Research: sources/linux/arch/parisc/boot/compressed/head.S

## Purpose
Boot entry assembly for the compressed PARISC kernel. It establishes the early execution environment, clears BSS, sets up firmware-visible state, and transfers control into the decompressor logic.

## Important APIs/Data Structures
Important macros/constants: `BOOTADDR`, `PSW_W_SM`, `PSW_W_BIT`. Assembly labels/symbols: `$bss_loop`, `startup_continue`.

## Control Flow
Execution begins at `startup`, computes relocation and stack context, zeros `.bss` through the local loop, optionally handles 64-bit differences, and falls through to `startup_continue` before entering the C-side decompressor path.

## Dependencies
Direct include dependencies: `linux/init.h`, `linux/linkage.h`, `asm/asm-offsets.h`, `asm/page.h`, `asm/psw.h`, `asm/pdc.h`, `asm/assembly.h`, `sizes.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`.

## Integration Points
Depends on symbol sizes from `sizes.h`, ABI/layout constants from `asm-offsets.h`, page and PSW definitions, and PDC/assembly helper macros.

## Risks
Any mismatch between the linker script, generated size macros, and hard-coded startup assumptions breaks boot long before diagnostics are available. The 32-bit and 64-bit split is especially sensitive.

## Test/Build Signals
Primary signals are successful assembly, link placement at the configured entry point, and real boot/emulation tests that reach the decompressor banner instead of faulting in startup.
