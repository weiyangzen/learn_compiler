# Research: sources/linux/lib/crypto/arm64/nh.h

## Purpose

This header provides the arm64 architecture hook for the NH hash, dispatching to NEON assembly for sufficiently large inputs.

## Important APIs/Data Structures

It defines the `have_neon` static key and declares `nh_neon(const u32 *key, const u8 *message, size_t message_len, __le64 hash[NH_NUM_PASSES])`. The hook functions are `nh_arch()` and `nh_mod_init_arch()`.

## Control Flow

`nh_arch()` checks that ASIMD is enabled, `message_len >= 64`, and SIMD may be used. If so, it enters `scoped_ksimd()`, calls `nh_neon()`, and returns `true` to indicate the architecture path handled the request. Otherwise it returns `false` for generic fallback. Initialization enables `have_neon` when `cpu_have_named_feature(ASIMD)` is true.

## Dependencies

It depends on `<asm/hwcap.h>`, `<asm/simd.h>`, `<linux/cpufeature.h>`, static keys, and the generic NH type definitions.

## Integration Points

The generic NH implementation uses `nh_arch()` as an optional acceleration hook. `nh-neon-core.S` supplies the declared assembly routine.

## Risks

The length threshold must match the assembly routine’s assumptions. Incorrectly returning `true` after a skipped call would leave hashes uninitialized. SIMD state ownership must be preserved.

## Test and Build Signals

Signals include builds on arm64 with ASIMD, NH vectors for short and long messages, explicit fallback tests for messages below 64 bytes, and static-key initialization coverage.
