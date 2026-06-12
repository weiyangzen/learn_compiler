# Research: sources/linux/drivers/misc/eeprom/eeprom_93cx6.c

## Purpose
This file provides a bit-banged helper library for 93cx6 EEPROM chips, supporting 93c46/93c66-style reads, multi-reads, write-enable/disable, and word writes through callback-provided register access.

## Important APIs/data structures
Exported APIs are `eeprom_93cx6_read()`, `eeprom_93cx6_multiread()`, `eeprom_93cx6_readb()`, `eeprom_93cx6_multireadb()`, `eeprom_93cx6_wren()`, and `eeprom_93cx6_write()`. The central data structure is `struct eeprom_93cx6` from `linux/eeprom_93cx6.h`, which provides chip width, quirk flags, register bit fields, and `register_read`/`register_write` callbacks supplied by the embedding driver.

Local helpers pulse the clock, assert/deassert chip select, write command/data bits MSB-first, and read data bits from the chip.

## Control flow
Every operation starts with `eeprom_93cx6_startup()`, which reads the current register, clears data bits, asserts chip select, drives data, and clocks an initial pulse. Read operations send a READ opcode plus word or byte address, optionally add an extra read cycle for quirked devices, read 16 or 8 bits, then clean up. Multi-read helpers call the single-read functions repeatedly.

`eeprom_93cx6_wren()` sends EWEN or EWDS. `eeprom_93cx6_write()` sends WRITE opcode/address and 16 data bits, switches the line to input, waits for the busy signal to go high with sleeps and a timeout counter, then cleans up.

## Dependencies
The file depends on Linux bit macros, delays, module exports, and `linux/eeprom_93cx6.h` for opcodes, width constants, quirks, and the callback structure. It is not a bus driver by itself.

## Integration points
Other hardware drivers embed `struct eeprom_93cx6` and provide register read/write callbacks for their specific GPIO/MMIO/SPI-like control lines. This helper exports generic EEPROM transactions to those drivers.

## Risks
Correctness depends entirely on the embedding driver's callbacks and bit-field mapping. Timing uses nanosecond delays for bit clocks and millisecond sleeps for write completion; too-short hardware-specific timing would corrupt operations. Writes require explicit write enable, and timeout only logs an error rather than returning status because the API is void.

## Test/build signals
Build signals include module metadata and exported GPL symbols. Runtime validation requires a caller driver to successfully read known EEPROM words/bytes, handle the extra-read-cycle quirk when configured, enable/disable writes, and complete writes without timeout logs.
