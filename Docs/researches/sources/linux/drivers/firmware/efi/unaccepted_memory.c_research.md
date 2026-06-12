# Research: sources/linux/drivers/firmware/efi/unaccepted_memory.c

## Purpose
Manages EFI unaccepted-memory bitmap state for confidential-computing guests, accepting physical ranges on demand and reporting whether ranges still contain unaccepted memory.

## Important APIs/data structures
Exports `accept_memory()` and `range_contains_unaccepted_memory()`. `accept_range` and `accepting_list` prevent concurrent acceptance of overlapping bitmap units. `unaccepted_memory_lock` protects bitmap and in-progress range state.

## Control flow
`accept_memory()` clips the requested range to the EFI bitmap, extends aligned ends by one unit as a guard, waits out overlapping acceptors, calls `arch_accept_memory()` for set bit ranges, clears accepted bits, and updates softlockup state. `range_contains_unaccepted_memory()` performs the same range normalization and tests bitmap bits.

## Dependencies
Uses EFI unaccepted table access, bitmap helpers, spinlocks, list handling, architecture-specific memory acceptance, crash dump hooks, and optional `/proc/vmcore` callbacks.

## Integration points
Memory allocators and page-table code can call these helpers before touching potentially unaccepted pages. With `CONFIG_PROC_VMCORE`, vmcore filtering treats unaccepted PFNs as non-RAM.

## Risks
Locking is delicate: interrupts stay disabled across acceptance to avoid interrupt-handler deadlock on the same range. Range-extension guards prevent unsafe speculative or unaligned loads into unaccepted memory.

## Test/build signals
Relevant on platforms exposing an EFI unaccepted memory table. Tests should exercise concurrent accept calls and kdump/vmcore behavior when unaccepted PFNs exist.
