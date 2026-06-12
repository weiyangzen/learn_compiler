# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_resource.c

## Purpose
This file implements discovery and locking of firmware-declared NFP resources. Resources describe named CPP memory regions and include per-resource mutexes for coordination.

## Important APIs/Data Structures
Private structures are `struct nfp_resource_entry` and `struct nfp_resource`. Public APIs include `nfp_resource_acquire()`, `nfp_resource_release()`, `nfp_resource_wait()`, `nfp_resource_cpp_id()`, `nfp_resource_name()`, `nfp_resource_address()`, `nfp_resource_size()`, and `nfp_resource_table_init()`.

## Control Flow
Acquisition allocates a local handle, locks the global resource table mutex, scans the table for a CRC32 key match, allocates the resource mutex, trylocks it, then releases the global table mutex. Wait helpers retry acquisition until the resource appears or a timeout/interruption occurs. Table init reclaims stale local locks.

## Dependencies
It depends on CPP mutexes, CPP reads, CRC32, NFP resource-name constants, MU target definitions, and Linux sleep/jiffies helpers.

## Integration Points
NSP, NFFW, HWInfo, and resource-table initialization all use this layer before accessing firmware-owned shared memory. It is the synchronization point between host code and firmware resource publishers.

## Risks
Resource names are truncated to an 8-byte firmware key space, so naming must match firmware exactly. Lock wait timeouts and interruptions propagate to higher layers. Reclaim should only run when no local users can exist.

## Test/Build Signals
Runtime signals include waiting-for-resource messages, resource timeout errors, and reclaim warnings for busted mutexes. Successful `nfp_resource_acquire()` is required before NSP/NFFW/HWInfo paths work.
