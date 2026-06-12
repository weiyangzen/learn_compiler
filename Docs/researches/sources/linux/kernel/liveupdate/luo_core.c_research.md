# Research: sources/linux/kernel/liveupdate/luo_core.c

## Purpose
`luo_core.c` is the Live Update Orchestrator entry point. It handles boot-time enablement, incoming and outgoing LUO FDT setup, final serialization before kexec, and the `/dev/liveupdate` ioctl device for userspace session management.

## Important APIs and Data Structures
`luo_global` stores enablement, incoming/outgoing FDT pointers, and liveupdate generation number. `luo_register_rwlock` protects handler and FLB registration. The misc-device state is `struct luo_device_state`. Public APIs include `liveupdate_enabled()` and `liveupdate_reboot()`.

## Control Flow
Early boot checks KHO, retrieves the LUO subtree if present, validates compatibility and generation number, then initializes incoming sessions and FLBs. Late boot creates an outgoing preserved LUO FDT and registers it as a KHO subtree. `/dev/liveupdate` opens are exclusive; open triggers one-time session deserialization. Ioctls create outgoing sessions or retrieve incoming sessions and return new file descriptors.

## Dependencies
The file depends on KHO, libfdt, miscdevice, fd allocation, user copy helpers, LUO ABI headers, and the local session/FLB/file modules.

## Integration Points
The reboot path calls `luo_session_serialize()` then `luo_flb_serialize()`. Session ioctls delegate to `luo_session_create()` and `luo_session_retrieve()`. KHO supplies incoming subtrees and preserved outgoing FDT memory.

## Risks
Incoming deserialization failure panics through `luo_restore_fail()` because preserved state may be inconsistent. The singleton device model prevents concurrent controllers, but ioctl size validation must remain ABI-compatible. If KHO is disabled, liveupdate is forcibly disabled.

## Test/Build Signals
Build requires `CONFIG_LIVEUPDATE` and KHO. Runtime signals include `liveupdate=` and `kho=` parameters, `/dev/liveupdate`, generation log messages, `-EBUSY` on concurrent opens, and reboot syscall failures if serialization fails.
