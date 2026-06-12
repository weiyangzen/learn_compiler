# Research: sources/linux/arch/parisc/lib/bitops.c

## Purpose
Implements out-of-line atomic exchange and compare-exchange primitives for PARISC using hashed spinlocks.

## Important APIs/Data Structures
- Functions: `__xchg64()`, `__xchg32()`, `__xchg8()`, `CMPXCHG()`.
- Notable macros/constants: `CMPXCHG`.

## Control Flow
The implementation is organized around __xchg64, __xchg32, __xchg8, CMPXCHG. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/kernel.h>`, `<linux/spinlock.h>`, `<linux/atomic.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Atomicity depends on the address-hash locking scheme; collisions serialize unrelated locations and any locking bug corrupts synchronization globally.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `CMPXCHG`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
