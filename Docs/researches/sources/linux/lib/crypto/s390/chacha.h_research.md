# Research: sources/linux/lib/crypto/s390/chacha.h

## Purpose
This header provides the s390 architecture override for the generic ChaCha library, choosing the VX assembly implementation when the request is suitable.

## Important APIs/Data Structures
It defines `chacha_crypt_arch()` and maps `hchacha_block_arch` to `hchacha_block_generic` because HChaCha is not optimized here. It operates on `struct chacha_state`, uses `CHACHA_BLOCK_SIZE`, and passes `state->x[4]` and `state->x[12]` to the assembly routine as key and counter pointers.

## Control Flow
The function falls back to `chacha_crypt_generic()` when the input is at most one block, when the requested round count is not 20, or when `cpu_has_vx()` is false. Otherwise it saves VX state with `DECLARE_KERNEL_FPU_ONSTACK32`, enters a kernel FPU section, calls `chacha20_vx()`, exits the FPU section, and advances `state->x[12]` by the rounded-up block count.

## Dependencies
It depends on s390 FPU helpers, CPU feature detection, kernel rounding helpers, the generic ChaCha API, and the assembly declaration in `chacha-s390.h`.

## Integration Points
This file is included by the generic ChaCha library when `CONFIG_CRYPTO_LIB_CHACHA_ARCH` selects the s390 override. It bridges generic crypto callers to `chacha-s390.S`.

## Risks
The optimized path is hard-coded to 20 rounds and must not be used for reduced-round variants. Counter advancement rounds up partial final blocks, matching stream generation but requiring the assembly to consume equivalent blocks. FPU state handling is required for kernel safety.

## Test/Build Signals
Build signals include successful inclusion as `$(SRCARCH)/chacha.h`. Runtime coverage should compare generic and VX ChaCha outputs across one-block, multi-block, and tail lengths.
