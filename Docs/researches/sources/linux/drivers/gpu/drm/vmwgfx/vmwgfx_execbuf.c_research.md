# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_execbuf.c

## Purpose

`vmwgfx_execbuf.c` is the vmwgfx command-submission verifier and dispatcher. It accepts userspace SVGA/SVGA3D command buffers, validates that every referenced context, surface, shader, view, stream output object, and buffer object is legal for the caller and device generation, translates userspace handles into hardware-visible IDs, submits the patched command stream through either the FIFO or command-buffer manager, and creates fences for completion reporting.

## Important APIs/data structures

- `struct vmw_sw_context` is the per-submit working state stored on `dev_priv->ctx`: command origin, validation context, resource caches, relocation lists, staged binding state, query-buffer state, and optional DX context.
- `struct vmw_cmd_entry` maps SVGA3D command IDs to verifier callbacks plus policy flags: `user_allow`, `gb_disable`, `gb_enable`, and a command name.
- `struct vmw_relocation` tracks buffer-object relocations for guest pointers and MOB IDs. `vmw_apply_relocations()` patches GMR, VRAM-framebuffer, or MOB references after validation places the BO.
- `struct vmw_resource_relocation` tracks resource-ID relocations and conditional NOP rewrites. `vmw_resource_relocations_apply()` patches validated resource IDs or turns commands into `SVGA_3D_CMD_NOP`.
- `struct vmw_ctx_validation_info` carries context-specific validation metadata: the context resource, current binding state, and staged binding changes for this submission.
- Key exported entry points are `vmw_execbuf_process()`, `vmw_execbuf_ioctl()`, `vmw_execbuf_fence_commands()`, `vmw_execbuf_copy_fence_user()`, `vmw_execbuf_release_pinned_bo()`, `__vmw_execbuf_release_pinned_bo()`, and `vmw_cmd_describe()`.

## Control flow

The ioctl path starts in `vmw_execbuf_ioctl()`. It validates the execbuf ABI version, optionally imports and waits on an input sync-file fence, then calls `vmw_execbuf_process()` with the userspace command pointer, command size, optional DX context handle, fence-report pointer, and flags.

`vmw_execbuf_process()` optionally allocates an output sync-file FD, tries to copy commands directly into a command-buffer allocation via `vmw_execbuf_cmdbuf()`, falls back to the shared bounce buffer if needed, locks `cmdbuf_mutex`, initializes the software context, ties the submission to a DX context if requested, and then calls `vmw_cmd_check_all()`. The command checker walks the byte stream one command at a time. Non-3D SVGA commands are limited to a small kernel-only set in `vmw_cmd_check_not_3d()`. SVGA3D commands are bounds-checked, looked up in `vmw_cmd_entries`, screened for user privilege and guest-backed-object capability policy, and dispatched to the per-command verifier.

Verifier callbacks add resources and BOs to the validation context. Context and surface references usually flow through `vmw_cmd_res_check()`, which looks up the userspace handle, adds the resource to validation, and records a resource relocation for the final hardware ID. Guest pointer and MOB references flow through `vmw_translate_guest_ptr()` or `vmw_translate_mob_ptr()`, which lookup BO handles, constrain placement, add the BO to validation, and defer patching. DX view, shader, stream-output, UAV, query, render-target, vertex-buffer, index-buffer, and constant-buffer commands also update staged context binding state so eviction/swapout can be repaired.

After command verification, `vmw_execbuf_process()` reserves resources and BOs, validates BO placement and resources, optionally rebinds context state under `binding_mutex`, and submits through `vmw_execbuf_submit_fifo()` or `vmw_execbuf_submit_cmdbuf()`. Both paths apply BO relocations, apply resource relocations, and commit the command bytes. The function then updates query-buffer pinning, emits a fence marker via `vmw_execbuf_fence_commands()`, commits staged bindings and command resources, fences the validation objects, copies fence information to userspace, installs an exported sync-file FD if requested, and releases references outside `cmdbuf_mutex`.

Error paths back off BO validation, discard staged binding changes, unreserve resources, clear relocation lists, revert staged command resources, free command-buffer headers, and release any reserved output FD. Query-buffer cleanup has a panic fallback that idles the FIFO and unpins if normal fenced unpinning cannot be set up.

## Dependencies

This file depends on vmwgfx resource, BO, binding, shader, view, stream-output, command-buffer, FIFO, fence, KMS cursor snooping, and validation helpers exposed through `vmwgfx_drv.h`, `vmwgfx_bo.h`, `vmwgfx_binding.h`, `vmwgfx_so.h`, and related driver internals. It also uses DRM/TTM validation and reservation primitives, Linux `sync_file`, userspace copy helpers, vmalloc, and SVGA/SVGA3D command structures and capability bits.

## Integration points

- Userspace reaches this code through `DRM_VMW_EXECBUF`.
- Fence creation integrates with `vmwgfx_fence.c` through `vmw_fence_create()`, `vmw_user_fence_create()`, `vmw_fences_update()`, and fence wait/copy helpers.
- BO placement and fencing integrate with the TTM-backed vmwgfx BO layer.
- Resource validation integrates with vmwgfx context, surface, shader, view, cotable, and stream-output managers.
- KMS cursor updates are snooped from surface DMA commands through `vmw_kms_cursor_snoop()`.
- Command-buffer submission uses `dev_priv->cman` when available; otherwise it reserves FIFO space directly with `VMW_CMD_RESERVE()` or `VMW_CMD_CTX_RESERVE()`.

## Risks

This is a high-risk security boundary because it parses userspace command streams and rewrites handles in place. Important risks are command-size arithmetic mistakes, verifier and device interpretation getting out of sync, missing capability checks for newer commands, invalid resource lifetime assumptions around cached unreferenced resources, relocation offsets pointing outside the copied buffer, and deadlocks between command submission, validation reservation, binding state, and resource destruction. Query-buffer pinning is another delicate area because stale pinned BOs can block migration or cause query-result corruption if the dummy barrier/fence sequence is wrong. Fence-copy failure handling intentionally synchronizes and drops user handles; regressions there can leak handles or leave userspace unable to observe completion.

## Test/build signals

Build coverage should compile vmwgfx with DRM, TTM, sync-file, command-buffer, and guest-backed-object support enabled, because most errors here are type/layout or missing-symbol failures. Runtime signals include successful `DRM_VMW_EXECBUF` submissions for legacy and guest-backed command streams, invalid command rejection with `-EINVAL` or `-EPERM`, imported and exported fence-FD behavior, fence-rep copying, DX context submissions, query-buffer switching, and suspend/device-loss paths that release pinned query BOs. Useful negative tests include oversized command buffers, unsupported SM5 commands on non-SM5 devices, invalid handles, malformed variable-length commands, and userspace copy faults.
