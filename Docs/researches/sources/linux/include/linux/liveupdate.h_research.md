# Research: sources/linux/include/linux/liveupdate.h

## Purpose
Declares the live update orchestrator interface for preserving and retrieving file-backed kernel state across a kernel transition. It also models global file-lifecycle-bound shared objects.

## Important APIs/Data Structures
`struct liveupdate_file_op_args` bundles callback context. `struct liveupdate_file_ops` defines `can_preserve`, `preserve`, `unpreserve`, `freeze`, `unfreeze`, `retrieve`, `can_finish`, `finish`, and `get_id`. `struct liveupdate_file_handler` registers file-type support. `struct liveupdate_flb_ops`, `struct luo_flb_private_state`, `struct luo_flb_private`, and `struct liveupdate_flb` define shared object lifecycle state. Public APIs register/unregister file handlers and FLBs, query incoming/outgoing FLB objects, and signal reboot.

## Control Flow
Outgoing flow preserves file state, optionally freezes it, and enters reboot. Incoming flow retrieves files/shared objects, checks whether all can finish, and runs final cleanup. FLB callbacks fire on first/last dependent file transitions.

## Dependencies
Includes bug/compiler helpers, KHO LUO ABI, list, mutex, rwsem, kernel types, and UAPI liveupdate definitions. Uses private list members and module ownership fields.

## Integration Points
File-type modules register handlers. Shared kernel subsystems register FLBs against handlers. The orchestrator coordinates with kexec/reboot and preserved UAPI handles.

## Risks
Callback ordering and error unwinding are central: private data allocated by `preserve` must be freed by `unpreserve`, and serialized `u64` handles must remain valid across kernels. FLB reference counts and incoming/outgoing state must not be mixed.

## Test/Build Signals
With `CONFIG_LIVEUPDATE`, registration and transition tests should exercise preserve, freeze, retrieve, can-finish, and finish paths. Without it, stubs return `false`, `0`, or `-EOPNOTSUPP` as documented.
