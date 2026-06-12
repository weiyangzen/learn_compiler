# Research: sources/linux/lib/crypto/arm/nh.h

## Purpose
This header provides ARM NEON dispatch for the NH hash function. It lets generic NH code opportunistically use the NEON implementation for sufficiently large messages.

## Important APIs/data structures
It declares `nh_neon(const u32 *key, const u8 *message, size_t message_len, __le64 hash[NH_NUM_PASSES])`. It defines a `have_neon` static key, `nh_arch()`, and `nh_mod_init_arch()`. Data structures include NH key arrays and `hash[NH_NUM_PASSES]`.

## Control flow
`nh_arch()` checks the NEON static key, requires `message_len >= 64`, and verifies `may_use_simd()`. On success, it enters `scoped_ksimd()`, calls `nh_neon()`, and returns `true` to signal that the arch path handled the work. Otherwise it returns `false`, allowing generic NH code to continue.

## Dependencies
The header depends on ARM NEON/SIMD headers, `elf_hwcap`, `HWCAP_NEON`, jump labels, and the generic NH caller contract.

## Integration points
The Makefile builds `arm/nh-neon-core.o` under `CONFIG_CRYPTO_LIB_NH_ARCH`. The generic NH implementation includes this header through the ARM include path and calls `nh_arch()`.

## Risks
The minimum-length gate avoids using NEON for short messages where overhead is likely not worthwhile; changing it can affect performance. The function only reports success/failure, so generic caller logic must correctly fall back when false.

## Test/build signals
Build with ARM `KERNEL_MODE_NEON` and `CRYPTO_LIB_NH_ARCH`. Tests should compare generic and NEON results for messages under 64 bytes, exactly 64 bytes, and larger multiples of 16.
