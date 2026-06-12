# Research: sources/linux/tools/include/uapi/linux/stat.h

## Purpose
This header defines file mode constants and the `statx(2)` result ABI for extended file status queries.

## Important APIs/Data Structures
When libc does not provide them, the file defines `S_IF*`, `S_IS*`, and permission bit constants. `struct statx_timestamp` represents seconds and nanoseconds. `struct statx` carries mask, block size, attributes, ownership, mode, inode, size, blocks, timestamps, device IDs, mount ID, direct-I/O alignment, subvolume ID, atomic write constraints, and reserved expansion space. `STATX_*` request/result bits and `STATX_ATTR_*` file attributes describe which fields were requested or returned.

## Control Flow
There is no control flow in the header. Runtime flow is a `statx()` syscall where userspace passes a mask and receives a `struct statx` with `stx_mask` indicating which fields are valid.

## Dependencies
It depends on `<linux/types.h>`. It conditionally avoids redefining classic mode macros when modern glibc already provides them.

## Integration Points
It integrates with filesystem tools, libc stat wrappers, file managers, backup software, direct-I/O users, and atomic-write capable storage tooling.

## Risks
The struct is explicitly laid out with offsets and reserved fields; changing order or shrinking spare space would break ABI. Consumers must honor `stx_mask` rather than assuming requested fields are populated. `STATX_ALL` is deprecated and should not be used as a forward-looking query mask.

## Test/Build Signals
Build signals include compiling tools using `statx`. Runtime tests should call `statx()` across local filesystems, mount roots, special files, and unsupported fields, checking mask behavior and alignment/atomic-write reporting.
