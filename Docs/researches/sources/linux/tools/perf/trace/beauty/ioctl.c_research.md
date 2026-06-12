# Research: sources/linux/tools/perf/trace/beauty/ioctl.c

## Purpose
Decodes ioctl command numbers into symbolic names for common ioctl families in perf trace.

## Important APIs/Data Structures
Important APIs are `syscall_arg__scnprintf_ioctl_cmd`, `ioctl__scnprintf_cmd`, family-specific helpers for tty, DRM, ALSA PCM/control, KVM, vhost, perf, and USBDEVFS, plus `_IOC_*` command field macros and `DEFINE_STRARRAY` generated tables.

## Control Flow
The syscall formatter reads the command and fd, checks the traced fd's device major for USB devices, then decodes by `_IOC_TYPE`. Known families dispatch to table lookups; unknown commands print `(dir,type,nr,size)` style details with optional `_IOC_` prefixes.

## Dependencies
Depends on `beauty.h`, `uapi/asm-generic/ioctls.h`, Linux ioctl encoding macros, thread file tracking, and generated ioctl arrays.

## Integration Points
Integrated into perf trace's ioctl argument formatting path and fed by generator scripts such as `kvm_ioctl.sh`, `perf_ioctl.sh`, `sndrv_*_ioctl.sh`, `usbdevfs_ioctl.sh`, and `vhost_virtio_ioctl.sh`.

## Risks
Only selected ioctl type spaces are decoded, and the source comment notes x86-focused support. Type collisions are possible, with USBDEVFS requiring fd device-major disambiguation from ALSA control commands.

## Test/Build Signals
Build signals are successful inclusion of all generated arrays. Runtime signals are symbolic ioctl names for known devices and structured numeric fallback for unknown commands.
