# Research: sources/linux/arch/mips/kernel/early_printk_8250.c

## Purpose
Provides an NS8250/16550-based `prom_putchar()` backend for MIPS early printk by polling a configured serial port MMIO region.

## Important APIs/Data Structures
Important APIs are `setup_8250_early_printk_port`, `prom_putchar`, and the internal `serial_in` / `serial_out` helpers.

## Control Flow
Platform code supplies the UART base, register shift, and timeout. `prom_putchar()` then polls the line-status register until both THRE and TEMT are set or the timeout expires, and finally writes the outgoing byte to the transmit register.

## Dependencies
Depends on MMIO access helpers, 8250 serial register definitions, and early boot code that calls `setup_8250_early_printk_port()` with valid hardware parameters.

## Integration Points
Integrated as the common UART backend used by `early_printk.c` on MIPS systems with NS16550-style early consoles.

## Risks
This code runs very early and polls synchronously. Wrong base/shift parameters or a stuck UART can suppress or delay all early boot diagnostics.

## Test/Build Signals
Build signal is inclusion under `CONFIG_EARLY_PRINTK_8250`. Runtime evidence is successful early serial output on the configured UART before the regular 8250 driver initializes.
