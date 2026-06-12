# Research: sources/linux/sound/core/seq/seq_clientmgr.c

Purpose

This file implements the ALSA sequencer client manager: `/dev/snd/seq` file operations, user and kernel client lifecycle, event read/write/dispatch, subscription routing, queue and port ioctls, UMP info ioctls, proc client reporting, and kernel-client helper exports.

Important APIs/Data Structures

- Global client table state includes `clienttab`, `clienttablock`, `clients_lock`, `register_mutex`, and `client_usage`.
- Public/exported APIs include `snd_seq_client_use_ptr`, `snd_seq_dispatch_event`, `snd_seq_client_notify_subscription`, `snd_seq_set_queue_tempo`, `snd_seq_create_kernel_client`, `snd_seq_delete_kernel_client`, `snd_seq_kernel_client_enqueue`, `snd_seq_kernel_client_dispatch`, `snd_seq_kernel_client_ctl`, `snd_seq_kernel_client_ioctl`, `snd_seq_kernel_client_write_poll`, `snd_seq_kernel_client_get`, and `snd_seq_kernel_client_put`.
- `snd_seq_f_ops` exposes user open/release/read/write/poll/ioctl/compat ioctl.
- `ioctl_handler` table maps sequencer ioctl commands to typed handlers.

Control Flow

User open allocates a dynamic client with input/output permissions and FIFO/pool state; release removes ports, queues, subscriptions, FIFO, and table entries. Writes validate event type/length, allocate cells from the client pool, optionally convert UMP/legacy formats, and enqueue or dispatch events. Dispatch resolves direct, queued, broadcast, and subscription destinations, checks permissions, updates timestamps, and places events into destination FIFOs or callbacks. Reads pull event cells from the user FIFO and copy events to userspace. Ioctls manage clients, ports, queues, pools, subscriptions, running mode, and UMP metadata. Kernel-client APIs wrap the same control and event machinery for in-kernel clients such as OSS sequencer emulation.

Dependencies

It depends on ALSA core/minors, sequencer kernel ABI, UMP support, memory pools, queues, timers, info, system client, ports, optional UMP conversion, compat handling, and Linux kmod for autoloading system clients.

Integration Points

`seq.c` initializes and shuts down this manager. `seq_fifo.c` buffers user-client input events. OSS sequencer code uses kernel-client create/delete/enqueue/dispatch/ioctl/write-poll helpers. Proc info functions in this file are registered by `seq_info.c`. Other kernel sequencer clients use the exported APIs.

Risks

This is a high-concurrency hub: client table references, use locks, port locks, pool allocation, FIFO operations, and module autoload all interact. Event validation must prevent malformed variable-length events from corrupting pools. Permission and subscription checks are security-sensitive. UMP conversion must preserve group filters and protocol compatibility.

Test/Build Signals

Build with compat, procfs, and UMP options. Runtime tests should cover `/dev/snd/seq` open/read/write/poll, client/port/queue ioctls, subscriptions, broadcast/direct delivery, kernel clients, queue tempo changes, UMP info, and module autoload aliases.
