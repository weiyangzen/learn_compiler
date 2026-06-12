# Research: sources/linux/include/uapi/linux/kernel-page-flags.h

## Purpose
`kernel-page-flags.h` defines bit indices exported through `/proc/kpageflags`, describing kernel page state to privileged user-space tools.

## Important APIs/Data Structures
The header defines `KPF_*` bit numbers for page states such as locked, error, referenced, uptodate, dirty, LRU, active, slab, writeback, reclaim, buddy, mmap, anonymous, swapcache, swapbacked, compound, huge, unevictable, HW poison, no-page, KSM, THP, offline, zero page, idle, and PGTABLE.

## Control Flow
User-space memory analysis tools read 64-bit entries from `/proc/kpageflags` and test the corresponding bit indices to classify each page frame. The header supplies the stable mapping from bit position to page-state name.

## Dependencies
The header has no include dependencies and declares no structures.

## Integration Points
It integrates with `/proc/kpageflags`, memory diagnostics, page-owner style analysis, NUMA/debug tooling, and tests that inspect page state transitions.

## Risks
Some flags are only meaningful for kernel internals and may require privilege to read. Page state can change concurrently while tools inspect it. Consumers must treat unknown future bits conservatively.

## Test/Build Signals
Build checks should include the constants in tooling. Runtime tests should read `/proc/kpageflags` where permitted, verify known bits on allocated/dirty/idle pages, and tolerate permission denial on restricted systems.
