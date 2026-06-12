# Research: sources/linux/include/linux/serial_s3c.h

## Purpose
`serial_s3c.h` provides register offsets, bit definitions, default register values, and platform configuration data for Samsung S3C/S5P/Apple S5L style UART hardware. It is used by machine/platform setup and serial drivers to program UART line control, control, FIFO, status, interrupt, and baud-rate related registers.

## Important APIs/data structures
- Register offset macros include `S3C2410_ULCON`, `S3C2410_UCON`, `S3C2410_UFCON`, `S3C2410_UMCON`, status registers, RX/TX holding registers, and later S3C64XX interrupt registers.
- Line-control macros describe character size, parity, stop bits, and infrared mode.
- Control macros describe clock selection, TX/RX interrupt modes, FIFO timeout, loopback, DMA/CPU modes, timeout enable, and error interrupt enable.
- FIFO and status macros define trigger levels, reset bits, FIFO fullness/count masks, transmitter empty flags, receive-ready bits, and error bits.
- `struct s3c2410_uartcfg` stores per-machine port configuration: hardware port number, default `upf_t` flags, clock selection, fractional divisor support, and initial `ucon`, `ulcon`, and `ufcon` values.

## Control flow
The header does not implement runtime logic. The implied flow is that board or SoC setup code fills `s3c2410_uartcfg`; the UART driver reads this data and writes the defined register offsets with the selected bit masks. During operation the driver interprets status bits such as RX-ready, TX-empty, FIFO counts, CTS changes, and error states to service interrupts and configure termios.

## Dependencies
The non-assembly section includes `linux/serial_core.h` for `upf_t`. The macros rely on generic bit macros in included contexts for Apple S5L definitions using `BIT()` and `GENMASK()`.

## Integration points
This file integrates Samsung-family UART platform data with the generic serial core via `uart_flags` and register programming. SoC-specific drivers use the constants to select clock sources, FIFO trigger levels, DMA modes, and interrupt masks for S3C2410, S3C2440, S3C64XX, S5PV210, and Apple S5L variants.

## Risks
The header encodes many SoC-specific bit positions that are similar but not identical. Mixing S3C2410, S3C2440, S3C64XX, S5PV210, and Apple S5L masks can program the wrong field. FIFO count masks and shifts vary by hardware generation. Default register values enable interrupt modes and FIFO behavior, so using an unsuitable default can alter interrupt delivery or receive timeout handling.

## Test/build signals
Build coverage requires compiling drivers and platform code that include this header, especially with `__ASSEMBLY__` unset for `struct s3c2410_uartcfg`. Runtime signals include successful UART console bring-up, correct baud and clock source selection, FIFO trigger behavior, interrupt delivery, CTS/modem status handling, and error reporting on supported Samsung-family systems.
