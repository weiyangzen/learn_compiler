# Research: sources/linux/drivers/bus/mhi/host/main.c

## Purpose
`main.c` is the MHI host datapath and interrupt engine. It wraps controller-specific register accessors, manages ring pointer math, creates/removes channel devices, handles BHI/event interrupts, parses control and data events, queues transfer descriptors, sends channel commands, and prepares or tears down channels for client data transfer.

## Important APIs/Data Structures
- Register and doorbell helpers: `mhi_read_reg()`, `mhi_read_reg_field()`, `mhi_poll_reg_field()`, `mhi_write_reg()`, `mhi_write_reg_field()`, `mhi_write_db()`, `mhi_ring_er_db()`, `mhi_ring_cmd_db()`, and `mhi_ring_chan_db()`.
- Device/ring lifecycle helpers: `mhi_create_devices()`, `mhi_destroy_device()`, `mhi_reset_chan()`, `mhi_mark_stale_events()`, and `mhi_reset_data_chan()`.
- IRQ and event processing entry points: `mhi_irq_handler()`, `mhi_intvec_handler()`, `mhi_intvec_threaded_handler()`, `mhi_ev_task()`, `mhi_ctrl_ev_task()`, `mhi_process_ctrl_ev_ring()`, and `mhi_process_data_event_ring()`.
- Client-facing transfer APIs: `mhi_queue_skb()`, `mhi_queue_buf()`, `mhi_queue_is_full()`, `mhi_prepare_for_transfer()`, `mhi_unprepare_from_transfer()`, `mhi_get_free_desc_count()`, and `mhi_get_channel_doorbell_offset()`.
- Internal ring bookkeeping uses `struct mhi_ring`, `struct mhi_buf_info`, and helper routines like `mhi_add_ring_element()`, `mhi_del_ring_element()`, and `is_valid_ring_ptr()`.

## Control Flow
- Controller-specific glue provides raw `read_reg`/`write_reg` callbacks; this file wraps them and offers polling and masked-field helpers used by PM and setup paths.
- MSI/event IRQs land in `mhi_irq_handler()`, which validates the event ring read pointer and either notifies client-managed rings or schedules the event-ring tasklet.
- Control tasklets run `mhi_process_ctrl_ev_ring()`, which interprets bandwidth requests, state changes (`M0`/`M1`/`M3`/`SYS_ERR`), command completions, execution-environment changes, and control TX events, often queueing PM transitions in `pm.c`.
- Data tasklets run `mhi_process_data_event_ring()`, which consumes TX/resource events, unmaps DMA buffers, updates transfer rings, decrements runtime/packet references, and calls client transfer callbacks.
- Client submission goes through `mhi_queue()`: verify PM state and ring capacity, build a TRE with `mhi_gen_tre()`, take runtime and wake references, optionally increment `pending_pkts`, and ring the channel doorbell if register access is valid.
- Channel start/stop/reset sequencing is handled by `mhi_update_channel_state()`, which wakes the device, submits a command on the primary command ring, waits for a completion event, and updates `mhi_chan->ch_state`.

## Dependencies
- Depends on `internal.h` for all private state definitions and on `trace.h` for tracepoints around TRE generation, event parsing, PM transitions, and channel commands.
- Uses Linux DMA APIs, tasklets, IRQ threading, completions, wait queues, the device model, and sk_buff support.
- Heavily collaborates with `pm.c`: this file reports EE/state changes and datapath activity, while PM code decides when register/doorbell access is legal.

## Integration Points
- MHI client drivers consume the exported queue/prepare APIs here after their `mhi_driver` probe succeeds in `init.c`.
- Controller glue such as `pci_generic.c` inherits this datapath automatically by filling `struct mhi_controller` callbacks and channel/event config tables.
- Tracepoints defined in `trace.h` expose the live TRE/event/control-flow state for ftrace/perf diagnostics.

## Risks
- Ring pointer correctness is critical. Invalid device-supplied event pointers or mismatched local/device RP/WP updates can corrupt descriptor state or trigger false completions.
- DMA and power references are coupled: TX completions balance `pending_pkts` and `runtime_put()`, so missed completions or error-path gaps can keep the controller artificially awake or underflow counters.
- Event processing mixes lock types (`pm_lock`, channel rwlocks, event spinlocks) and callbacks into client drivers; ordering bugs can deadlock or race with channel teardown.

## Test/Build Signals
- Useful runtime signals include `trace_mhi_*` events, successful command completion events for channel start/reset, and correct client callbacks for transfer completion or `MHI_CB_PENDING_DATA`.
- Build coverage should exercise exported symbol linkage for queueing and transfer helpers, plus `CONFIG_TRACEPOINTS` paths through `trace.h`.
- Negative-path tests are especially valuable: malformed event pointers, ring-full queue attempts, suspend/error-state queue attempts, and reset paths that should convert pending TX buffers into `-ENOTCONN` callbacks.
