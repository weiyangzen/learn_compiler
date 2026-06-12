# Research: sources/linux/include/linux/serial.h

## Purpose
This header provides common serial-port constants and counters shared by low-level UART drivers and serial core users.

## Important APIs/Data Structures
It includes `uapi/linux/serial.h` and `uapi/linux/serial_reg.h`. Macros include `UART_IER_ALL_INTR`, `UART_LCR_WLEN(x)`, `UART_LSR_BOTH_EMPTY`, and `UART_MSR_STATUS_BITS`. `uart_lsr_tx_empty()` tests whether both transmit FIFO and shift register are empty. `struct async_icount` tracks modem status interrupts and TX/RX/error counters.

## Control Flow
UART drivers use the macros to program interrupt enables, line-control word length, line-status checks, and modem-status masks. `uart_lsr_tx_empty()` branches on a line status register snapshot. Drivers update `async_icount` as interrupts and errors occur.

## Dependencies
The file depends on the serial uapi headers and `linux/compiler.h`. Register bit definitions come from `uapi/linux/serial_reg.h`.

## Integration Points
It integrates low-level UART hardware drivers with common serial ABI definitions, ioctl-visible serial settings, and serial core accounting.

## Risks
Register macros assume standard UART bit definitions; nonstandard hardware must adapt carefully. `UART_LCR_WLEN(x)` expects character sizes in the usual 5-8 range. Counter updates must be synchronized by the driver.

## Test/Build Signals
Build signals include UART driver compilation against shared register definitions. Runtime signals include correct interrupt enablement, transmit-empty detection, modem status reporting, and serial statistics updates.
