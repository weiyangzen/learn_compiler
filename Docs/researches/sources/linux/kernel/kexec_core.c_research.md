# Research: sources/linux/kernel/kexec_core.c

## Purpose
`kexec_core.c` implements the shared core for loading and executing a replacement kernel image. It owns `struct kimage` allocation, segment validation, source/control page management, crash-kernel special handling, the final `kernel_kexec()` transition path, and `/sys/kernel/kexec` plus sysctl visibility.

## Important APIs and Data Structures
- Global state: `atomic_t __kexec_lock`, `bool kexec_in_progress`, `struct kimage *kexec_image`, `struct kimage *kexec_crash_image`, and `kexec_load_disabled`.
- Image lifecycle APIs: `do_kimage_alloc_init()`, `sanity_check_segment_list()`, `kimage_load_segment()`, `kimage_terminate()`, `kimage_free()`, and `kimage_is_destination_range()`.
- Memory descriptors are encoded as `kimage_entry_t` entries with `IND_DESTINATION`, `IND_SOURCE`, `IND_INDIRECTION`, and `IND_DONE`.
- Control, destination, and unusable allocations are tracked through `image->control_pages`, `image->dest_pages`, and `image->unusable_pages`.
- Runtime entrypoint: `kernel_kexec()` validates a loaded image, serializes with `kexec_trylock()`, prepares shutdown/suspend state, and calls `machine_kexec()`.

## Control Flow
Image creation starts with `do_kimage_alloc_init()`, which initializes the kimage lists, default type, and crash-hotplug metadata. `sanity_check_segment_list()` validates page alignment, memory limits, overlap, size relationships, total memory pressure, crash-kernel bounds, and accepted-memory state.

Segment loading dispatches through `kimage_load_segment()`. Default images use `kimage_load_normal_segment()`, which builds the indirection list and copies user or file-mode kernel buffers into allocated source pages. Crash images use `kimage_load_crash_segment()`, copying directly into the reserved crash range. CMA-backed segments use `kimage_load_cma_segment()`.

Execution uses `kernel_kexec()`. It acquires the NMI-safe kexec lock, optionally follows the `CONFIG_KEXEC_JUMP` preserve-context suspend flow, otherwise prepares a reboot-style shutdown, dumps kmsg state, and jumps via `machine_kexec(kexec_image)`. Cleanup and sysfs setup are separate init paths.

## Dependencies
This file depends on generic memory-management primitives, sysfs, sysctl, reboot/power-management hooks, crash dump state, architecture kexec hooks, and `kexec_internal.h`. It calls architecture-specific APIs such as `machine_kexec_prepare()`, `machine_kexec_cleanup()`, `machine_shutdown()`, `machine_kexec()`, `arch_kexec_post_alloc_pages()`, and crash-resource protection helpers.

## Integration Points
- Shared by syscall/file-mode kexec loaders through `kexec_internal.h`.
- Exposes `/sys/kernel/kexec/{loaded,crash_loaded,crash_size,...}` and compatibility symlinks under `/sys/kernel`.
- Registers kernel sysctls for `kexec_load_disabled`, `kexec_load_limit_panic`, and `kexec_load_limit_reboot`.
- Integrates with crash dump reservation, vmcoreinfo copying, IMA segment mapping via `kimage_map_segment()`, memory hotplug metadata, and liveupdate reboot flow.

## Risks
- The source contains duplicated statements in this subset, including a doubled `for` line in `sanity_check_segment_list()`, duplicated `if (image->file_mode)` in `kimage_free()`, and a duplicated `return NULL` in `kimage_map_segment()`. These are build-risk signals in the listed source.
- Page allocation has subtle invariants: a source page must be either its own destination or not a destination. Bugs here could corrupt the current or next kernel image.
- Crash-kernel paths directly touch reserved physical memory and rely on precise bounds checks.
- `kernel_kexec()` is a high-impact transition path; lock ordering, CPU hotplug, syscore, and PM interactions are safety critical.

## Test/Build Signals
- Build coverage depends on `CONFIG_KEXEC_CORE`, `CONFIG_KEXEC`, `CONFIG_KEXEC_FILE`, `CONFIG_CRASH_DUMP`, `CONFIG_KEXEC_JUMP`, `CONFIG_SYSCTL`, and crash hotplug/reserve options.
- Useful validation signals include successful kernel build, sysctl registration under `/proc/sys/kernel`, `/sys/kernel/kexec` attributes, loading/unloading normal and crash images, and architecture kexec smoke tests.
- The duplicated-token findings should be checked by compiling this subset with the relevant configs enabled.
