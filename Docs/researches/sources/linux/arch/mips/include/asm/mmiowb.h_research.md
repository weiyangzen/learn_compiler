# Research: sources/linux/arch/mips/include/asm/mmiowb.h

## Purpose
This header defines the MIPS implementation of the MMIO write barrier hook used by generic locking and MMIO ordering code.

## Important APIs/data structures
- `mmiowb()`: defined as `wmb()`.
- Inclusion of `<asm-generic/mmiowb.h>` provides the generic wrapper logic around the architecture hook.

## Control flow
1. Callers invoke `mmiowb()` directly or indirectly through generic spinlock/MMIO ordering paths.
2. On MIPS, the macro expands to `wmb()`, enforcing write ordering before lock release or subsequent operations.

## Dependencies
- Includes `<asm/barrier.h>` and the generic MMIO write-barrier header.

## Integration points
- Used by device drivers and generic synchronization code when MMIO writes need ordering relative to lock handoff.

## Risks
- Correctness depends on `wmb()` being strong enough for the platform's MMIO model.
- Minimal local logic means any architecture-specific subtleties must already be captured in `wmb()`.

## Test/build signals
- Build signal is successful inclusion by generic MMIO barrier infrastructure.
- Runtime signal is correct ordering of posted MMIO writes in lock-protected paths.
