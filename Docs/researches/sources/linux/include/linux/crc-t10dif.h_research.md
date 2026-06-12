# Research: sources/linux/include/linux/crc-t10dif.h

## Purpose
This header declares the CRC-T10DIF checksum update helper used for data integrity fields in storage protocols.

## Important APIs/data structures
The public API is `crc_t10dif_update(u16 crc, const u8 *p, size_t len)`. Inline `crc_t10dif()` computes a checksum from seed zero over a buffer.

## Control flow
Callers either use the update function to continue an existing CRC or the inline convenience wrapper for one-shot calculation from zero.

## Dependencies
It depends on fixed-width kernel integer types and `size_t` in includers.

## Integration points
This file integrates block, SCSI, and storage integrity paths that require the T10-DIF CRC-16 polynomial.

## Risks
The seed-zero wrapper is not suitable for callers that need nonzero or continued CRC state. Mixing T10-DIF with other CRC-16 helpers will break media or protocol integrity checks.

## Test/build signals
Known T10-DIF vectors, split-buffer equivalence, and storage integrity tests provide runtime signals. Build coverage comes from block/SCSI configurations using DIF/DIX.
