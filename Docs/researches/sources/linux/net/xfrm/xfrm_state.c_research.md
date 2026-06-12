# Research: sources/linux/net/xfrm/xfrm_state.c

## Purpose

`xfrm_state.c` implements the Security Association Database (SAD) side of Linux XFRM. It owns `struct xfrm_state` allocation, initialization, protocol/mode registration, state lookup, state insertion/update/delete/flush, acquire-state creation, lifetime timers, hash resizing, offload cleanup, SPI allocation, migration, key-manager dispatch, userspace socket policy compilation, protocol-family registration, auditing, and per-netns state table setup/teardown.

## Important APIs and Data Structures

- `struct xfrm_state` is the SAD entry. This file manages its refcount, `km.state`, timers, selectors, IDs, addresses, marks, `if_id`, lifetimes, replay data, crypto algorithm pointers, type/mode callbacks, offload data, and hash/list links.
- Per-netns state indexes are `state_bydst`, `state_bysrc`, `state_byspi`, `state_byseq`, `state_all`, `state_cache_input`, `state_hmask`, `state_num`, and `xfrm_state_hash_generation`.
- Global registration state includes `xfrm_state_afinfo[NPROTO]`, protocol `struct xfrm_type` pointers, `struct xfrm_type_offload`, mode maps/callbacks, the `xfrm_km_list` manager list, optional compat translator, and state GC lists/workqueues.
- Important exported APIs include `xfrm_register_type()`, `xfrm_unregister_type()`, `xfrm_register_type_offload()`, `xfrm_set_type_offload()`, `xfrm_register_mode_cbs()`, `xfrm_state_alloc()`, `xfrm_state_delete()`, `xfrm_state_flush()`, `xfrm_dev_state_flush()`, `xfrm_sad_getinfo()`, `xfrm_input_state_lookup()`, `xfrm_state_find()`, `xfrm_stateonly_find()`, lookup-by-SPI/address helpers, `xfrm_state_add()`, `xfrm_state_insert()`, `xfrm_state_update()`, `xfrm_state_check_expire()`, walk helpers, key-manager helpers, `xfrm_user_policy()`, `xfrm_state_register_afinfo()`, `xfrm_state_mtu()`, `xfrm_init_state()`, `xfrm_state_init()`, and audit helpers.

## Control Flow

State allocation starts with `xfrm_state_alloc()`, which creates a zeroed cache object, initializes netns ownership, refcounting, hash/list nodes, lifetime and replay timers, default infinite byte/packet limits, lock state, and default CPU-acquire fields. `__xfrm_init_state()` resolves inner and outer modes, loads the protocol type if needed, calls the type `init_state()` method, validates NAT keepalive constraints, and initializes optional mode callbacks. `xfrm_init_state()` then initializes replay handling and marks the state valid.

State insertion uses `xfrm_state_add()` or `xfrm_state_insert()`. The add path checks for duplicate state, validates security constraints, inserts into destination/source/SPI/sequence hash tables and `state_all`, starts the lifetime timer, increments `state_num`, updates NAT keepalive metadata, and schedules hash growth on collisions. The insert helper is used when uniqueness has already been established, including ACQUIRE replacement/update paths.

State lookup uses multiple indexes. Input lookup by mark, destination, SPI, protocol, and family searches SPI buckets and per-CPU input caches. Output lookup in `xfrm_state_find()` first scans a policy state cache, then destination hash buckets with exact and wildcard source addresses. It scores candidates with `xfrm_state_look_at()`, handles offload compatibility, CPU-specific acquire behavior, and valid/acquire/error states. If no valid state exists and key managers are alive, it creates a temporary ACQUIRE state, invokes `km_query()`, installs the larval state into the hash tables, and returns `-EAGAIN`/`-ESRCH` style status through the caller's `err` pointer.

Deletion starts in `xfrm_state_delete()` and `__xfrm_state_delete()`. A non-dead state is marked dead, removed from all hashes and `state_all`, decrements `state_num`, updates NAT keepalive state, asks the device offload layer to delete hardware state, removes tunnel references, drops the allocation reference, and later destroys resources through `xfrm_state_gc_task()` after an RCU grace period. `xfrm_state_flush()` and `xfrm_dev_state_flush()` iterate hash buckets under the state lock, perform security checks, delete matching non-kernel or device states, audit results, and restart safely after each unlocked delete.

