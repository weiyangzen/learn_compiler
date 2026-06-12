# Research: sources/linux/include/uapi/linux/utime.h

## Purpose
`utime.h` exports the legacy userspace structure used by the `utime` family of timestamp-setting interfaces. It preserves the historical ABI shape for passing access and modification times from userspace into the kernel.

## Important APIs/Data Structures
The sole structure is `struct utimbuf`, containing `actime` and `modtime`. Both fields use `__kernel_old_time_t`, marking this as the old time ABI rather than a modern nanosecond or time64 representation.

## Control Flow
There is no runtime logic in the header. Control flow is implicit in syscall usage: userspace populates `struct utimbuf`; the kernel reads `actime` and `modtime`; filesystem code updates inode timestamps according to those values.

## Dependencies
The header includes `<linux/types.h>` for `__kernel_old_time_t`. It depends on the platform UAPI definition of that old time type, which is the relevant ABI boundary for word size and time-range behavior.

## Integration Points
This file integrates with libc headers, syscall wrappers, compatibility paths, and filesystem timestamp update paths that still accept the legacy `utimbuf` layout. Translators or compilers need to preserve the structure name and field order because application source may include this header directly.

## Risks
The significant risk is time-width behavior. Because the structure uses `__kernel_old_time_t`, consumers must not treat it as equivalent to newer time64 APIs. Cross-architecture builds can expose differences in old time representation, and Y2038-sensitive code should avoid assuming this header provides a future-proof timestamp ABI.

## Test/Build Signals
Build signals include successful compilation of programs including `<linux/utime.h>` and ABI checks for `struct utimbuf` field order. Runtime signals are timestamp-setting tests that verify `actime` and `modtime` are honored on filesystems using the legacy syscall path.
