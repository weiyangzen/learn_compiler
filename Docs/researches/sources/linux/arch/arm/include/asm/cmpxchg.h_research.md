# Research: sources/linux/arch/arm/include/asm/cmpxchg.h

## Purpose
Implements ARM32 exchange and compare/exchange primitives with architecture- and CPU-specific fallbacks, forming the basis for higher-level atomics and lock-free operations.

## Important APIs/data structures
- `__arch_xchg()` and `arch_xchg_relaxed()`
- `arch_cmpxchg_local()`, `arch_cmpxchg_relaxed()`, `__cmpxchg()`, `__cmpxchg_local()`
- `__cmpxchg64()` and generic/local cmpxchg includes
- Legacy StrongARM workaround via `swp_is_buggy`
- External error hooks `__bad_xchg()` and `__bad_cmpxchg()`

## Control flow
The implementation branches at compile time by minimum ARM architecture. ARMv6+ uses `ldrex/strex` variants in retry loops, including byte/halfword operations on architectures newer than plain ARMv6. Older CPUs use `swp/swpb` when safe, or IRQ-disabled emulation on buggy StrongARM parts. Unsupported operand sizes trigger link-time error helpers. 64-bit cmpxchg uses `ldrexd/strexd` retry logic.

## Dependencies
Depends on `asm/barrier.h`, Linux prefetch/IRQ helpers, and `linux/cmpxchg-emu.h` for emulated subword cmpxchg on ARMv6.

## Integration points
This header is the architecture backend for generic xchg/cmpxchg APIs and is consumed directly by `atomic.h` and other lock-free primitives.

## Risks
These primitives are core synchronization machinery. The pre-ARMv6 and StrongARM special cases are especially risky because they rely on IRQ exclusion and prohibit SMP. Width-specific behavior changes with architecture level, so callers must rely on the generic wrappers rather than assume universal subword support.

## Test/build signals
Build signal is successful expansion under the selected ARM architecture and config. Runtime validation is indirect through atomic operations, locking, and wait-free data structures.
