# Research: sources/linux/arch/arm/mach-sa1100/include/mach/uncompress.h

## Purpose
This header implements very early serial output for the SA1100 decompressor stage. It assumes the bootloader has already configured one of the SA1100 UARTs and then emits characters before the full kernel driver stack exists.

## Important APIs/Data Structures
The file defines `UART(x)` for register-relative access, `putc(int c)`, `flush()`, and `arch_decomp_setup()`. `putc()` probes UART3, then UART1, then UART2 by checking whether `UTCR3_TXE` is enabled and sends bytes through the first active port.

## Control Flow
`putc()` performs a small runtime search for an enabled UART, waits for transmitter room using `UTSR1_TNF`, and writes the byte to `UTDR`. `flush()` and `arch_decomp_setup()` are intentionally empty because the platform relies on bootloader initialization rather than local setup.

## Dependencies
It depends on `hardware.h` and the register-offset macros from `SA-1100.h`. The logic also depends on the bootloader leaving UART state intact and on decompressor code using this header's naming convention.

## Integration Points
This file integrates with the ARM decompressor path, not the normal kernel console path. It is the only output mechanism available before full MMU, driver, and console initialization on SA1100 systems.

## Risks
If the bootloader does not initialize a UART, decompression output silently disappears. The probing order is heuristic, so a system with multiple enabled UARTs may log on a different port than expected.

## Test/Build Signals
The strongest runtime signal is visible decompressor text on serial during early boot. Build success mainly means the decompressor can include the header and link without needing additional setup hooks.
