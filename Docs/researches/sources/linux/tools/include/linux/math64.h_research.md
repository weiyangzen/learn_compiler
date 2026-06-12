# Research: sources/linux/tools/include/linux/math64.h

## Purpose
Provides 64-bit multiplication, division, and shift helpers for tools across compiler and architecture capabilities.

## Important APIs/data structures
`mul_u64_u64_div64`, `mul_u64_u32_shr`, optional `mul_u32_u32`, and `div_u64`.

## Control flow
On x86_64, `mul_u64_u64_div64` uses inline `mulq`/`divq`. When `__int128` exists, `mul_u64_u32_shr` uses wide multiplication; otherwise it splits the 64-bit input into high and low 32-bit halves. The generic divide helper decomposes quotient and remainder to reduce overflow risk.

## Dependencies
Includes `linux/types.h`; uses architecture inline assembly or compiler `unsigned __int128` when available.

## Integration points
Used by performance and time calculations needing kernel-style 64-bit arithmetic in userspace tools.

## Risks
Division by zero is unchecked. The x86_64 assembly path can fault on quotient overflow just like hardware division.

## Test/build signals
Numeric tests should compare helpers against `__int128` reference calculations across boundary values and shifts.
