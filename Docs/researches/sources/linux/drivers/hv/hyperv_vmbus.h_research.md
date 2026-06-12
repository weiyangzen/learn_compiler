# Research: sources/linux/drivers/hv/hyperv_vmbus.h

## Purpose
This header centralizes private VMBus and Hyper-V channel definitions used by the Hyper-V Linux driver stack. It defines SynIC monitor/message structures, per-CPU Hyper-V context, VMBus connection state, channel message dispatch metadata, and helper prototypes for ring buffers, device registration, connection management, utility services, debugging, and sysfs ring exposure.

## Important APIs/Data Structures
- `struct hv_monitor_page`, `union hv_monitor_trigger_group`, `struct hv_monitor_parameter`, and `union hv_monitor_trigger_state` describe the monitored notification page layout and notification metadata.
- `struct hv_input_post_message` describes the payload used by `hv_post_message()`/VMBus posting paths.
- `struct hv_per_cpu_context` holds SynIC message/event pages for hypervisor and paravisor communication plus per-CPU message tasklet state.
- `struct hv_context` stores the guest ID, per-CPU Hyper-V context, and NUMA CPU allocation masks.
- `struct vmbus_connection` tracks connection state, interrupt pages, monitor pages, channel lists, workqueues, suspend/unload completions, and channel indexing by relid.
- `struct vmbus_channel_message_table_entry` binds VMBus message types to blocking/nonblocking handlers and minimum payload lengths.
- Inline helpers include `vmbus_send_interrupt()`, `vmbus_signal_eom()`, `hv_poll_channel()`, CPU allocation helpers, and optional testing stubs.

## Control Flow
The header itself does not implement a full runtime flow, but it defines the state machine and call surfaces used by VMBus runtime code. A VMBus connection transitions through `DISCONNECTED`, `CONNECTING`, `CONNECTED`, and `DISCONNECTING`; messages are received on SynIC message pages, dispatched via `channel_message_table`, and acknowledged with `vmbus_signal_eom()` when built with `CONFIG_HYPERV_VMBUS`. Channel interrupt delivery is represented by setting bits in `vmbus_connection.send_int_page`.

## Dependencies
The file depends on Linux list/bitops/atomic/interrupt primitives, architecture Hyper-V support from `asm/mshyperv.h`, public Hyper-V definitions from `linux/hyperv.h`, HVDK protocol definitions from `hyperv/hvhdk.h`, and local tracing definitions from `hv_trace.h`.

## Integration Points
It exposes prototypes for SynIC lifecycle (`hv_synic_alloc()`, `hv_synic_init()`, cleanup), VMBus connection (`vmbus_connect()`, `vmbus_disconnect()`), ring buffers, child device creation/registration, utility services such as KVP and VSS, debugfs/testing hooks, and ring-buffer sysfs integration. The MSHV SynIC code in the listed subset uses related Hyper-V SynIC conventions but has its own `struct hv_synic_pages` in `mshv_root.h`.

## Risks
The data structures mirror hypervisor ABI layouts, so field size, alignment, and bit semantics are high risk. `vmbus_signal_eom()` relies on message-type compare/exchange ordering and pending-message semantics. CPU allocation helpers assume `vmbus_connection.channel_mutex` is held. Confidential-VM paths choose between normal and paravisor SynIC register writes, so misuse can break CoCo guests.

## Test/Build Signals
Build coverage is gated by `CONFIG_HYPERV_VMBUS` and `CONFIG_HYPERV_TESTING` for selected helpers. Compile-time validation comes from structure consumers and from static inline type checking. Runtime signals include successful VMBus connection negotiation, channel offer delivery, working ring-buffer sysfs creation, and lack of missed EOM/message-pending events.
