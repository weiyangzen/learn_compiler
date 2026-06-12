# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_actions.c

## Purpose

This file implements the generic ACL flexible action builder used by mlxsw model drivers. It encodes hardware action sets, splits action blocks when needed, deduplicates KVD linear action sets and forwarding entries, manages action-owned resources such as counters, mirrors, cookies, policers, and samplers, and exports append helpers for each supported ACL action type.

## Important APIs/Data Structures

- `struct mlxsw_afa` is the action-factory object. It stores `max_acts_per_set`, model-specific `mlxsw_afa_ops`, private ops data, rhashtables for shared sets/forward entries/cookies/policers, an IDR for cookie lookup, and a list of active policers.
- `struct mlxsw_afa_block` is a mutable action chain. It tracks the first/current action set, current action index, finish state, and a per-block resource list.
- `struct mlxsw_afa_set` holds one encoded action-set record (`MLXSW_AFA_SET_LEN`), KVD index, sharing state, trap/police flags, refcount, and temporary prev/next links used during commit.
- `struct mlxsw_afa_resource` is the common destructor hook for resources allocated while building a block.
- Rhashtable-backed resources include forwarding entries (`local_port` to KVD forwarding entry), flow-action cookies (`flow_action_cookie` to 20-bit cookie index), and policers (`fa_index` to firmware policer index).
- Public APIs include `mlxsw_afa_create()`, `mlxsw_afa_block_create()`, `mlxsw_afa_block_commit()`, `mlxsw_afa_block_destroy()`, block set accessors, activity query, continue/jump/terminate, cookie lookup, and many `mlxsw_afa_block_append_*()` functions.

## Control Flow

- `mlxsw_afa_create()` initializes all hash tables and IDR state. Destroy warns if policer or cookie state remains, then destroys the storage.
- `mlxsw_afa_block_create()` always creates a first action set. If the backend requests `dummy_first_set`, it immediately creates a second real set and links the dummy to it.
- Append helpers call `mlxsw_afa_block_append_action()` or `_ext()` to reserve encoded action space. If the current set is full or a trap/police hardware limitation requires separation, a new set is allocated and linked.
- `mlxsw_afa_block_commit()` walks from the last set backwards. Each set is either reused from the set hash table or inserted into KVD via `ops->kvdl_set_add()`, then previous sets are patched with NEXT pointers to the following KVD index.
- `mlxsw_afa_block_destroy()` decrements shared set references and then runs all resource destructors, returning counters, mirror sessions, fwd entries, cookies, policers, and sampler sessions.
- Drop with cookie allocates or reuses a cookie object, writes its 20-bit ID into a TRAPWU action, and later allows RX-side lookup through `mlxsw_afa_cookie_lookup()` under RCU.
- Forward, mirror, counter, police, and sampler appenders allocate backend resources before encoding the action; on encode failure they immediately destroy the resource reference.

## Dependencies

- Kernel facilities: rhashtable, IDR, refcount, list handling, RCU freeing, netlink extack, and flow offload cookies.
- Local helpers: `item.h` provides `MLXSW_ITEM32` field accessors; `trap.h` supplies trap IDs; `core_acl_flex_actions.h` defines the public factory ops and append prototypes.
- Hardware/resource operations are not implemented here. They are injected through `struct mlxsw_afa_ops` callbacks for KVD set storage, forwarding entries, counters, mirrors, policers, and samplers.

## Integration Points

- Spectrum ACL code creates an `mlxsw_afa` with backend callbacks and uses blocks to translate flower/TC/router ACL actions into encoded hardware action sets.
- KVD linear storage is integrated via `kvdl_set_add/del`, `kvdl_set_activity_get`, and `kvdl_fwd_entry_add/del`.
- Flow offload cookies integrate with software reporting of dropped packets; hardware carries a cookie index, and software maps it back with `mlxsw_afa_cookie_lookup()`.
- Mirroring and sampling integrate with SPAN/psample backends through ops callbacks that return mirror-agent IDs encoded into actions.
- Policer and counter actions integrate with backend allocation/free APIs so rule lifetime owns the resources.

## Risks

- `mlxsw_afa_block_destroy()` assumes blocks own all resource references and all references are represented in `resource_list`. Missing a resource entry would leak backend state.
- Commit failure intentionally relies on later destroy for cleanup; callers must destroy failed blocks.
- Action-set sharing is keyed by the full encoded action bytes plus `is_first`. Any uninitialized bytes would break deduplication, but sets are zero-allocated and explicitly initialized.
- Trap and police actions cannot share a set due to hardware limitations. Adding new trap-like or police-like actions must use the correct action type so split logic remains valid.
- Cookie hashing casts cookie bytes to `u32 *` and hashes `cookie_len / sizeof(u32)`, so non-word-length cookies would not fully participate in the hash even though compare checks full length.
- Several append functions return backend extack messages only on some paths; callers should still handle bare errno.

## Test/Build Signals

- Build signal: all exported append helpers and generated `MLXSW_ITEM32` accessors must compile with `core_acl_flex_actions.h`.
- Unit-style signal: constructing blocks with enough actions to exceed `max_acts_per_set` should create linked sets and valid NEXT records after commit.
- Resource signal: create/append/destroy cycles should leave `cookie_idr` empty and `policer_list` empty; destroy warnings catch leaks.
- Behavioral signal: drop-with-cookie followed by cookie lookup should return the original `flow_action_cookie` for nonzero cookie indexes.
- Hardware signal: KVD action activity queries and trap/police combinations validate commit encoding and split behavior on real firmware.
