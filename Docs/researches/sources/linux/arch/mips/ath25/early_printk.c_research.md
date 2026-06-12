# Research: sources/linux/arch/mips/ath25/early_printk.c

## Purpose
This file implements a minimal early console for ath25 by writing directly to the SoC UART before the full serial driver stack is available.

## Important APIs/Data Structures
- `prom_putchar()` is the exported early-output hook.
- `prom_uart_wr()` and `prom_uart_rr()` provide raw 32-bit register accesses.
- The file selects either `AR2315_UART0_BASE` or `AR5312_UART0_BASE` based on `is_ar2315()`.

## Control Flow
The first `prom_putchar()` call lazily resolves the UART base into uncached KSEG1 space. Each transmitted character waits for `UART_LSR_THRE`, writes the byte to `UART_TX`, and waits again for transmit holding register emptiness before returning.

## Dependencies
- Serial register definitions from `<linux/serial_reg.h>`.
- SoC family helpers from `devices.h`.
- Address constants from `ar2315_regs.h` and `ar5312_regs.h`.

## Integration Points
Used only when early printk support is enabled. It provides crucial visibility before the ath25 backend has finished normal serial setup.

## Risks
- The code assumes a 32-bit register stride and polls forever; if the wrong UART base is selected, boot can hang in debug output.
- There is no locking because it is intended for very early single-core boot use.

## Test/Build Signals
- Enabled by `CONFIG_EARLY_PRINTK`.
- Successful very-early boot messages are the runtime validation signal.
