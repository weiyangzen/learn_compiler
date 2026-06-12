# Research: sources/linux/lib/crypto/simd.c

## Purpose
This file provides a tiny test-facing SIMD control variable for crypto library code.

## Important APIs/Data Structures
It defines and exports the per-CPU boolean `crypto_simd_disabled_for_test` with `DEFINE_PER_CPU()` and `EXPORT_PER_CPU_SYMBOL_GPL()`.

## Control Flow
There is no algorithmic control flow. The file only allocates per-CPU storage and exports it so tests or internal crypto code can force SIMD-disabled behavior in a controlled way.

## Dependencies
It includes `<crypto/internal/simd.h>`, which declares the symbol and related internal SIMD helpers.

## Integration Points
KUnit or internal crypto test paths can set the per-CPU flag to exercise scalar fallbacks even on SIMD-capable systems. Crypto implementations that consult internal SIMD policy use this variable indirectly.

## Risks
Because the variable is per-CPU, tests must manage CPU-local state carefully and restore it after use. Exporting it GPL-only limits consumers but still exposes a mutable testing knob to modules.

## Test/Build Signals
Build success validates the declaration/export pairing. Test suites that intentionally disable SIMD and still pass provide behavioral confidence.
