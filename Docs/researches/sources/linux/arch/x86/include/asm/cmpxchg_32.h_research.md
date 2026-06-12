# Research: sources/linux/arch/x86/include/asm/cmpxchg_32.h

## Purpose
Adds 32-bit specific wide compare-exchange helpers, especially the `cmpxchg8b`-backed 64-bit operations and emulation hooks.

## Important APIs/Data Structures
Important types or enums: `__u64_halves`. Notable macros/constants: `_ASM_X86_CMPXCHG_32_H`, `__arch_cmpxchg64`, `__arch_try_cmpxchg64`, `arch_cmpxchg64`, `arch_cmpxchg64_local`, `arch_try_cmpxchg64`, `arch_try_cmpxchg64_local`, `__arch_cmpxchg64_emu`, `arch_cmpxchg64`, `arch_cmpxchg64_local`, `__arch_try_cmpxchg64_emu`, `arch_try_cmpxchg64`.

## Control Flow
Callers reach this file through `cmpxchg.h`; compile-time selection and optional emulation paths hide the complexity from generic atomic users.

## Dependencies
The header has no direct `#include` dependencies, which usually means it expects surrounding include order to supply types or it only forwards declarations/macros.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to compare-exchange and exchange primitives.

## Risks
This file must correctly distinguish native support from emulation and preserve ABI/semantic consistency between them.

## Test/Build Signals
Relevant signals are 14 macro/constant definition(s), header size of about 156 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
