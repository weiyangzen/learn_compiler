# Research: sources/linux/lib/crc/crc8.c

## Purpose
Provides generic CRC8 table generation and table-driven update helpers for arbitrary 8-bit polynomials.

## Important APIs/Data Structures
Exports `crc8_populate_msb()`, `crc8_populate_lsb()`, and `crc8()`. The table size is `CRC8_TABLE_SIZE`, supplied by `<linux/crc8.h>`.

## Control Flow
The populate helpers build a 256-entry table for MSB-first or LSB-first bit ordering by iteratively deriving powers of the polynomial. `crc8()` walks an input byte buffer and updates the caller-provided CRC using the supplied table.

## Dependencies
Depends on `linux/crc8.h`, printk/module/export infrastructure, and caller-owned table storage.

## Integration Points
Selected by `CONFIG_CRC8`; users can create protocol-specific CRC8 tables at init and reuse `crc8()` for fast runtime updates.

## Risks
The polynomial bit order must match the populate helper used. The table is caller-provided, so uninitialized or shared mutable tables can corrupt results. No hidden seed/final-XOR convention is enforced.

## Test/Build Signals
Signals include exported helper resolution and protocol known-vector tests for both MSB-first and LSB-first table generation.
