# Research: sources/linux/lib/crypto/gf128mul.c

## Purpose

`gf128mul.c` provides older GF(2^128) multiplication helpers, including byte-shift multiplication and a 64 KiB precomputed-table multiplier.

## Important APIs and Data Structures

- `be128` and `le128` are 128-bit field-element storage types defined by the public header.
- `gf128mul_x8_ble()` multiplies a little-endian element by `x^8` under the BLE convention.
- `gf128mul_lle()` multiplies in the LLE convention using a time-invariant stack table approach.
- `struct gf128mul_64k` stores 16 per-byte tables for fast BBE multiplication.
- `gf128mul_init_64k_bbe()`, `gf128mul_64k_bbe()`, and `gf128mul_free_64k()` manage and use the 64 KiB table.

## Control Flow

The file defines reduction tables/macros for multiplying by `x^8`, then exposes helpers that shift field elements and apply the polynomial reduction term. `gf128mul_lle()` builds aligned even/odd powers of the multiplicand on the stack and conditionally folds them using index selection designed to reduce timing leakage. The 64 KiB path allocates per-position tables, derives powers of the key, fills all byte combinations by XOR composition, then multiplies by XORing one table entry per input byte.

## Dependencies

The file depends on `<crypto/gf128mul.h>` for element types and inline helpers, kernel allocation APIs (`kzalloc_obj`, free path through the header/API), endian conversions, export/module infrastructure, and general kernel helpers.

## Integration Points

These helpers are used by crypto modes that need GF(2^128) multiplication and have not migrated to the newer `gf128hash.c` interface. The exported symbols provide both compact and table-precomputed options depending on performance and side-channel requirements.

## Risks

The 64 KiB table path has key-dependent memory accesses and significant allocation footprint, so it is inappropriate where constant-time behavior is required. Endianness convention names are easy to misuse. Table initialization has multiple allocation steps and must free partial allocations correctly on failure.

## Test and Build Signals

Build signals include exported GF128 multiplication symbols resolving. Runtime signals are known-answer GF multiplication tests across BBE/BLE/LLE conventions, allocation failure handling for `gf128mul_init_64k_bbe()`, and consistency between table and non-table multipliers.