Lifetime management is driven by `xfrm_timer_handler()`. It checks hard add/use expirations, soft add/use warnings, packet/byte expiration state, device-offload stat updates, and calls `km_state_expired()` plus audit on hard expiry. `xfrm_state_check_expire()` handles byte/packet soft and hard limits during packet processing. Replay async notification timeout is handled by `xfrm_replay_timer_handler()`.

The key-manager section maintains `xfrm_km_list` and dispatches policy/state notifications, ACQUIRE queries, expire events, NAT mapping events, migration events, reports, and liveness probes. `xfrm_user_policy()` uses registered managers to compile socket policies from userspace data, including optional compat translation.

Per-netns initialization in `xfrm_state_init()` allocates four initial hash tables, a per-CPU input cache, initializes `state_all`, `state_hash_work`, the state lock, and the hash-generation seqcount. `xfrm_state_fini()` flushes states, flushes GC work, checks hash emptiness, frees hash tables, and frees the per-CPU cache.

## Dependencies

This file depends on `net/xfrm.h`, `xfrm_hash.h`, crypto AEAD APIs, PF_KEY/IPsec protocol constants, module loading (`request_module()`), RCU, hlist/list primitives, workqueues, hrtimers/timers, per-netns storage, LSM security hooks, audit hooks, random SPI allocation, optional device offload, optional migration, optional userspace compat translation, and NAT keepalive hooks.

## Integration Points

- Policy lookup and bundle creation in `xfrm_policy.c` call state resolution, state MTU calculation, migration helpers, and state lifetime/use updates.
- XFRM protocol implementations register `struct xfrm_type` and initialize protocol-specific state.
- Address-family implementations register `struct xfrm_state_afinfo`.
- Device offload drivers interact through `xfrm_dev_state_add/delete/free/update_stats`, offload type registration, and packet-offload ordering in hash lists.
- Key-management implementations register `struct xfrm_mgr` and receive ACQUIRE, EXPIRE, mapping, migrate, report, and notify callbacks.
- BPF helpers in `xfrm_state_bpf.c` call `xfrm_state_lookup()` and release references with `xfrm_state_put()`.
- Proc statistics call `xfrm_state_update_stats()` before displaying XFRM counters.

## Risks

- State hash resizing is RCU and seqcount sensitive. Readers retry on `xfrm_state_hash_generation`, while resize swaps four hash tables together; incomplete updates can corrupt lookups.
- State lifetime is split across refcounts, `km.state`, RCU GC, hrtimers, replay timers, tunnel references, and device-offload references. Deletion regressions can leak states, free live states, or leave hardware state behind.
- ACQUIRE creation in `xfrm_state_find()` is on the packet-output path and depends on key-manager liveness. Flooding missing SAs, CPU-specific acquire, or manager failure can affect performance and packet behavior.
- Offload ordering intentionally keeps packet-offload SAs at hash-list heads and skips them for software lookups. Mixing software and hardware SAs is easy to break.
- SPI allocation loops randomly through caller ranges and must avoid SPI zero, duplicates, and signal starvation.
- Mode/type registration uses module references and RCU. Missing `module_put()` or incorrect unregister ordering can break module unload or leave dangling callbacks.
- The local source should be built before functional conclusions are trusted: this file is large and the surrounding subset contains signs of generated or rough code fragments.

## Test/Build Signals

- Build with `CONFIG_XFRM`, IPv4, IPv6, AEAD crypto, and representative optional configs: offload, migration, audit, security XFRM, compat user translation, and NAT traversal.
- Add, update, delete, flush, and walk SAs for AH, ESP, and IPCOMP; cover SPI-specific and address-specific lookups.
- Exercise outbound missing-SA ACQUIRE flow with no key manager, a failing key manager, and a successful key manager.
- Exercise lifetime timers and byte/packet soft/hard expiration, including packet-offload stat refresh.
- Test state hash growth with many SAs and collision-heavy buckets.
- Test device flush and netns teardown under active SAs, timers, replay timers, and pending GC.
- Validate migration by cloning state, adding migrated state, updating matching policy, deleting old states, and restoring on failure.
