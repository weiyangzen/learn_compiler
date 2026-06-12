# Research: sources/linux/include/linux/fprobe.h

## Purpose
This header declares fprobe, a lightweight ftrace-based probing wrapper for function entry and exit callbacks. It lets instrumentation users register callbacks by filter, address list, or symbol list.

## Important APIs/Data Structures
- `fprobe_entry_cb` and `fprobe_exit_cb` define entry and return callbacks with probed IPs, return IP, ftrace registers, and per-entry data.
- `struct fprobe_hlist_node` and `struct fprobe_hlist` maintain address-based reverse lookup through rhashtable/RCU-backed storage.
- `struct fprobe` stores missed-event count, flags, entry-data size, callbacks, and hlist array.
- Flags include `FPROBE_FL_DISABLED` and `FPROBE_FL_KPROBE_SHARED`.
- Registration APIs cover filter strings, explicit IP arrays, symbol arrays, synchronous unregister, async unregister, registration status, and filter IP counting.
- Inline helpers enable/disable probes and test flags.
- `MAX_FPROBE_DATA_SIZE` caps entry private data at fifteen machine words.

## Control Flow
A user initializes `struct fprobe`, sets callbacks and optional flags/data size, registers target functions, receives entry/exit callbacks through ftrace, and later disables or unregisters the probe. Soft-disable changes only the flag; it does not remove ftrace hooks.

## Dependencies
The header depends on compiler annotations, ftrace register types, RCU, refcounts, rhashtable, and slab allocation.

## Integration Points
It integrates dynamic tracing users and kprobe-shared handlers with ftrace infrastructure.

## Risks
Callbacks run in sensitive tracing contexts and must obey ftrace constraints. Async unregister requires careful lifetime handling. Disabled builds return `-EOPNOTSUPP`, so users must treat fprobe as optional. Entry data size must not exceed the declared maximum.

## Test/Build Signals
Build with and without `CONFIG_FPROBE`. Runtime tests should register by filter/IP/symbol, verify callbacks and `nmissed`, toggle soft-disable, check shared-with-kprobes flag behavior, and ensure unregister/async unregister prevents later callbacks.
