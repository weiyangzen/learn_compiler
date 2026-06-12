# Research: sources/linux/include/crypto/internal/simd.h

## Purpose
This header provides SIMD-aware crypto registration helpers and the `crypto_simd_usable()` abstraction for code that conditionally uses vector instructions.

## Important APIs and Data Structures
It forward declares AEAD SIMD wrapper types and declares `simd_register_aeads_compat()` plus `simd_unregister_aeads()`. `crypto_simd_usable()` maps to architecture SIMD availability, with a softirq-aware per-CPU check when needed and `may_use_simd()` otherwise.

## Control Flow
Accelerated algorithms register compatible SIMD AEAD variants and check `crypto_simd_usable()` before entering vector code. If SIMD is unavailable in the current context, callers fall back to scalar or non-SIMD paths.

## Dependencies
The header depends on `asm/simd.h`, per-CPU support, and Linux type definitions.

## Integration Points
Architecture-optimized crypto algorithms use this header to safely expose SIMD implementations through the crypto API without violating kernel FPU/SIMD context rules.

## Risks
Using SIMD in an unsafe context can corrupt task or interrupt state. Registration must keep wrapper and base algorithms paired during unregister. Fallback paths must be functionally equivalent.

## Test and Build Signals
Signals include builds on architectures with and without SIMD helpers, crypto self-tests exercising accelerated and fallback paths, and runtime checks under softirq/preemption-sensitive contexts.
