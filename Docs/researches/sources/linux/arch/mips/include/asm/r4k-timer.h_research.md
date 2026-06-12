# Research: sources/linux/arch/mips/include/asm/r4k-timer.h

## Purpose
This header exposes the optional helper used to synchronize R4K-style count registers across CPUs.

## Important APIs/Data Structures
The only API is `synchronise_count_slave(int cpu)`.

## Control Flow
Control is compile-time gated by `CONFIG_SYNC_R4K`. When enabled, the function is declared for out-of-line implementation. When disabled, the header provides an empty inline stub so callers can invoke it unconditionally without introducing dead code elsewhere.

## Dependencies
The header only includes `linux/compiler.h`. Its functional dependency is the `CONFIG_SYNC_R4K` option and the external implementation that exists when that option is enabled.

## Integration Points
Timer and SMP bring-up code can use this helper to align per-CPU count state on systems where R4K timer synchronization matters. The stub pattern keeps call sites simple.

## Risks
The only real risk is assuming the helper always performs synchronization. On kernels built without `CONFIG_SYNC_R4K`, it is explicitly a no-op.

## Test/Build Signals
Build success in both configuration states is the main signal. Runtime validation, when enabled, would come from consistent timer behavior across secondary CPUs after bring-up.
