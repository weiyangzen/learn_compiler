# Research: sources/linux/lib/crypto/powerpc/chacha.h

## Purpose

`chacha.h` provides the PowerPC architecture hook for ChaCha. It chooses between the generic ChaCha implementation and the POWER10 little-endian VSX implementation in `chacha-p10le-8x.S`.

## Important APIs and Data Structures

- `asmlinkage void chacha_p10le_8x(...)` is the assembly backend.
- `have_p10` is a static key enabled at module initialization when `CPU_FTR_ARCH_31` is present.
- `vsx_begin()` and `vsx_end()` bracket kernel VSX use with preemption disabled.
- `chacha_p10_do_8x()` runs aligned accelerated chunks, then delegates tails to `chacha_crypt_generic()`.
- `chacha_crypt_arch()` is the exported architecture override; `hchacha_block_arch` remains generic.

## Control Flow

`chacha_crypt_arch()` first checks the static key, minimum size, and `crypto_simd_usable()`. If acceleration is allowed, it processes the input in `SZ_4K` chunks, enabling VSX only around each chunk. Inside `chacha_p10_do_8x()`, bytes rounded down to a 256-byte boundary go to `chacha_p10le_8x()`, the state counter is advanced, and any remaining bytes use the generic ChaCha path.

## Dependencies

The header depends on crypto SIMD helpers, kernel static keys, PowerPC CPU feature detection, `enable_kernel_vsx()`, preemption control, and generic ChaCha definitions such as `struct chacha_state`, `CHACHA_BLOCK_SIZE`, and `chacha_crypt_generic()`.

## Integration Points

It is included by the shared ChaCha library implementation to override `chacha_crypt_arch()` on PowerPC. The assembly backend is isolated behind the static key and SIMD usability checks.

## Risks

State counter advancement must match accelerated bytes exactly before the generic tail runs. The wrapper assumes POWER10 little-endian assembly is only reachable on compatible CPUs. Missing `vsx_end()` on any path would leave vector state enabled with preemption disabled.

## Test and Build Signals

Build signals include successful compilation with the PowerPC crypto object that provides `chacha_p10le_8x`. Runtime signals include generic/accelerated output equivalence for small, exact-256-byte, multi-4K, and tail lengths, plus no warnings from SIMD-in-atomic or preemption instrumentation.
