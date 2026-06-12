# Research: sources/linux/fs/ocfs2/dlm/dlmdebug.h

## Purpose
`dlmdebug.h` declares DLM debug printing and debugfs lifecycle helpers, with no-op inline replacements when debugfs is disabled.

## Important APIs/Data Structures
- `dlm_print_one_mle()` is always declared for MLE diagnostics.
- When `CONFIG_DEBUG_FS` is enabled, `struct debug_lockres` stores debugfs lock-resource iteration state: buffer length, buffer pointer, DLM context, and current lock resource.
- Debugfs lifecycle APIs are `dlm_debug_init()`, `dlm_create_debugfs_subroot()`, `dlm_destroy_debugfs_subroot()`, `dlm_create_debugfs_root()`, and `dlm_destroy_debugfs_root()`.
- When debugfs is disabled, the lifecycle functions are inline empty stubs.

## Control Flow
The header has conditional compile flow only. Debugfs-enabled builds route calls to `dlmdebug.c`; non-debugfs builds compile away debugfs initialization and teardown while keeping call sites simple.

## Dependencies
- Uses DLM types such as `struct dlm_master_list_entry`, `struct dlm_ctxt`, and `struct dlm_lock_resource`.
- The `CONFIG_DEBUG_FS` branch depends on Linux debugfs support through the implementation file.

## Integration Points
- `dlmdomain.c` uses the root/subroot/init/destroy helpers during module and domain lifecycle.
- `dlmmaster.c` uses `dlm_print_one_mle()` when MLE reference or migration invariants fail.
- Debug helper declarations let core DLM code keep diagnostic calls without scattering `#ifdef CONFIG_DEBUG_FS` around domain setup.

## Risks
- Callers still need valid DLM objects even when debugfs is disabled; only debugfs setup is stubbed out.
- `struct debug_lockres` is exposed from the header because seq-file private state needs a shared definition; changing it requires coordinated implementation changes.

## Test/Build Signals
- Compile both debugfs and non-debugfs configurations to verify the conditional API stays consistent.
- Module init/exit smoke tests should verify no unresolved debugfs symbols appear when `CONFIG_DEBUG_FS=n`.
