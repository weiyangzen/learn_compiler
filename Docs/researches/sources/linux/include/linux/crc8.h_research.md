# Research: sources/linux/include/linux/crc8.h

## Purpose
This header declares CRC-8 table generation and calculation helpers for arbitrary CRC-8 polynomials.

## Important APIs/data structures
It defines `CRC8_INIT_VALUE`, `CRC8_GOOD_VALUE(table)`, `CRC8_TABLE_SIZE`, and `DECLARE_CRC8_TABLE()`. APIs include `crc8_populate_lsb()`, `crc8_populate_msb()`, and `crc8()`.

## Control flow
Users declare a 256-entry table, populate it for LSB-first or MSB-first polynomial handling, and pass the table plus data, length, and initial CRC into `crc8()`. `CRC8_GOOD_VALUE()` derives the residual value from the table.

## Dependencies
It depends on kernel integer types and `size_t`.

## Integration points
The header supports device drivers and protocols that need CRC-8 but vary by polynomial or bit ordering.

## Risks
The populated table must match the protocol's polynomial and bit direction. Reusing a table for a different variant silently yields wrong checksums. Table initialization lifetime must precede calls to `crc8()`.

## Test/build signals
Known vectors for both LSB and MSB table variants and residual checks using `CRC8_GOOD_VALUE()` are appropriate. Build coverage comes from drivers declaring CRC-8 tables.
