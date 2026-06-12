# Research: sources/linux/arch/powerpc/include/asm/cmpxchg.h

## Purpose
Implements PowerPC atomic exchange and compare-exchange primitives for 8-, 16-, 32-, and 64-bit objects with local, relaxed, full, and acquire variants.

## Important APIs/data structures
Core helpers include `__xchg_*`, `__cmpxchg_*`, size-dispatching wrappers `__xchg_local()`, `__cmpxchg()`, `__cmpxchg_local()`, `__cmpxchg_relaxed()`, and `__cmpxchg_acquire()`, plus public macros such as `arch_xchg_local`, `arch_cmpxchg`, `arch_cmpxchg_relaxed`, and `arch_cmpxchg64_*`. `BITOFF_CAL` and the `XCHG_GEN`/`CMPXCHG_GEN` macros synthesize byte/halfword operations when `lbarx/lharx` are unavailable.

## Control flow
All operations use load-reserve/store-conditional retry loops. Small-object code either uses direct `lbarx/lharx` instructions or emulates subword atomics by masking inside a 32-bit `lwarx/stwcx.` loop. Size-dispatch wrappers select the correct primitive by `sizeof(*ptr)` and trap unsupported sizes with `BUILD_BUG_ON_MSG`.

## Dependencies
Depends on `linux/compiler.h`, `linux/bug.h`, `asm/synch.h`, configuration flags such as `CONFIG_PPC64` and `CONFIG_PPC_HAS_LBARX_LHARX`, and generic 64-bit local fallback on 32-bit builds.

## Integration points
Backs the kernel atomic/locking infrastructure and any code using `arch_cmpxchg*` or `arch_xchg*` on PowerPC.

## Risks
These paths are sensitive to memory-ordering semantics, object size, and alignment. The subword emulation path relies on correct bit-offset calculation across endian modes, and misuse on unsupported sizes fails at build time rather than runtime.

## Test/build signals
Build signals include compilation of atomic users across 32-bit and 64-bit configs. Runtime confidence comes from locking, RCU, and atomic-operation stress tests on SMP systems.
