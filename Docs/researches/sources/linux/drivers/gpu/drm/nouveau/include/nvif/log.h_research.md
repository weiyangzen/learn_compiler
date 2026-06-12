# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/log.h

## Purpose
Defines debugfs-gated NVIF logging cleanup state so logging buffers can be tracked on a list and shut down when the Nouveau module exits.

## Important APIs/Data Structures
- Structs: `nvif_log`, `nvif_logs`, and `list_head`.
- Callback member: `shutdown` in `struct nvif_log`.
- Macro: `NVIF_LOGS_DECLARE` for static list-head initialization.
- Inline helper: `nvif_log_shutdown`.
- Externs: `gsp_logs` when `CONFIG_DEBUG_FS` is enabled.

## Control Flow
When debugfs support is enabled, callers keep each logging buffer as an `nvif_log` entry on an `nvif_logs` list. During teardown, `nvif_log_shutdown()` walks the list with `list_for_each_entry_safe()` and calls each entry's `shutdown()` callback; the callback is expected to delete its list entry and free backing resources.

## Dependencies
- No direct includes in this header.
- Depends on debugfs builds supplying Linux list helpers and on `CONFIG_DEBUG_FS` to expose the logging structures at all.

## Integration Points
- Used by Nouveau debug/logging code that owns logging buffers, including the exported `gsp_logs` list.
- The shutdown callback contract integrates buffer-specific cleanup with module-level teardown.

## Risks
The shutdown callback must remove the list entry as documented. If a callback leaves an entry linked, frees without unlinking, or is called outside the debugfs configuration assumptions, teardown can leak buffers or corrupt the list walk.

## Test/Build Signals
- Build signal: protected by an include guard.
- Configuration-sensitive path: `CONFIG_DEBUG_FS` gates all substantive declarations.
- Runtime validation comes from debugfs logging setup and module unload cleanup paths.
