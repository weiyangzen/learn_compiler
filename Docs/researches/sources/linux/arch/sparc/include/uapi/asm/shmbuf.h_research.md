# Research: sources/linux/arch/sparc/include/uapi/asm/shmbuf.h

## Purpose
Defines SPARC shared-memory UAPI layouts for `shmid64_ds` and `shminfo64`.

## Important APIs/Data Structures
- `struct shmid64_ds` exports permission, timestamps, segment size, creator/last-op pids, and attach count with ABI-width-dependent timestamp fields.
- `struct shminfo64` exports system-wide shared-memory tunables and reserved slots.

## Control Flow
Declarative ABI structures used by shared-memory control syscalls.

## Dependencies
Depends on `<asm/ipcbuf.h>` and `<asm/posix_types.h>`.

## Integration Points
Used by SPARC shared-memory syscalls and userspace control utilities.

## Risks
Padding and type widths are ABI-critical, especially for 32-bit compatibility and large shared-memory sizes.

## Test/Build Signals
Build signal is structure layout consistency across exported headers.
