# Research: sources/linux/kernel/kexec_internal.h

## Purpose
`kexec_internal.h` is the private interface shared by the kexec core and file-mode loader implementation. It centralizes internal `struct kimage` lifecycle declarations, the NMI-safe kexec lock helpers, optional purgatory cleanup hooks, and optional kexec handover hooks.

## Important APIs and Data Structures
- Declares core image helpers: `do_kimage_alloc_init()`, `sanity_check_segment_list()`, `kimage_free_page_list()`, `kimage_free()`, `kimage_load_segment()`, `kimage_terminate()`, and `kimage_is_destination_range()`.
- Declares `extern atomic_t __kexec_lock` and inline `kexec_trylock()` / `kexec_unlock()`.
- Under `CONFIG_KEXEC_FILE`, declares `kimage_file_post_load_cleanup()`, `kexec_purgatory`, and `kexec_purgatory_size`.
- Under `CONFIG_KEXEC_HANDOVER`, declares `kho_locate_mem_hole()` and `kho_fill_kimage()` with no-op fallbacks otherwise.

## Control Flow
There is no standalone runtime flow. The header shapes control flow by allowing syscall/file loaders to allocate and fill a `kimage`, then hand that image back to core code for segment loading, termination, cleanup, and execution.

The lock helpers use `atomic_try_cmpxchg_acquire()` and `atomic_set_release()` rather than a regular mutex because crash kexec can run from NMI panic contexts.

## Dependencies
The header includes `<linux/kexec.h>` and conditionally `<linux/purgatory.h>`. It depends on atomic operations, `struct list_head`, `struct kimage`, `struct kexec_buf`, and configuration symbols for file-mode kexec and kexec handover.

## Integration Points
- Included by `kexec_core.c` and `kexec_file.c`.
- Bridges the generic file-mode loader with purgatory object data linked elsewhere.
- Provides fallback behavior when `CONFIG_KEXEC_FILE` or `CONFIG_KEXEC_HANDOVER` is disabled, keeping call sites simpler.

## Risks
- Lock semantics are part of crash-path correctness; replacing the atomic lock with sleeping synchronization would be unsafe.
- The `CONFIG_KEXEC_HANDOVER` fallback `kho_locate_mem_hole()` returns `1`, meaning “continue normal search” in the caller’s convention. That return-value contract is easy to misuse.
- Header-only stubs must stay behaviorally aligned with the enabled implementations.

## Test/Build Signals
- Compile coverage should include combinations of `CONFIG_KEXEC_FILE` and `CONFIG_KEXEC_HANDOVER` enabled and disabled.
- Static analysis should confirm no sleeping lock is introduced into crash/NMI-sensitive paths.
- Link tests should ensure `kexec_purgatory` symbols are available when file-mode purgatory support is enabled.
