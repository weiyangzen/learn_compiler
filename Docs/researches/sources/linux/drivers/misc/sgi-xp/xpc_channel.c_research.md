# Research: sources/linux/drivers/misc/sgi-xp/xpc_channel.c

## Purpose

This file implements the common XPC channel state machine and message send/receive initiation. It connects registered XP channels to active partitions, processes remote open/close/message control flags, manages disconnect sequencing, and delivers payload callbacks through channel kthreads.

## Important APIs/Data Structures

- `xpc_process_connect()` and `xpc_process_disconnect()` advance per-channel open/close protocol state.
- `xpc_process_openclose_chctl_flags()` decodes remote channel-control flags and updates `struct xpc_channel`.
- `xpc_connect_channel()` initiates a local open using `xpc_registrations[]`.
- `xpc_process_sent_chctl_flags()` scans all channels for a partition and dispatches open/close/message work.
- Public cross-file entry points include `xpc_initiate_connect()`, `xpc_initiate_disconnect()`, `xpc_initiate_send()`, `xpc_initiate_send_notify()`, `xpc_initiate_received()`, `xpc_deliver_payload()`, and `xpc_partition_going_down()`.

## Control Flow

For connection setup, local registration triggers channel-manager wakeups, `xpc_connect_channel()` copies registration parameters into the channel, sends an open request, and `xpc_process_connect()` completes setup once both local and remote open request/reply/complete bits are seen. Message-related chctl flags are delegated to `xpc_arch_ops.process_msg_chctl_flags()`, which may activate kthreads.

Disconnect starts with `xpc_disconnect_channel()`, which records a reason, clears open/connected bits, sends a close request, wakes idle kthreads and allocation waiters, and eventually lets `xpc_process_disconnect()` tear down queues once kthreads/references drain and the remote close handshake or partition disengagement completes.

Send paths take a partition reference, delegate payload transfer to `xpc_arch_ops.send_payload()`, and release the reference. Delivery gets a payload from arch code, takes a message queue reference, invokes the registered callback with `xpMsgReceived`, and relies on `xpc_initiate_received()` to acknowledge and drop the reference.

## Dependencies

The file depends on `xpc.h` for channel/partition structures, flags, reference helpers, arch operations, and XP registration state. It relies heavily on spinlocks, atomics, completions, wait queues, and kthread helpers implemented in `xpc_main.c`.

## Integration Points

XP calls `xpc_initiate_connect()` and `xpc_initiate_disconnect()` through `xpc_interface`. `xpc_main.c` channel managers call `xpc_process_sent_chctl_flags()` and create kthreads that call `xpc_deliver_payload()`. UV-specific code provides all message queue and chctl transport operations through `xpc_arch_ops`.

## Risks

Channel flags encode a complex distributed state machine; delayed chctl handling around `XPC_C_WDISCONNECT` is necessary to avoid racing unregister waiters. Some callouts occur while holding channel locks only when the callback is documented as nonblocking, so blocking there can deadlock. Reference and kthread counters must reach zero before queue teardown; missed dereferences can stall disconnect, while premature teardown risks payload use-after-free.

## Test/Build Signals

Build signals include complete `xpc_arch_ops` function coverage and matching XP registration symbols. Runtime signals include `xpConnected`, `xpMsgReceived`, `xpDisconnecting`, and `xpDisconnected` callbacks, successful open/close logs, waiters released from `xpc_disconnect_wait()`, and send paths returning architecture-level errors such as `xpTimeout`, `xpNoWait`, or disconnect reasons.
