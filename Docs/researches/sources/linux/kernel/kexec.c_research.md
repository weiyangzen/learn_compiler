# Research: sources/linux/kernel/kexec.c

## Purpose
`kexec.c` implements the legacy `kexec_load` syscall path: validating user-supplied kernel segments, allocating a `struct kimage`, loading segments, and installing either a normal or crash kexec image.

## Important APIs/Data Structures
- `kimage_alloc_init()` allocates and initializes a `struct kimage`, copies `struct kexec_segment` entries, validates segment layout, and allocates control/swap pages.
- `do_kexec_load()` serializes image loading, replaces existing images, prepares the machine-specific image, loads all segments, terminates the image, and installs it.
- `kexec_load_check()` performs permission, LSM, lockdown, flag, and segment-count checks.
- `SYSCALL_DEFINE4(kexec_load, ...)` is the native user ABI.
- `COMPAT_SYSCALL_DEFINE4(kexec_load, ...)` converts compat segment structures when `CONFIG_COMPAT` is enabled.

## Control Flow
The syscall first checks capability/security policy and validates architecture flags. It copies the segment array from userspace, then calls `do_kexec_load()`. Loading obtains the global kexec lock, selects `kexec_image` or `kexec_crash_image`, handles uninstall when `nr_segments == 0`, frees any old crash image before overwriting crash memory, allocates and initializes a new image, runs architecture preparation, copies vmcoreinfo for crash kernels, loads each segment, terminates the image, runs post-load hooks, atomically installs the new image, frees the previous image, and releases the lock.

The compat syscall repeats the same policy checks but manually converts each compat segment to native pointer and size fields before calling the common loader.

## Dependencies
- Kexec core helpers from `kexec_internal.h`, including allocation, page lists, segment sanity checks, image loading, and locking.
- Architecture hooks `machine_kexec_prepare()` and `machine_kexec_post_load()`.
- Security hooks `kexec_load_permitted()`, `security_kernel_load_data()`, and `security_locked_down()`.
- Crash dump/hotplug support under `CONFIG_CRASH_DUMP` and `CONFIG_CRASH_HOTPLUG`.
- User memory copy helpers and compat pointer conversion.

## Integration Points
- Installs global `kexec_image` for normal reboot into a new kernel or `kexec_crash_image` for crash dump kernels.
- Crash image loading interacts with `crashk_res` and architecture crash-kernel memory protection.
- LSM/IMA/lockdown policy can reject image loading before memory is copied.
- Segment loading feeds later machine-specific kexec execution paths outside this file.

## Risks
- Loading crash kernels writes directly to reserved crash memory, requiring strict serialization.
- Segment validation and architecture flag checks are security-critical because kexec can bypass normal boot/module restrictions.
- Failure paths must free control pages, old/new images, and reprotect crash memory correctly.
- Compat callers cannot use `KEXEC_ARCH_DEFAULT`, reducing ambiguity but adding a separate conversion path.
- `nr_segments == 0` uninstalls an image, so callers must intentionally distinguish unload from load.

## Test/Build Signals
- Native syscall returns policy errors (`-EPERM`, lockdown/LSM errors), `-EINVAL` for bad flags/counts/architecture, and allocation/load/preparation errors from helper paths.
- Crash-kernel entry validation returns `-EADDRNOTAVAIL` if outside reserved crash memory.
- Practical runtime signals are successful `kexec_load`/unload calls and architecture-specific prepare/post-load diagnostics.
