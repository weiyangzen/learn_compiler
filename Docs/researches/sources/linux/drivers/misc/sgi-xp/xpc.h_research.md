# Research: sources/linux/drivers/misc/sgi-xp/xpc.h

## Purpose

This header defines XPC internal protocol structures, partition/channel state, flags, architecture operation hooks, and cross-file prototypes. It is the common contract connecting XPC main, channel, partition, and UV-specific implementations.

## Important APIs/Data Structures

- `struct xpc_rsvd_page` defines the SAL/XPC reserved page header and UV fields for heartbeat and activate GRU message queue descriptors.
- `struct xpc_heartbeat_uv`, `struct xpc_gru_mq_uv`, and activate/notify GRU message structures define UV-specific communication payloads.
- `struct xpc_openclose_args` stores per-channel open/close negotiation fields.
- `struct xpc_channel` stores channel flags, reason, queue sizing, callback, kthread counters, wait queues, references, and UV-specific queue state.
- `struct xpc_partition` stores heartbeat/discovery state, activation state, teardown references, channel arrays, chctl flags, and UV-specific activation state.
- `struct xpc_arch_operations` is the architecture hook table for reserved pages, heartbeat, activation, chctl transport, message queues, engagement, and payload movement.

## Control Flow

XPC common code manipulates `struct xpc_partition` activation states and `struct xpc_channel` connection flags, while platform-specific functions in `xpc_arch_ops` perform hardware transport and state sharing. Channel-control flags drive open, close, and message handling, and helpers such as `xpc_part_ref()` and `xpc_msgqueue_ref()` prevent teardown while kthreads or users are referencing structures.

## Dependencies

The header depends on Linux wait queues, completions, timers, scheduler definitions, and the public XP API in `xp.h`. UV-specific fields depend on GRU message queue semantics but are represented here as generic structures and opaque descriptors.

## Integration Points

`xpc_main.c` owns module lifecycle and initializes `xpc_arch_ops`; `xpc_channel.c` consumes channel flags and message APIs; `xpc_partition.c` handles reserved pages and discovery; `xpc_uv.c` supplies the architecture operations declared here. XP clients interact indirectly through functions exported from `xp.h`.

## Risks

Many flags are protocol state bits shared across local and remote actions; incorrect combinations can cause open/close deadlocks or missed disconnects. Reference helpers rely on `setup_state` transitions to prevent use-after-free during teardown. The reserved page version major must match remotely, so structure/version changes affect cross-partition compatibility. `XPC_PACK_ARGS()` assumes arguments fit in 32-bit halves.

## Test/Build Signals

Build signals include all XPC C files agreeing on structure fields and arch operation prototypes. Runtime signals include successful reserved-page version checks, channel flag progression through open request/reply/complete, correct wakeups from reference drops, and UV arch operations filling every function pointer used by common code.
