# Research: sources/linux/include/linux/bch.h

## Purpose
This header defines the generic runtime-configurable binary BCH error-correction library interface used by storage and flash subsystems that need ECC generation and correction.

## Important APIs/Data Structures
The core type is `struct bch_control`, containing public BCH parameters `m`, `n`, `t`, `ecc_bits`, and `ecc_bytes`, plus private Galois-field lookup tables, remainder tables, syndrome buffers, error-locator polynomial state, and bit-swap configuration. Public functions are `bch_init()`, `bch_free()`, `bch_encode()`, and `bch_decode()`.

## Control Flow
Callers create a control object with field order, correction strength, primitive polynomial, and bit ordering. Encoding computes ECC bytes for data. Decoding compares received and calculated ECC or supplied syndromes, then returns error locations for correction by the caller.

## Dependencies
It depends on Linux integer types and an implementation that owns the private GF polynomial structures.

## Integration Points
NAND, MTD, embedded storage, and other ECC users integrate by creating a BCH context matching hardware layout and using encode/decode around page I/O.

## Risks
Risks include mismatched primitive polynomial or bit ordering, incorrect ECC buffer sizing, using one context concurrently without understanding implementation locking, and failing to apply returned error locations correctly.

## Test/Build Signals
Tests should inject known bit errors up to and above `t`, verify ECC size calculations, exercise swapped-bit mode, and ensure initialization failure paths free partial tables.
