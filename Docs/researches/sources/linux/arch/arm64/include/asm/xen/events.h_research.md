# Research: sources/linux/arch/arm64/include/asm/xen/events.h

## Purpose
- Defines the ARM64 Xen event-channel and IPI glue expected by generic Xen event code.

## Important APIs/data structures
- `enum ipi_vector` reserves the Xen IPI namespace, even though ARM64 does not populate additional vectors here.
- `xen_irqs_disabled()` forwards to `regs_irqs_disabled()`.
- `xchg_xen_ulong()` and `xen_support_evtchn_rebind()` provide architecture hooks for generic Xen code.

## Control flow
- There is no complex control flow; the header supplies tiny inline hooks and constants consumed by higher-level Xen event logic.

## Dependencies
- Depends on ptrace register definitions and atomic exchange primitives.

## Integration points
- Used by Xen interrupt and event-channel code compiled for ARM64.

## Risks
- The placeholder enum means vector accounting is intentionally minimal; code that assumes x86-style populated vectors would be wrong on ARM64.

## Test/build signals
- Compile-time correctness under Xen ARM64 builds is the main signal.
