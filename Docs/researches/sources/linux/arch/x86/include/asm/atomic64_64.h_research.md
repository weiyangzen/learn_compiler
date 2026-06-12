# Research: sources/linux/arch/x86/include/asm/atomic64_64.h

## Purpose
Implements native 64-bit atomic operations for x86-64 using inline locked arithmetic and compare-exchange primitives.

## Important APIs/Data Structures
Notable macros/constants: `_ASM_X86_ATOMIC64_64_H`, `ATOMIC64_INIT`, `arch_atomic64_sub_and_test`, `arch_atomic64_inc`, `arch_atomic64_dec`, `arch_atomic64_dec_and_test`, `arch_atomic64_inc_and_test`, `arch_atomic64_add_negative`, `arch_atomic64_add_return`, `arch_atomic64_sub_return`, `arch_atomic64_fetch_add`, `arch_atomic64_fetch_sub`.

## Control Flow
Operations are mostly macro-expanded wrappers over `cmpxchg`/`xadd` style primitives, with return-value variants sharing a small number of underlying mechanisms.

## Dependencies
Direct dependencies are `linux/types.h`, `asm/alternative.h`, `asm/cmpxchg.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to atomic arithmetic and synchronization primitives.

## Risks
Because higher-level synchronization builds on this API, subtle ordering or width mistakes can create system-wide data races.

## Test/Build Signals
Relevant signals are compile-time coupling to 3 include(s), 18 macro/constant definition(s), header size of about 166 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
