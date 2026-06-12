# Research: sources/linux/drivers/tty/serial/atmel_serial.h

## Purpose

`atmel_serial.h` defines the Atmel USART/UART register map and bitfield constants used by `atmel_serial.c`. It is the low-level hardware contract for control, mode, interrupt, baud, timeout, FIFO, and version registers.

## Important APIs/data structures

- Register offsets include `ATMEL_US_CR`, `ATMEL_US_MR`, `ATMEL_US_IER/IDR/IMR/CSR`, `ATMEL_US_RHR/THR`, `ATMEL_US_BRGR`, timeout/timeguard registers, ISO7816 `ATMEL_US_FIDI`, FIFO registers, IP name, and version.
- Control bits cover RX/TX reset/enable/disable, status reset, break, timeout, DTR/RTS control, FIFO clear/enable/disable, and FIFO lock clear.
- Mode-register fields use `GENMASK()` and `FIELD_PREP()` for USART mode, clock source, character length, parity, stop bits, channel mode, oversampling, ISO7816 controls, and filters.
- Interrupt/status bits cover RX/TX readiness, break, DMA/PDC end conditions, overrun/framing/parity errors, timeout, TX empty, modem-input changes, and modem line states.
- FIFO helpers define threshold programming and `FIELD_GET()` accessors for TX/RX FIFO levels.

## Control flow

The header has no independent runtime control flow. Its constants drive every register-programming branch in `atmel_serial.c`: startup/shutdown control writes, interrupt enable/disable masks, RX/TX status checks, termios mode synthesis, baud divisor programming, RS485 and ISO7816 mode selection, FIFO threshold setup, and suspend/resume register caching.

## Dependencies

It depends on `linux/bitfield.h` for `GENMASK()`, `FIELD_PREP()`, and `FIELD_GET()`, and on common `BIT()` definitions available through kernel headers. It assumes Atmel USART/UART hardware register semantics.

## Integration points

The header is included directly by `atmel_serial.c`. It also mirrors concepts from hardware documentation that are surfaced to serial core through termios, RS485, ISO7816, FIFO, modem control, and interrupt handling. The `ATMEL_US_NAME` and `ATMEL_US_VERSION` definitions support runtime IP feature detection in the driver.

## Risks

- Bitfield definitions are reused across USART and UART IP variants; some bits have variant-specific meanings, so callers must gate them correctly.
- Incorrect masks for mode, parity, FIFO levels, or baud fields would silently program invalid serial formats.
- Timeout register offsets differ between USART and UART (`ATMEL_US_RTOR` and `ATMEL_UA_RTOR`); using the wrong one breaks receive timeout handling.
- FIFO threshold macros assume valid threshold ranges supplied by the driver.

## Test/build signals

Build coverage comes through `atmel_serial.c` and requires bitfield helper availability. Runtime validation is indirect: correct termios programming, interrupt status decoding, FIFO threshold behavior, RS485/ISO7816 mode changes, IP name/version detection, and suspend/resume cache restore all indicate that the register constants match the target hardware.
