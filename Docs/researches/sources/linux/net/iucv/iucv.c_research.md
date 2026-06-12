# Research: sources/linux/net/iucv/iucv.c

## Purpose
Provides the low-level S/390 z/VM IUCV infrastructure: bus/root device support, CP B2F0 command wrappers, per-CPU interrupt buffers, handler registration, path lifecycle APIs, message send/receive APIs, interrupt dispatch, CPU hotplug integration, reboot cleanup, and exported `iucv_if`.

## Important APIs/Data Structures
- `iucv_bus`, `iucv_root`, and `iucv_alloc_device()` expose a small IUCV device model.
- `union iucv_param` and packed command structures map CP IUCV parameter blocks for control, data, purge, and mask commands.
- `iucv_param`, `iucv_param_irq`, and `iucv_irq_data` are per-CPU DMA-capable command/interrupt buffers.
- `iucv_handler_list` and `iucv_path_table` map registered handlers and active path IDs.
- Exported APIs include `iucv_register()`, `iucv_unregister()`, path accept/connect/quiesce/resume/sever, message purge/receive/reject/reply/send/send2way, `iucv_bus`, `iucv_alloc_device()`, and `iucv_if`.
- `iucv_task_queue`/`iucv_work_queue`, `iucv_tasklet`, and `iucv_work` defer interrupt processing.

## Control Flow
`iucv_init()` verifies the machine is z/VM, enables the control-register IUCV bit, queries maximum path IDs, registers the external interrupt, creates the root device, installs CPU hotplug callbacks, registers a reboot notifier, converts static error messages to EBCDIC, registers the bus, and publishes `iucv_if` bus/root pointers. The first handler registration enables IUCV by allocating the path table and declaring per-CPU buffers; the last unregister retrieves buffers and frees the table. CPU hotplug allocates/frees DMA-capable buffers and prevents offlining the last IUCV-capable CPU while active.

Path APIs build CP parameter blocks, call `iucv_call_b2f0()`, update path table/list state, and translate unavailable-buffer conditions to errors. Message APIs handle direct buffers, buffer lists, parameter-list data, replies, rejects, purge auditing, and send tags. External interrupts copy the per-CPU interrupt buffer into a work item, route path-pending interrupts to workqueue context and other events to tasklet context, then dispatch to handler callbacks under `iucv_table_lock`.

## Dependencies
Depends on S/390 z/VM machine support, external interrupt registration, CPU hotplug, DMA32/low-memory allocation, EBCDIC conversion, CP B2F0 instruction calls, Linux device/bus infrastructure, reboot notifier, tasklets, workqueues, spinlocks, and exported IUCV header types.

## Integration Points
AF_IUCV and other IUCV users register `struct iucv_handler` instances and call the exported path/message APIs. `iucv_if` provides a function-table interface for socket code. The bus allows IUCV-related devices to be allocated and attached under the IUCV root.

## Risks
This file is concurrency-heavy: path IDs can be reused immediately, so stale queued interrupts are explicitly cleaned before connect/pending delivery. Interrupt processing, path sever, connect, handler unregister, and reboot cleanup all serialize through table and queue locks. Per-CPU DMA buffers and interrupt masks must stay aligned with CPU hotplug state. The local snapshot contains duplicated declarations such as `struct iucv_cmd_db {`, `static int iucv_cpu_prepare(...)`, and duplicate `ippathid` in `struct iucv_path_complete`, which are serious build risks in this source state.

## Test/Build Signals
Build signals are S390 with `CONFIG_IUCV`. Runtime signals include successful `subsys_initcall` on z/VM, handler register/unregister, CPU hotplug with IUCV active, path connect/accept/sever, message send/receive/reply/reject/purge, external interrupt delivery for all supported event types, reboot cleanup, and module exit without queued work leaks.
