# Research: sources/linux/drivers/accel/habanalabs/common/context.c

## Purpose
This file manages Habanalabs execution contexts. It creates user and kernel contexts, initializes per-context submission state, owns ASID assignment, VM and CB-VA setup, encapsulated-signal handle tracking, fence lookup for wait ioctls, and orderly destruction when the last reference is dropped.

## Important APIs/data structures
- `struct hl_ctx`: primary per-context object. It stores the owning device, optional owning `hl_fpriv`, ASID, CS sequence state, pending-fence ring, outcome store, memory-hash structures, and encapsulated signal manager.
- `struct hl_ctx_mgr`: per-file-descriptor manager that owns an IDR of contexts and a mutex for handle allocation/removal.
- `struct hl_encaps_signals_mgr`: context-local manager with a lock and IDR of `hl_cs_encaps_sig_handle` objects.
- `hl_ctx_create()`: allocates a new user context, installs it in the file-private context manager, runs full context initialization, and binds it to the owning `hl_fpriv`.
- `hl_ctx_init()`: shared initializer for user and kernel contexts. It sets up refcounting, sequence tracking, pending fence storage, outcome-store freelists/hash, VM state, optional CB-VA pool, decoder context state, and ASIC-specific context init.
- `hl_ctx_do_release()` / `hl_ctx_put()`: terminal release path for context ownership.
- `hl_get_compute_ctx()`: returns the single active compute context by walking `hdev->fpriv_list`.
- `hl_ctx_get_fence()` and `hl_ctx_get_fences()`: fetch fence references from the `cs_pending` ring under `cs_lock`.
- `hl_ctx_mgr_init()` / `hl_ctx_mgr_fini()`: initialize and tear down the per-file-descriptor context manager.

## Control flow
- User-context creation starts in `hl_ctx_create()`. It allocates a zeroed `hl_ctx`, reserves a handle in the per-file `idr`, calls `hl_ctx_init()` with `is_kernel_ctx=false`, then takes a reference on the owning `hl_fpriv` and stores the backpointer in `hpriv->ctx`.
- `hl_ctx_init()` first sets universal state: device pointer, refcount, CS sequence starting at 1, `cs_lock`, context-switch tokens, `cs_pending` ring allocation, and the preallocated outcome-store node pool.
- The initializer then diverges by context type. Kernel contexts get ASID 0 (`HL_KERNEL_ASID_ID`), VM init, and ASIC `ctx_init`. User contexts allocate an ASID, initialize VM state, initialize the mapped-CB VA pool, call ASIC `ctx_init`, initialize the encapsulated-signal manager, and initialize the timestamp-registration mutex.
- On any failure in `hl_ctx_init()`, the unwind path tears down only the state already acquired: CB-VA pool, VM state, ASID, hardware-block memory tracking, and the pending-fence array.
- Destruction is driven by `hl_ctx_put()` and `hl_ctx_do_release()`. Once the kref reaches zero, `hl_ctx_fini()` runs full teardown, then `hl_ctx_do_release()` clears `hpriv->ctx` under `ctx_lock`, drops the `hl_fpriv` reference, and frees the context object.
- `hl_ctx_fini()` releases hardware-block memory metadata, drops all retained pending-fence references, and then performs different finalization for user vs kernel contexts.
- User-context finalization disables debug mode if needed, calls ASIC `ctx_fini`, stops decoder cores for this context via `hl_dec_ctx_fini()`, tears down CB VA state and VM state, frees the ASID, finalizes encapsulated signal handles, and destroys the timestamp-registration mutex.
- Kernel-context finalization is narrower: ASIC `ctx_fini`, VM context finalization, and MMU context finalization.
- Wait support uses `hl_ctx_get_fence_locked()` to validate sequence windows against `ctx->cs_sequence` and the ring size, then returns either an error (`seq` not yet issued), `NULL` (fence fell out of the ring), or a referenced fence pointer.
- `hl_get_compute_ctx()` walks the device’s open file-private list, acquires the one stored context, and returns a referenced pointer if it still exists. The code assumes at most one compute user is active.
- `hl_ctx_mgr_fini()` iterates the manager’s IDR, drops every context reference through `hl_ctx_do_release()`, then destroys the IDR and mutex.

## Dependencies
- Uses the decoder cleanup entrypoint `hl_dec_ctx_fini()` from `decoder.c`.
- Uses fence helpers declared in `command_submission.c`, especially `hl_fence_put()` and `hl_fence_get()`, because the context owns the pending-fence ring used by wait ioctls.
- Relies on many subsystem helpers declared through `habanalabs.h`: `hl_vm_ctx_init/fini`, `hl_mmu_ctx_fini`, `hl_cb_va_pool_init/fini`, `hl_asid_alloc/free`, `hl_hw_block_mem_init/fini`, and `hl_hpriv_get/put`.
- Calls ASIC callbacks `ctx_init()` and `ctx_fini()` to bind file-local context state to device-specific runtime.

## Integration points
- Device init/reset paths use `hl_ctx_init()` for the kernel context and `hl_ctx_put()` for kernel-context teardown.
- Command submission and wait paths rely on `ctx->cs_pending`, `ctx->cs_sequence`, and `hl_ctx_get_fence()` to expose live or recently-completed CS state.
- Encapsulated signal handle release functions in this file are invoked from command submission teardown when staged/signal CS objects complete or roll back.
- Debugfs integration is indirect but important: comments and ordering in `hl_device_init()` indicate debugfs structures must already exist before `hl_ctx_init()` runs.

## Risks
- The file assumes single active compute context semantics in `hl_get_compute_ctx()` and also sets `hdev->is_compute_ctx_active` as a global flag. Any move toward multi-context support will require careful redesign of these assumptions.
- Pending fences are stored in a ring indexed by sequence modulo `max_pending_cs`. Correctness depends on strict sequence progression and timely fence release; off-by-one or wrap bugs would break waits in subtle ways.
- Cleanup order matters. User teardown disables debug mode before ASIC `ctx_fini`, and stops decoders before freeing VM/ASID state. Reordering could leave hardware referencing freed address-space resources.
- Encapsulated signal manager finalization warns if handles remain in the IDR and then releases them. That implies rollback/completion is expected to have drained them earlier; residual handles indicate cross-file lifecycle bugs.

## Test/build signals
- Failure paths log distinct errors for ASID exhaustion, VM init failure, CB-VA setup failure, and ASIC context-init failure; those are the main runtime markers when testing context creation.
- Wait-path behavior can be exercised by querying just-issued, completed, and old sequence numbers to confirm the three-way fence result: live fence, `NULL` gone-fence case, and `-EINVAL` for future sequences.
- Build-time sensitivity is moderate: this file depends on shared context, VM, ASID, and fence declarations but has relatively compact control flow, so interface drift in those helpers should be caught quickly by compile failures.
