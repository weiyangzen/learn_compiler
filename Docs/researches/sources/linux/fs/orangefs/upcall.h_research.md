# Research: sources/linux/fs/orangefs/upcall.h

## Purpose

This header defines the kernel-to-userspace OrangeFS upcall request payloads. It is the request side of the OrangeFS device protocol: VFS operations populate these fixed-layout structures, userspace reads them, and corresponding downcalls return status and results.

## Important APIs/Data Structures

- Per-operation request structs cover I/O, lookup, create, symlink, getattr, setattr, remove, mkdir, readdir, readdirplus, rename, statfs, truncate, readahead-cache flush, mount, unmount, xattr operations, cancel, fsync, parameter requests, performance counters, fs keys, and feature negotiation.
- `struct orangefs_upcall_s` contains operation type, uid/gid, pid/tgid, compatibility trailer fields, and a union of all request payloads.
- `enum orangefs_param_request_type` and `enum orangefs_param_request_op` define tunable parameter operations.
- `enum orangefs_perf_count_request_type` defines performance counter query targets.

## Control Flow

The header has no executable control flow. Runtime flow is structural: callers allocate an OrangeFS kernel operation, set `upcall.type`, fill the matching `upcall.req.*` member, and pass it to `service_operation()`. The waitqueue/device path then exposes the request to userspace and waits for a matching downcall.

## Dependencies

The request structs depend on protocol types from `protocol.h`, especially `struct orangefs_object_kref`, `struct ORANGEFS_sys_attr_s`, `struct ORANGEFS_keyval_pair`, OrangeFS name/xattr limits, and `enum ORANGEFS_io_type`. Fixed-width integer fields and explicit padding preserve ABI layout across 32-bit and 64-bit interactions.

## Integration Points

`orangefs-utils.c` fills GETATTR and SETATTR requests and extracts fsids from many union members. `super.c` fills mount, unmount, statfs, and feature requests. `xattr.c` fills get, set, list, and remove xattr requests. `waitqueue.c` stamps pid/tgid and queues the containing operation.

## Risks

The file is ABI-sensitive. Field reordering, padding changes, enum value changes, or buffer size changes can break communication with the userspace OrangeFS client. Because the request union is selected by `type`, a wrong type/member pairing will send malformed data. String fields use fixed protocol maximums, so callers must avoid truncation and guarantee null termination where required.

## Test/Build Signals

Build signals include all OrangeFS operation producers compiling against the same union member names. Runtime signals include successful device reads of every operation family, correct uid/gid propagation, compatibility with 32-bit userspace clients, successful parameter/debug requests, and feature negotiation for userspace versions that support `ORANGEFS_VFS_OP_FEATURES`.
