# Research: sources/linux/lib/crypto/riscv/gf128hash.h

## Purpose

`gf128hash.h` provides the RISC-V GHASH architecture hook using the vector GCM/GMAC extension `Zvkg`. It keeps generic fallback state while dispatching block hashing to vector crypto when possible.

## Important APIs and Data Structures

- Static key `have_zvkg` gates acceleration.
- Assembly API: `ghash_zvkg(u8 accumulator[16], const u8 key[16], const u8 *data, size_t nblocks)`.
- Hook functions: `ghash_preparekey_arch()`, `ghash_blocks_arch()`, and `gf128hash_mod_init_arch()`.
- `struct ghash_key` stores `h` in POLYVAL format for fallback and `h_raw` in GHASH format for `Zvkg`.

## Control Flow

Key preparation converts the raw GHASH key to POLYVAL for fallback and also stores the raw key. Block processing checks `have_zvkg` and `may_use_simd()`. The accelerated path converts the accumulator from POLYVAL to GHASH format, enables vector state, calls `ghash_zvkg()`, disables vector state, converts the accumulator back, and clears the temporary buffer. The fallback calls `ghash_blocks_generic()`.

## Dependencies

The header depends on RISC-V vector helpers, ISA extension detection, VLEN >= 128, generic GHASH/POLYVAL conversion helpers, and the assembly file `ghash-riscv64-zvkg.S`.

## Integration Points

It is included by the shared GF128/GHASH library to override block hashing on RISC-V. It preserves fallback key material so runtime SIMD unavailability does not require re-keying.

## Risks

Representation conversion is the main correctness risk: the vector instruction consumes GHASH format, while the library accumulator is POLYVAL-oriented. `nblocks` should represent complete 16-byte blocks; callers must avoid zero-block backend calls if the assembly assumes nonzero work.

## Test and Build Signals

Build signals include assembler support for `+zvkg` and successful linkage. Runtime signals include GHASH/GCM known-answer tests, fallback-vs-vector comparisons, zero/one/many-block coverage, and temporary-buffer clearing checks if memory sanitizers are enabled.
