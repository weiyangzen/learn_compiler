# Research: sources/linux/arch/x86/include/asm/cmpxchg_64.h

## Purpose
Adds x86-64 specific 64-bit and 128-bit compare-exchange helpers layered on top of the generic `cmpxchg.h` macros.

## Important APIs/Data Structures
Important types or enums: `__u128_halves`. Notable macros/constants: `_ASM_X86_CMPXCHG_64_H`, `arch_cmpxchg64`, `arch_cmpxchg64_local`, `arch_try_cmpxchg64`, `arch_try_cmpxchg64_local`, `__arch_cmpxchg128`, `arch_cmpxchg128`, `arch_cmpxchg128_local`, `__arch_try_cmpxchg128`, `arch_try_cmpxchg128`, `arch_try_cmpxchg128_local`, `system_has_cmpxchg128`.

## Control Flow
Compile-time macros expose `arch_cmpxchg64` and `arch_cmpxchg128` variants while relying on the generic assembly templates for instruction emission.

## Dependencies
The header has no direct `#include` dependencies, which usually means it expects surrounding include order to supply types or it only forwards declarations/macros.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to compare-exchange and exchange primitives.

## Risks
128-bit compare-exchange support is especially sensitive to register pairing, memory operand constraints, and feature expectations.

## Test/Build Signals
Relevant signals are 12 macro/constant definition(s), header size of about 96 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
