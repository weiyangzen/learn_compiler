# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_cmdbuf_res.c

## Purpose
`vmwgfx_cmdbuf_res.c` implements a small resource manager for resources created and destroyed through command buffers. It tracks committed resources plus staged add/delete actions so execbuf submission can commit or revert metadata consistently with command submission.

## Important APIs/Data Structures
- `struct vmw_cmdbuf_res` stores a referenced `vmw_resource`, hash item, list node, staging state, and owning manager.
- `struct vmw_cmdbuf_res_manager` owns a hash table of staged/committed resources and a committed-resource list.
- `vmw_cmdbuf_res_lookup()` returns a resource by `(res_type, user_key)`.
- `vmw_cmdbuf_res_add()` stages a resource addition.
- `vmw_cmdbuf_res_remove()` stages removal or cancels an uncommitted add.
- `vmw_cmdbuf_res_commit()` and `vmw_cmdbuf_res_revert()` finalize or undo a caller-owned staging list.

## Control Flow
Add allocates an entry, hashes it immediately, references the resource, marks state `ADD`, and appends to the staging list. Remove looks up the hash key; if the entry was staged for add, it frees it immediately, and if committed, it removes from hash/list, marks `DEL`, and appends to the staging list. Commit moves additions to the manager committed list and frees deletions. Revert frees staged additions and restores staged deletions to the hash and committed list.

## Dependencies
The file depends on `vmwgfx_drv.h`, `vmwgfx_resource_priv.h`, Linux hashtable/RCU hash primitives, `vmwgfx_hash_item`, and `vmw_resource_reference()/unreference()`. The caller is expected to protect manager structures with `cmdbuf_mutex`.

## Integration Points
DX contexts allocate one manager in `vmwgfx_context.c`; command-buffer resource operations in execbuf can stage resources and then call commit or revert after command submission success or failure. Resource `commit_notify` callbacks are invoked during commit.

## Risks
The key packs `res_type << 24` with `user_key`, so valid key ranges must avoid collisions. Lookup returns a resource pointer without taking an extra reference despite the comment saying refcounted, so callers must observe the manager locking/lifetime rules. Staged entries are inserted into the hash before hardware submission, so failure paths must reliably call revert.

## Test/Build Signals
Tests should cover add-then-commit, add-then-revert, remove committed-then-commit, remove committed-then-revert, remove staged-add cancellation, lookup failures, and commit_notify calls. Build requires `enum vmw_cmdbuf_res_state` and `enum vmw_cmdbuf_res_type` definitions from vmwgfx headers.
