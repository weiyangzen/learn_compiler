# Research: sources/linux/arch/arm/boot/compressed/debug.S

## Purpose
This file implements the decompressor's single-character output routine `putc`, either through a selected low-level UART macro set or through semihosting, so early decompression code can emit diagnostics before the full kernel console exists.

## Important APIs/data structures
- `ENTRY(putc)` is the exported API used by decompressor debug paths.
- In the normal path it includes `CONFIG_DEBUG_LL_INCLUDE`, then uses macros such as `addruart`, `waituarttxrdy`, `senduart`, and `busyuart`.
- In semihosting mode it uses a small `.bss` buffer `semi_writec_buf` and issues the appropriate SVC/BKPT call.

## Control flow
- Without semihosting, `putc` computes the UART base, optionally waits for CTS, waits for TX readiness, sends the byte, waits for completion, and returns.
- With semihosting, it writes the byte into a memory buffer and traps into the debugger/emulator via ARM or Thumb semihosting convention.

## Dependencies
- Depends directly on Kconfig.debug choices, especially `DEBUG_LL`, `DEBUG_SEMIHOSTING`, `DEBUG_UART_FLOW_CONTROL`, and `DEBUG_LL_INCLUDE`.
- Uses ARM assembler support macros from `<asm/assembler.h>`.

## Integration points
- This is the implementation behind decompressor debug output enabled by `DEBUG_UNCOMPRESS`.
- The specific UART semantics come from the include file chosen in `Kconfig.debug`.

## Risks
- Wrong low-level debug transport selection can hang the machine before the kernel starts.
- Semihosting is only safe when a cooperating debugger/emulator is trapping the calls; otherwise it crashes as the help text warns.

## Test/build signals
- Build signal is successful assembly against the selected debug include.
- Runtime signal is visible early boot output during decompression.
