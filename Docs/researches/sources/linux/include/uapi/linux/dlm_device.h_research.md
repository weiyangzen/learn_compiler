# Research: sources/linux/include/uapi/linux/dlm_device.h

## Purpose
This header defines the DLM character-device userspace interface used mainly by DLM libraries.

## Important APIs/Data Structures
The device ABI version is `6.0.2`, and user LVB length is 32 bytes. `struct dlm_lock_params` carries lock mode, name length, flags, lock IDs, transaction ID, timeout, userspace AST/BAST pointers, LKSB pointer, LVB, and variable lock name. `struct dlm_lspace_params`, `struct dlm_purge_params`, and `struct dlm_write_request` model create/remove/purge/lock writes. `struct dlm_lock_result` is read back with callback pointers, LKSB data, BAST mode, and optional LVB offset.

## Control Flow
Userspace writes versioned requests to the DLM device with commands such as lock, unlock, query, create/remove lockspace, purge, and deadlock. The device later returns result records that user libraries dispatch to AST or BAST callbacks.

## Dependencies
The header depends on `linux/dlm.h`, Linux fixed-width types, and `__user` pointer annotations.

## Integration Points
It integrates `/dev/dlm-control` or related DLM device nodes, DLM userspace libraries, clustered filesystems, and distributed lock recovery workflows.

## Risks
The ABI contains userspace callback pointers and flexible arrays, so 32-bit/64-bit compatibility and length validation are critical. Version arrays must be checked, and persistent lock state can outlive processes depending on flags.

## Test/Build Signals
Build signals include DLM libraries compiling against versioned structs. Runtime signals include matching device version, successful lockspace create/remove, lock/unlock result reads, LVB offset handling, and callback dispatch under contention.
