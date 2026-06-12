# Research: sources/linux/fs/nfsd/cache.h

## Purpose
This header defines the NFSD duplicate reply cache interface and cache-entry representation. The reply cache detects retransmitted non-idempotent RPC requests and can replay or drop cached replies.

## Important APIs/data structures
- `struct nfsd_cacherep` stores cache key fields, rb-tree node, LRU linkage, state/type/security flags, timestamp, and either reply buffer or status.
- States are `RC_UNUSED`, `RC_INPROG`, and `RC_DONE`.
- Lookup return values are `RC_DROPIT`, `RC_REPLY`, and `RC_DOIT`.
- Cache types are `RC_NOCACHE`, `RC_REPLSTAT`, and `RC_REPLBUFF`.
- `RC_EXPIRE` and `RC_CSUMLEN` define expiry time and request checksum size.

## Control flow
The header has no implementation flow, but the intended lifecycle is slab creation, per-net cache initialization, lookup before request execution, update after reply generation, stats display, per-net shutdown, and slab free.

## Dependencies
It depends on SunRPC service request types, NFSD core types, rb-trees, LRU lists, socket addresses, and seq_file for stats.

## Integration points
NFSD request dispatch uses `nfsd_cache_lookup` and `nfsd_cache_update`. Server startup/shutdown uses slab and per-net init/free helpers. Stats code exposes `nfsd_reply_cache_stats_show`.

## Risks
Cache key correctness affects duplicate RPC behavior. The struct uses `sockaddr_in6` for space rather than `sockaddr_storage`, so address handling must respect that representation. Incorrect expiry or checksum coverage can cause false replay or missed duplicate detection.

## Test/build signals
Build signal is NFSD core compilation. Runtime validation should retransmit non-idempotent requests, verify cached status/buffer replay, exercise secure-port keying, observe cache expiry after `RC_EXPIRE`, and inspect reply-cache stats.
