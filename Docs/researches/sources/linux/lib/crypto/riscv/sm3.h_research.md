# Research: sources/linux/lib/crypto/riscv/sm3.h

## Purpose

`sm3.h` provides the RISC-V architecture hook for SM3 block compression. It uses the vector SM3 extension when available and falls back to generic SM3 otherwise.

## Important APIs and Data Structures

- Static key `have_extensions` gates accelerated SM3.
- Assembly API: `sm3_transform_zvksh_zvkb()`.
- Hook functions: `sm3_blocks()` and `sm3_mod_init_arch()`.
- Required runtime features are `ZVKSH`, `ZVKB`, and VLEN >= 128.

## Control Flow

`sm3_blocks()` checks the static key and `may_use_simd()`. The accelerated path enables kernel vector state, calls the assembly transform for the complete block count, and disables vector state. The fallback path calls `sm3_blocks_generic()`. Module initialization enables acceleration after ISA and vector-length checks.

## Dependencies

The header depends on RISC-V vector helpers, ISA extension detection, generic SM3 code, and `sm3-riscv64-zvksh-zvkb.S`.

## Integration Points

It is included by the common SM3 implementation for RISC-V builds. The public SM3 API remains generic; only the compression function is replaced.

## Risks

Acceleration must be disabled in contexts where vector state cannot be used. The static key must require both SM3 and bit-manipulation support because the assembly uses both. As with other block hooks, callers must provide complete blocks.

## Test and Build Signals

Build signals include successful RISC-V vector crypto compilation and symbol linkage. Runtime signals include SM3 known-answer tests, generic-vs-vector comparisons, fallback tests with SIMD unavailable, and feature-detection coverage.
