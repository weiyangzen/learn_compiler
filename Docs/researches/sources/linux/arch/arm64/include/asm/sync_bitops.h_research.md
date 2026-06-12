# Research: sources/linux/arch/arm64/include/asm/sync_bitops.h

## Purpose
This header provides arm64 “always SMP-safe” bit operations for environments like Xen where even a UP guest may need inter-CPU-safe semantics when communicating with external agents.

## Important APIs/data structures
It exports `sync_set_bit`, `sync_clear_bit`, `sync_change_bit`, `sync_test_and_set_bit`, `sync_test_and_clear_bit`, `sync_test_and_change_bit`, `sync_test_bit`, and `arch_sync_cmpxchg`.

## Control flow
There is no separate runtime algorithm; the header simply aliases each sync operation to the SMP-safe bitop or cmpxchg implementation regardless of `CONFIG_SMP`.

## Dependencies
It depends on `asm/bitops.h` and `asm/cmpxchg.h`.

## Integration points
Xen and any code that needs architecture-guaranteed SMP-safe bit operations even on nominal UP kernels use these aliases through generic interfaces.

## Risks
The main risk is semantic misunderstanding: these wrappers exist specifically because some non-sync bitops are not safe enough under `!CONFIG_SMP`. Repointing them to weaker operations would break external synchronization patterns.

## Test/build signals
Validation is mostly runtime under virtualization or other cross-entity synchronization scenarios. The header itself contains only aliasing, so there are no local assertions.
