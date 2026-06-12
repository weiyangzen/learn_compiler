# Research: sources/linux/include/linux/mtio.h

## Purpose
This header provides compat helpers for magnetic tape ioctl structures. It lets tape drivers return `MTIOCGET` and `MTIOCPOS` data correctly to both native and 32-bit compatibility callers.

## Important APIs/Data Structures
- `struct mtget32` and `struct mtpos32` define the 32-bit layouts for incompatible tape status/position structures.
- `MTIOCGET32` and `MTIOCPOS32` define the compat ioctl command encodings.
- `put_user_mtget()` copies a kernel `struct mtget` to user memory in native or compat layout.
- `put_user_mtpos()` copies a tape block position as either a 32-bit or native long-sized value.

## Control Flow
The inline helpers branch on `in_compat_syscall()`. Compat callers receive packed 32-bit data; native callers receive the ordinary UAPI layout. Copy failures are normalized to `-EFAULT`.

## Dependencies
The header depends on `linux/compat.h`, `uapi/linux/mtio.h`, and `linux/uaccess.h`. It assumes the tape driver has already populated native `struct mtget` or `struct mtpos` data.

## Integration Points
The helpers are intended for the kernel tape drivers that implement compat ioctls. They integrate with the UAPI tape ioctl definitions and the generic `copy_to_user()`/`put_user()` user-access helpers.

## Risks
The helpers only handle output conversion; callers must validate ioctl commands and user pointers before or around their use. Truncation risk exists if native fields exceed the 32-bit compat representation, matching the compat ABI but still important for driver behavior.

## Test/Build Signals
Build coverage requires compat support and tape-driver includes. Runtime signals include native and 32-bit userspace ioctl tests for `MTIOCGET` and `MTIOCPOS`, including invalid user pointers returning `-EFAULT`.
