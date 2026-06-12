# Research: sources/linux/arch/x86/include/asm/atomic64_32.h

## Purpose
Defines the 64-bit atomic API for 32-bit x86, where native wide atomics are conditional and may require alternative patching or helper routines.

## Important APIs/Data Structures
Notable macros/constants: `_ASM_X86_ATOMIC64_32_H`, `ATOMIC64_INIT`, `__ATOMIC64_DECL`, `ATOMIC64_DECL_ONE`, `ATOMIC64_DECL_ONE`, `__alternative_atomic64`, `ATOMIC64_DECL`, `__alternative_atomic64`, `ATOMIC64_DECL`, `alternative_atomic64`, `arch_atomic64_cmpxchg`, `arch_atomic64_try_cmpxchg`.

## Control Flow
Control flow is split between inline front-ends and alternative call sites that dispatch to `cmpxchg8b`-based implementations or emulation paths depending on CPU support.

## Dependencies
Direct dependencies are `linux/compiler.h`, `linux/types.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to atomic arithmetic and synchronization primitives.

## Risks
The file bridges a fundamental ISA gap. Bugs here show up as torn 64-bit state, incorrect fallback selection, or ABI drift between emulated and hardware-assisted paths.

## Test/Build Signals
Relevant signals are compile-time coupling to 2 include(s), 27 macro/constant definition(s), header size of about 313 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
