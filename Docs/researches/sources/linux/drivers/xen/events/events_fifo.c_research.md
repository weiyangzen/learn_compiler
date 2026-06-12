# Research: sources/linux/drivers/xen/events/events_fifo.c

## Purpose
This file implements the FIFO-based Xen event-channel ABI behind the common `evtchn_ops` interface. It manages per-vCPU FIFO control blocks, event array pages, pending/masked bits, priority queues, and resume/hotplug reinitialization.

## Important APIs and Data Structures
`struct evtchn_fifo_queue` stores per-priority local queue heads. Per-CPU `cpu_control_block` points to Xen-visible `struct evtchn_fifo_control_block`, and global `event_array` holds pages of FIFO event words. The exported entry is `xen_evtchn_fifo_init()`, which installs `evtchn_ops_fifo`. Internal operations include `evtchn_fifo_setup()`, `evtchn_fifo_mask()`, `evtchn_fifo_unmask()`, `evtchn_fifo_handle_events()`, and per-CPU init/deinit callbacks.

## Control Flow
Initialization allocates and registers a control block for the boot CPU with `EVTCHNOP_init_control`, then assigns `evtchn_ops`. When a port is set up, `evtchn_fifo_setup()` expands the shared event array up to the page containing that port using `EVTCHNOP_expand_array`. Event delivery reads and clears the control block ready word, consumes linked event words by priority, clears the link bit, and passes unmasked pending ports to `handle_irq_for_port()`.

## Dependencies
The file depends on Xen FIFO event-channel ABI structures and hypercalls, per-CPU storage, synchronized bit operations, Xen page/GFN helpers, and the common event core in `events_base.c`.

## Integration Points
`events_base.c` calls this implementation through `xen_evtchn_fifo_init()` and the `evtchn_ops` vtable. Its `handle_events` callback feeds the common IRQ dispatcher, while its `setup`, `mask`, `unmask`, and pending-bit callbacks are used by all higher-level event-channel bindings.

## Risks
Event words must be accessed with the required alignment and barriers, especially on 64-bit systems where the bit position depends on word alignment. Failure to expand the first event-array page is fatal. Offline CPU control blocks are freed during resume, so hotplug and resume ordering must avoid use-after-free. The source text in this subset also shows an extra brace around `clear_linked()`, which is a build-risk signal if present in the actual compiled file.

## Test and Build Signals
Build signals require Xen FIFO event-channel definitions and `CONFIG_XEN`. Runtime signals include the boot log message `Using FIFO-based ABI`, successful event delivery under FIFO mode, fallback to the 2-level ABI when initialization fails, correct event handling after suspend/resume, and no warnings about dropped pending events during CPU deinit.
