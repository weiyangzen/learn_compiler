# Research: sources/linux/fs/smb/smbdirect/internal.h

## Purpose
Defines the private interface for the SMB Direct subsystem. It centralizes the module-global state, RDMA device tracking structure, cleanup macros, and cross-file function prototypes used by the implementation files in this directory.

## Important APIs/data structures
- `struct smbdirect_module_state` holds the subsystem mutex, six workqueues, and the global RDMA device list with an `rwlock_t`.
- `extern struct smbdirect_module_state smbdirect_globals` is the shared instance defined in `main.c`.
- `struct smbdirect_device` wraps a tracked `ib_device` and cached device name.
- Cleanup macros `smbdirect_socket_schedule_cleanup()`, `_lvl()`, and `_status()` preserve caller function/line and optional forced status while calling `__smbdirect_socket_schedule_cleanup()`.
- Prototypes cover socket initialization/destruction, credit waiting, connection setup/teardown, send/receive posting, MR list management, accept negotiation, and device init/exit.

## Control flow
This header does not execute control flow directly, but it wires the subsystem's private call graph. Including `linux/smbdirect.h`, `pdu.h`, and then `socket.h` makes public parameters, wire PDUs, and private socket state visible to all SMB Direct implementation files. The cleanup macros are control-flow relevant because they standardize how errors transition sockets into cleanup work.

## Dependencies
The header depends on the public SMB Direct declarations in `<linux/smbdirect.h>`, private PDU layouts in `pdu.h`, mutex support, and `socket.h`. It also expects RDMA/IB types to be available through included public headers.

## Integration points
Every `.c` file in the SMB Direct directory includes this header. `main.c` owns `smbdirect_globals`; `devices.c` initializes its device list; `socket.c` consumes workqueue pointers and cleanup prototypes; `accept.c`, `connect.c`, `connection.c`, and `mr.c` share internal helpers through this header.

## Risks
Because this header exposes private state across all implementation files, changes to prototypes or `struct smbdirect_module_state` have wide rebuild impact. The cleanup macros evaluate socket and error arguments in a controlled way but rely on a stack local for forced status; callers must not store that pointer. Include ordering matters because `socket.h` uses `smbdirect_globals`.

## Test/build signals
Build signals are full-directory compilation and absence of prototype drift between declarations here and definitions in source files. Static analysis should pay special attention to cleanup macro call sites and cross-file ownership of socket lifecycle, receive buffers, MR objects, and workqueues.
