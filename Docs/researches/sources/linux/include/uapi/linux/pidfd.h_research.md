# Research: sources/linux/include/uapi/linux/pidfd.h

## Purpose
Defines the pidfd userspace ABI for querying task identity and namespace file descriptors through the pidfs ioctl interface.

## Important APIs/Data Structures
`struct pidfd_info` is the central extensible payload, with published size constants `PIDFD_INFO_SIZE_VER0` through `PIDFD_INFO_SIZE_VER3`, namespace getter ioctls, and `PIDFD_GET_INFO` for task metadata. The fields cover pid/tgid/ppid, uid/gid, signal state, exit status, coredump status, and stack start.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 11 ioctl-style command encodings. Representative structs: `pidfd_info`. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_PIDFD_H`, `PIDFD_NONBLOCK`, `PIDFD_THREAD`, `PIDFD_STALE`, `PIDFD_AUTOKILL`, `PIDFD_SIGNAL_THREAD`, `PIDFD_SIGNAL_THREAD_GROUP`, `PIDFD_SIGNAL_PROCESS_GROUP`, `PIDFD_INFO_PID`, `PIDFD_INFO_CREDS`, `PIDFD_INFO_CGROUPID`, `PIDFD_INFO_EXIT`, `PIDFD_INFO_COREDUMP`, `PIDFD_INFO_SUPPORTED_MASK`, `PIDFD_INFO_COREDUMP_SIGNAL`, `PIDFD_INFO_COREDUMP_CODE`.

## Control Flow
Userspace opens or receives a pidfd, prepares a `pidfd_info` with a versioned size, and calls `PIDFD_GET_INFO`; the kernel fills fields that fit the requested size. Namespace ioctls return file descriptors for the referenced task namespaces.

## Dependencies
Depends on `linux/types.h`, `linux/ioctl.h`, and stable pidfs ioctl numbering. Direct includes: `linux/types.h`, `linux/fcntl.h`, `linux/ioctl.h`, `linux/sched.h`. Include guard: `_UAPI_LINUX_PIDFD_H`. Representative ioctl commands: `PIDFD_GET_CGROUP_NAMESPACE`, `PIDFD_GET_IPC_NAMESPACE`, `PIDFD_GET_MNT_NAMESPACE`, `PIDFD_GET_NET_NAMESPACE`, `PIDFD_GET_PID_NAMESPACE`, `PIDFD_GET_PID_FOR_CHILDREN_NAMESPACE`, `PIDFD_GET_TIME_NAMESPACE`, `PIDFD_GET_TIME_FOR_CHILDREN_NAMESPACE`, `PIDFD_GET_USER_NAMESPACE`, `PIDFD_GET_UTS_NAMESPACE`, `PIDFD_GET_INFO`.

## Integration Points
Used by process supervisors, namespace inspection tools, checkpoint/restore code, and pidfd-aware runtimes that avoid `/proc` races.

## Risks
The ABI is size-versioned; changing field order, reusing ioctl numbers, or mishandling partially sized payloads would break mixed old/new userspace. Information can become stale between ioctl completion and use, as the header notes.

## Test/Build Signals
Build signals include UAPI header install checks and userspace compile tests. Runtime signals include pidfd namespace ioctl coverage, `PIDFD_GET_INFO` with every published size constant, and lifecycle races around exited or coredumping tasks.
