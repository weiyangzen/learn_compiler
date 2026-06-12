# Research: sources/linux/arch/m68k/include/asm/cmpxchg.h

## Purpose
This header implements m68k exchange and compare-exchange primitives that back the generic `xchg`/`cmpxchg` APIs.

## Important APIs/Data Structures
The main APIs are `__arch_xchg`, `arch_xchg`, `__cmpxchg`, `arch_cmpxchg`, `arch_cmpxchg_local`, and `arch_cmpxchg64_local`/`arch_cmpxchg64`. Error helpers `__invalid_xchg_size` and `__invalid_cmpxchg_size` handle unsupported operand widths. When `CONFIG_RMW_INSNS` is unavailable, the file falls back to generic cmpxchg support and IRQ-masked exchange logic.

## Control Flow
Two implementation families exist. Without RMW instructions, `__arch_xchg` and the atomic cmpxchg fallbacks disable local IRQs, perform a load/store sequence, and restore IRQs. With `CONFIG_RMW_INSNS`, the file uses `casb`, `casw`, and `casl` instructions, retrying exchange loops where needed for `xchg`.

## Dependencies
It depends on `linux/irqflags.h`, `linux/minmax.h`, and generic cmpxchg helpers. The implementation also assumes the architecture’s no-SMP model when relying on IRQ masking.

## Integration Points
This header underlies atomic operations, lock primitives, refcounting, and any generic kernel code that uses `xchg` or `cmpxchg` on m68k.

## Risks
Size handling is manual and limited to 1, 2, and 4 bytes, so callers with odd types depend on correct generic layering. As with `atomic.h`, the fallback strategy is only valid under the architecture’s concurrency assumptions.

## Test/Build Signals
Signals are successful build of atomic and locking code, plus runtime correctness in cmpxchg-heavy paths. Generic atomic or locking tests would exercise these primitives indirectly.
