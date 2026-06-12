# Research: sources/linux/net/tipc/core.h

## Purpose
`core.h` is the central internal TIPC header. It gathers common kernel includes, declares shared globals, defines the per-network-namespace `struct tipc_net`, provides inline accessors and sequence helpers, and exposes sysctl registration hooks.

## Important APIs/Data Structures
Important constants include `TIPC_MOD_VER`, `NODE_HTABLE_SIZE`, `MAX_BEARERS`, `TIPC_DEF_MON_THRESHOLD`, `NODE_ID_LEN`, and `NODE_ID_STR_LEN`. `struct tipc_net` stores node identity, numeric address, network ID, random seed, legacy format flag, node hash/list state, monitor array, bearer array, broadcast lock/base/link, socket rhashtable, name table, topology server, subscription count, cluster capabilities, loopback packet type, optional crypto TX handle, finalize work, and workqueue count.

Inline helpers include `tipc_net()`, `tipc_netid()`, `tipc_nodes()`, `tipc_name_table()`, `tipc_topsrv()`, `tipc_hashfn()`, 16-bit sequence comparison helpers `mod()`, `less_eq()`, `more()`, `less()`, range check `tipc_in_range()`, `tipc_net_hash_mixes()`, and `hash128to32()`.

## Control Flow
Most functions are inline accessors used throughout TIPC. Sequence helpers compare wrapping 16-bit values for link/window logic. `hash128to32()` folds a 16-byte identity into a 32-bit value, falling back to OR if XOR folding yields zero. Sysctl registration is declared when `CONFIG_SYSCTL` is enabled and compiled to no-op stubs otherwise.

## Dependencies
The header depends on public TIPC headers, kernel memory/timer/string/interrupt/atomic/netdevice/list/slab/vmalloc/rtnetlink/etherdevice APIs, generic net namespace storage, rhashtable, genetlink, and net namespace hash helpers.

## Integration Points
Every listed TIPC C file includes or depends on `core.h`. `core.c` allocates per-net storage matching `struct tipc_net`; `addr.c`, `bcast.c`, and `bearer.c` use the inline accessors and fields for node identity, broadcast, bearer, and net ID state.

## Risks
`struct tipc_net` is a dense shared state object, so field lifetime is governed by pernet init/exit order. Locking is split across node list lock, broadcast lock, RCU bearer pointers, rhashtable, and workqueue counters. Sequence comparison helpers must be used consistently for 16-bit wraparound semantics. `hash128to32()` casts a byte pointer to `__be32 *`, so callers must provide suitably sized identity data.

## Test/Build Signals
Signals include successful compilation of all TIPC objects, correct per-net allocation size registration, namespace creation/destruction, sequence-window behavior in link tests, stable node hash distribution, sysctl builds with and without `CONFIG_SYSCTL`, and crypto builds with and without `CONFIG_TIPC_CRYPTO`.
