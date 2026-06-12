# Research: sources/linux/fs/smb/smbdirect/main.c

## Purpose
Provides module-level initialization and teardown for the SMB Direct subsystem. It creates the workqueues used by all sockets, initializes RDMA device tracking, and destroys those resources on module exit.

## Important APIs/data structures
- `struct smbdirect_module_state smbdirect_globals` is the global subsystem state.
- `smbdirect_module_init()` is registered with `module_init()`.
- `smbdirect_module_exit()` is registered with `module_exit()`.
- Workqueues created here are `accept`, `connect`, `idle`, `refill`, `immediate`, and `cleanup`.

## Control flow
Module init locks the global mutex, allocates each workqueue with appropriate flags, then calls `smbdirect_devices_init()`. On any allocation or device-init failure, it unwinds already created workqueues in reverse order and logs a critical failure. On success it unlocks and logs that the subsystem loaded.

Module exit locks the same mutex, calls `smbdirect_devices_exit()`, destroys all workqueues, unlocks, and logs unload completion.

## Dependencies
The file depends on `internal.h` for global state and device init/exit prototypes, and `<linux/module.h>` for module metadata and init/exit macros. It uses kernel workqueue allocation flags including `WQ_SYSFS`, `WQ_PERCPU`, `WQ_POWER_EFFICIENT`, `WQ_HIGHPRI`, and `WQ_MEM_RECLAIM`.

## Integration points
`socket.h` initializes each new socket's workqueue pointers from `smbdirect_globals`. `devices.c` uses the same global state for the RDMA device list. All asynchronous accept, connect, idle, refill, immediate send, and cleanup operations depend on these queues existing for the module lifetime.

## Risks
Workqueue allocation order and unwind order must stay consistent or init failure can leak queues. The cleanup queue uses `WQ_MEM_RECLAIM`, which matters because socket destruction may need progress under memory pressure. Module exit assumes no active users remain; external module reference management must prevent destroying queues while sockets still schedule work.

## Test/build signals
Build signals include module metadata, init/exit registration, and workqueue flag availability. Runtime validation should cover successful load/unload, forced allocation failure paths if fault injection is available, device init failure unwinding, and no workqueue use after module teardown.
