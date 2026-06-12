# Research: sources/linux/include/linux/crc64.h

## Purpose
This header declares 64-bit CRC helpers for big-endian CRC-64 and NVMe-specific CRC-64.

## Important APIs/data structures
The public APIs are `crc64_be(u64 crc, const void *p, size_t len)` and `crc64_nvme(u64 crc, const void *p, size_t len)`.

## Control flow
Callers pass an initial 64-bit CRC and a buffer to update. Different helpers represent different CRC-64 variants and must be selected by protocol.

## Dependencies
It depends on kernel 64-bit integer types and `size_t`.

## Integration points
This file integrates storage, filesystem, and protocol code needing CRC-64, especially NVMe protection or metadata paths.

## Risks
CRC-64 variants are not interchangeable. Seed, endian/reflection, and finalization expectations must be matched outside this header.

## Test/build signals
Known-answer vectors for both big-endian CRC-64 and NVMe CRC-64 are needed. Runtime storage integrity tests can catch protocol mismatches.
