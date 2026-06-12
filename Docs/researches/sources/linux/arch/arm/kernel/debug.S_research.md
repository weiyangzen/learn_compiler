# Research: sources/linux/arch/arm/kernel/debug.S

## Purpose
Provides minimal low-level debug output routines that work before normal consoles or MMU state are fully available.

## Important APIs/Data Structures
Exports `printhex8`, `printhex4`, `printhex2`, `printascii`, `printch`, and `debug_ll_addr`. Uses UART macros from `CONFIG_DEBUG_LL_INCLUDE`, temporary `hexbuf`, and semihosting traps when `CONFIG_DEBUG_SEMIHOSTING` is enabled.

## Control Flow
Hex helpers format nibbles into `hexbuf` and tail-call `printascii`. `printascii` loops over a NUL-terminated string and emits characters, translating `\n` to `\r\n` for UART mode. `printch` is a single-character wrapper. `debug_ll_addr` reports UART mapping addresses when MMU debug transport needs them. The semihosting variant replaces direct UART polling with SVC/BKPT monitor calls.

## Dependencies
Depends on ARM assembler helper macros, optional MMU state, and the selected debug transport include file.

## Integration Points
Used by very early boot, exception, and debug paths such as `early_printk.c` and startup error handlers where `printk()` is unavailable.

## Risks
This code runs in fragile states with polling I/O and no locking. Wrong UART macros or stale address assumptions can make early diagnostics disappear or fault.

## Test/Build Signals
Presence is Kconfig-driven. The strongest runtime signal is visible output during early boot failures or explicit `earlyprintk` use.
