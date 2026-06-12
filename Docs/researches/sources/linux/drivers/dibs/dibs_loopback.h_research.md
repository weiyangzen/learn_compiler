# Research: sources/linux/drivers/dibs/dibs_loopback.h

## Purpose
Declares the private data structures and init/exit hooks for the DIBS software loopback device. It also provides no-op inline stubs when `CONFIG_DIBS_LO` is disabled.

## Important APIs/data structures
- `struct dibs_lo_dmb_node`: hashed record for one registered DMB, storing token, length, SBA index, CPU address, DMA address, and refcount.
- `struct dibs_lo_dev`: loopback device state with backpointer to `struct dibs_dev`, DMB count, hash table lock, SBA bitmap, DMB hash table, and release waitqueue.
- `DIBS_LO_DMBS_HASH_BITS` and `DIBS_LO_MAX_DMBS`: hash and capacity constants.
- `dibs_loopback_init()` / `dibs_loopback_exit()`: lifecycle hooks.

## Control flow
Compile-time selection controls behavior:
- With `CONFIG_DIBS_LO`, the real data structures and function prototypes are exposed.
- Without it, callers get inline stubs so the core can call the hooks unconditionally.

## Dependencies
- Public DIBS API from `<linux/dibs.h>`.
- Kernel hash table, spinlock, type, bitmap, refcount, and waitqueue primitives.

## Integration points
- Shared by `dibs_main.c` and `dibs_loopback.c`.
- Encodes the transport-specific storage used through `dibs_dev->drv_priv`.
- Gives the DIBS core a backend-independent lifecycle contract.

## Risks
- `DIBS_LO_MAX_DMBS` is a fixed limit; callers exceeding it will hit allocation failure paths.
- The header exposes transport-private layout to the local directory, so changes here ripple directly into the implementation.

## Test/build signals
- Build signal: when loopback is disabled, references still compile because of inline stubs.
- Test signal: the fixed capacity and exported structures make it straightforward to reason about stress cases such as token collisions and DMB exhaustion.
