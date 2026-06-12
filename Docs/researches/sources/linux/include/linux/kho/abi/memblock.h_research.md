# Research: sources/linux/include/linux/kho/abi/memblock.h

## Purpose
This header defines the memblock KHO FDT ABI for preserving `reserve_mem` command-line reservations across a kexec handover.

## Important APIs/Data Structures
`MEMBLOCK_KHO_FDT` names the top-level memblock KHO entry. `MEMBLOCK_KHO_NODE_COMPATIBLE` identifies the root memblock ABI version, and `RESERVE_MEM_KHO_NODE_COMPATIBLE` identifies per-reservation nodes. Reservation nodes carry `start` and `size` u64 properties as documented.

## Control Flow
The old kernel serializes named `reserve_mem` regions into a memblock FDT. The new kernel parses the entry, validates compatible strings, and restores reservations at the same physical addresses.

## Dependencies
The header is self-contained aside from general kernel FDT/KHO usage implied by consumers.

## Integration Points
It integrates memblock reservation management with KHO subtree publication and early boot reservation consumption.

## Risks
Changing node names, property names, or compatible strings breaks handover compatibility. Restored physical addresses must still be valid and unavailable to ordinary early allocation.

## Test/Build Signals
Tests should verify serialized start/size cells, named reservation preservation, compatible-string mismatch handling, and early boot reservation conflicts.
