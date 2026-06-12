# Research: sources/linux/include/uapi/linux/cachefiles.h

## Purpose
This header defines the userspace cachefiles daemon messaging ABI for cache open, close, and read events, plus an ioctl used to complete read requests.

## Important APIs/data structures
`CACHEFILES_MSG_MAX_SIZE` caps daemon messages at 1024 bytes. `enum cachefiles_opcode` defines open, close, and read operations. `struct cachefiles_msg` is the common header with message ID, opcode, total length, object ID, and flexible payload. `struct cachefiles_open` describes volume and cookie keys, anon-fd, flags, and packed key data. `struct cachefiles_read` describes an offset and length. `CACHEFILES_IOC_READ_COMPLETE` acknowledges a read request by message ID.

## Control flow
The kernel sends a `cachefiles_msg` to a daemon. The daemon dispatches by opcode, parses the payload, performs cache operations, and uses the read-complete ioctl when a read is satisfied.

## Dependencies
It includes `linux/types.h` and `linux/ioctl.h`.

## Integration points
The ABI integrates FS-Cache/netfs kernel code with a user-space cachefiles daemon. The anon-fd in open messages gives user space access to a cache file while object IDs and message IDs correlate later events.

## Risks
Payloads contain variable-length strings and binary cookie keys, so bounds checks against `len` and `CACHEFILES_MSG_MAX_SIZE` are essential. Daemon/kernel version skew can affect flag interpretation. Read completion by ID must avoid completing stale or duplicate messages.

## Test/build signals
Build signals include compiling a cachefiles daemon against the header. Runtime signals include daemon integration tests that receive open/read/close messages, parse variable payloads correctly, and complete reads with `CACHEFILES_IOC_READ_COMPLETE`.
