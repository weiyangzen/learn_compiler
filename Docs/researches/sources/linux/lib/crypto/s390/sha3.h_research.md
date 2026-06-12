# Research: sources/linux/lib/crypto/s390/sha3.h

## Purpose
This header accelerates SHA-3 and SHAKE operations on s390 using CPACF KIMD/KLMD functions while preserving generic fallbacks.

## Important APIs/Data Structures
It defines `sha3_absorb_blocks()`, `sha3_keccakf()`, one-shot `sha3_224_arch()`, `sha3_256_arch()`, `sha3_384_arch()`, `sha3_512_arch()`, and `sha3_mod_init_arch()`. Important state is `struct sha3_state`, plus static keys `have_sha3` and `have_sha3_init_optim`.

## Control Flow
Block absorption dispatches by SHA-3 rate/block size to the matching CPACF KIMD function; SHAKE256 shares the SHA3-256 rate case. The Keccak permutation is synthesized by passing a zero block through SHA3-512 KIMD. One-shot helpers use KLMD and optionally set `CPACF_KLMD_NIP | CPACF_KLMD_DUFOP` when the init optimization facility exists. Initialization treats all SHA-3 KIMD and KLMD functions as an all-or-nothing facility set and warns on partial availability.

## Dependencies
It depends on CPACF, s390 facility tests, KMSAN unpoisoning, static branches, and the generic SHA-3 code for fallback and public API wrappers.

## Integration Points
`sha3.c` includes this file under `CONFIG_CRYPTO_LIB_SHA3_ARCH`. Generic update/final/SHAKE code calls these arch hooks transparently.

## Risks
SHA-3 state byte order is explicitly assumed to match CPACF little-endian state words. Partial hardware support is rejected because shared static-key dispatch cannot represent mixed availability. KMSAN handling matters when CPACF initializes state without normal C writes.

## Test/Build Signals
SHA-3 and SHAKE KUnit tests, FIPS SHA3-256 self-test, and runtime testing on machines with and without facility 86 validate this path.
