# Research: sources/linux/lib/crypto/s390/gf128hash.h

## Purpose
This header provides s390 CPACF acceleration hooks for GHASH within the generic GF(2^128) hash library.

## Important APIs/Data Structures
It defines `ghash_preparekey_arch()`, `ghash_blocks_arch()`, and `gf128hash_mod_init_arch()`. Important data structures are `struct ghash_key`, `struct polyval_elem`, the raw GHASH key buffer `h_raw`, and the static key `have_cpacf_ghash`.

## Control Flow
Key preparation stores both POLYVAL-format key material for generic fallback and raw GHASH key material for CPACF. Block processing checks `have_cpacf_ghash`; when enabled it converts the accumulator from POLYVAL to GHASH format, builds the CPACF context containing accumulator and key, invokes `cpacf_kimd(CPACF_KIMD_GHASH, ...)`, converts the accumulator back, and clears the temporary context. Otherwise it calls `ghash_blocks_generic()`.

## Dependencies
It depends on `asm/cpacf.h`, s390 CPU feature detection, static branches, and generic GHASH/POLYVAL conversion helpers supplied by the including GF128HASH implementation.

## Integration Points
The generic GF128HASH source includes `$(SRCARCH)/gf128hash.h` when architecture hooks are enabled. Module initialization calls `gf128hash_mod_init_arch()` to enable the static branch only when MSA and GHASH CPACF support are present.

## Risks
The accumulator and key format conversions are correctness-critical. Temporary CPACF context contains key material and must remain cleared. Partial feature availability must not enable the fast path.

## Test/Build Signals
KUnit GHASH/POLYVAL tests and crypto test vectors should pass on systems with and without CPACF GHASH. Build coverage requires s390 CPACF constants and generic conversion helpers to be visible.
