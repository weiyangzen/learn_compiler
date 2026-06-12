# Research: sources/linux/drivers/spi/spi-bitbang-txrx.h

## Purpose
This header provides inline bit-level SPI transmit/receive loops for simple software or shift-register SPI controllers. It is meant to be included after the embedding driver defines `setsck`, `setmosi`, `getmiso`, and `spidelay`.

## Important APIs/Data Structures
The important APIs are four inline functions: `bitbang_txrx_be_cpha0`, `bitbang_txrx_be_cpha1`, `bitbang_txrx_le_cpha0`, and `bitbang_txrx_le_cpha1`. They implement big-endian/MSB-first and little-endian/LSB-first word transfers for CPHA 0 and CPHA 1. They operate on `struct spi_device`, delay nanoseconds, CPOL value, SPI controller no-TX/no-RX flags, a word value, and bit count.

## Control Flow
Each function loops over the requested bit count, conditionally drives MOSI unless `SPI_CONTROLLER_NO_TX` is set, delays for setup/hold timing, toggles SCK between inactive and active polarity, samples MISO unless `SPI_CONTROLLER_NO_RX` is set, and shifts the received bit into the returned word. CPHA 0 variants set MOSI before the leading clock edge and sample on that edge; CPHA 1 variants toggle to the leading edge first and sample on the trailing edge.

## Dependencies
The header depends on an including C file that already has SPI types, `likely`, and the four low-level GPIO/register functions or macros in scope. It also depends on SPI core flag definitions for `SPI_CONTROLLER_NO_TX` and `SPI_CONTROLLER_NO_RX`.

## Integration Points
Bitbang host drivers include this header to implement their `txrx_word[]` callbacks for `spi-bitbang.c`. For example, a driver can implement only mode 0 by wrapping `bitbang_txrx_be_cpha0` with its hardware-specific pin functions.

## Risks
Because the low-level functions are supplied by the includer, wrong polarity, inverted MISO, or a `getmiso` return value other than 0/1 will corrupt all transfers. The loops assume synchronous, blocking timing and do not protect against preemption jitter. The `oldbit` optimization avoids redundant MOSI writes, so `setmosi` implementations must not rely on being called every bit.

## Test/Build Signals
Build signals include successful inclusion after defining all required helpers and no duplicate symbol issues because functions are static inline. Runtime signals include correct mode 0-3 waveform timing, correct MSB/LSB bit ordering, working TX-only and RX-only flag behavior, and stable operation at the selected delay value.
