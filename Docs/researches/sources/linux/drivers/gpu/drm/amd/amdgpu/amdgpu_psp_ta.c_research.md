# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_psp_ta.c

## Purpose

`amdgpu_psp_ta.c` implements debugfs interfaces for manually loading, invoking, and unloading PSP trusted applications. In this source snapshot, the debugfs plumbing only accepts RAS TA type and routes operations through the PSP RAS TA functions.

## Important APIs/data structures

- Public debugfs initializer: `amdgpu_ta_if_debugfs_init`.
- Debugfs write handlers: `ta_if_load_debugfs_write`, `ta_if_invoke_debugfs_write`, and `ta_if_unload_debugfs_write`.
- Helper functions: `get_bin_version`, `prep_ta_mem_context`, `is_ta_type_valid`, and `set_ta_context_funcs`.
- `ras_ta_funcs` maps generic TA operations to `psp_ras_initialize`, `psp_ras_invoke`, and `psp_ras_terminate`.
- Uses `struct psp_context`, `struct ta_context`, `struct ta_mem_context`, `struct common_firmware_header`, and PSP TA macros from `amdgpu_psp_ta.h`.

## Control flow

When debugfs is enabled, initialization creates a `ta_if` directory under the DRM minor debugfs root with `ta_load`, `ta_unload`, and `ta_invoke` write-only files. Loading copies a user-provided TA type, binary length, and binary payload; validates type and size; selects the TA context/functions; ensures a shared buffer exists; terminates any embedded TA; fills the context binary descriptor; initializes the TA; and copies the new session id back to userspace.

Unloading copies TA type and session id from userspace, selects the context/functions, sets the session id, calls the generic terminate macro, and frees the shared buffer. Invoking copies TA type, session id, command id, shared buffer length, and shared buffer payload; validates the context is initialized; copies the payload into the TA shared buffer; invokes the TA under the RAS context mutex; and copies the shared buffer contents back to userspace.

When debugfs is not enabled, `amdgpu_ta_if_debugfs_init` compiles to an empty function.

## Dependencies

- PSP TA core functions from `amdgpu_psp.c`, especially RAS TA initialize/invoke/terminate and shared-buffer allocation/free.
- Debugfs and file operation infrastructure under `CONFIG_DEBUG_FS`.
- User copy helpers: `copy_from_user`, `copy_to_user`, and `memdup_user`.
- TA firmware header layout for extracting `ucode_version`.

## Integration points

- Exposes `/sys/kernel/debug/dri/<N>/ta_if/ta_load`, `ta_invoke`, and `ta_unload`.
- Mutates `adev->psp.ta_funcs` and selected TA context before using the macros in `amdgpu_psp_ta.h`.
- Uses `psp->ras_context.mutex` for invoke serialization because only RAS is accepted by `is_ta_type_valid`.

## Risks

- Only `TA_TYPE_RAS` is considered valid; adding new TA types requires updating validation, function mapping, and locking.
- The load path returns `ret` rather than byte count on success, which is a debugfs ABI detail userspace must account for.
- Input parsing trusts `len` only indirectly; malformed buffers can fail in user-copy or memdup paths.
- `prep_ta_mem_context` rejects shared buffers larger than the allocated TA shared memory, but invoke must still be careful with user-provided lengths.
- `psp->ta_funcs` is a shared pointer in `psp_context`; concurrent use by other TA debug operations could race without external serialization.

## Test/build signals

- Build behavior changes with `CONFIG_DEBUG_FS`.
- Runtime validation requires debugfs mounted, PSP initialized, RAS TA firmware available, and permissions to write debugfs files.
- Useful tests cover load/invoke/unload, invalid TA type, oversized TA binary over `PSP_1_MEG`, shared buffer too large, uninitialized invoke, and TA response-status failures.
