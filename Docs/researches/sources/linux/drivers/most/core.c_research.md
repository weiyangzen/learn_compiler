# Research: sources/linux/drivers/most/core.c

## Purpose

`core.c` implements the central MOST bus, interface/channel device model, component registry, channel configuration APIs, link management, MBO buffer pool management, HDM enqueue threading, and exported data-path operations used by MOST components and hardware driver modules.

## Important APIs/Data Structures

- `struct most_channel` represents one channel device. It owns configuration, FIFO lists, pipe links to up to two components, reference counts, MBO allocation counters, enqueue-thread state, locks, waitqueue, cleanup completion, and interface/channel IDs.
- `struct pipe` tracks a component linked to a channel, its open refs, and its share of available buffers.
- `struct interface_private` stores a generated interface ID, name, channel pointer array, and channel list.
- `comp_list` stores registered `struct most_component` instances; `mdev_id` allocates interface IDs.
- Exported APIs include configuration setters, `most_add_link()`, `most_remove_link()`, `most_register_component()`, `most_deregister_component()`, `most_register_interface()`, `most_deregister_interface()`, `most_start_channel()`, `most_stop_channel()`, `most_get_mbo()`, `most_put_mbo()`, `most_submit_mbo()`, `channel_has_mbo()`, `most_stop_enqueue()`, and `most_resume_enqueue()`.
- Sysfs attributes expose interface description/type, channel capabilities, current channel config, starvation state, and driver-level links/components lists.

## Control Flow

- `most_init()` initializes component list and IDA, registers the `most` bus and `most_core` driver, then initializes configfs support.
- Hardware modules call `most_register_interface()`. The core validates callbacks, allocates private state, registers the interface device, allocates/registers child channel devices, initializes each channel, and notifies configfs to replay matching links.
- Component modules call `most_register_component()`, then configfs or other callers link channels through `most_add_link()`, which finds a channel and component and invokes the component's `probe_channel()`.
- Channel configuration calls from configfs locate the channel by interface/device name and mutate `c->cfg`.
- `most_start_channel()` is called by components when a linked channel is opened/activated. It configures the HDM, allocates MBOs, starts the enqueue kthread, initializes pipe buffer shares, and increments per-component refs.
- RX MBOs are submitted through the enqueue thread to the HDM. On read completion, `most_read_completion()` passes MBOs to linked components' `rx_completion()` callbacks or returns them to the HDM. TX completion recycles MBOs and notifies components via `tx_completion()`.
- Components obtain free TX buffers with `most_get_mbo()`, submit them with `most_submit_mbo()`, and return RX buffers with `most_put_mbo()`.
- `most_stop_channel()` decrements refs, stops the enqueue thread when the last user leaves, poisons the channel, flushes FIFOs, waits for MBO cleanup, and releases the HDM module reference.
- Interface/component deregistration disconnects linked channels, clears pipe pointers, unregisters devices, frees private state, and releases IDs.

## Dependencies

- Kernel bus/device/sysfs, module, list, mutex, spinlock, waitqueue, completion, kthread, IDA, DMA mapping, poll, and allocation APIs.
- Shared MOST public interfaces and types from `<linux/most.h>`.
- Configfs support is initialized through the local `configfs_init()` function from `configfs.c`.
- Hardware interface callbacks must provide `enqueue`, `configure`, and `poison_channel`; optional DMA alloc/free callbacks are used for coherent MBO buffers.

## Integration Points

- Registers the `most` bus and a `most_core` driver with driver attributes for current links and components.
- Exports symbols consumed by MOST components such as `most_cdev.c` and hardware drivers such as `most_usb.c`.
- Provides configfs-facing functions consumed by `configfs.c`.
- Calls component callbacks (`probe_channel`, `disconnect_channel`, `rx_completion`, `tx_completion`, `cfg_complete`) and hardware callbacks (`configure`, `enqueue`, `poison_channel`, DMA alloc/free).

## Risks

- Channel lifetime spans device model references, component links, kthread state, MBO pools, and async completions; teardown ordering is critical.
- Up to two components can share one channel, with buffer quotas split through `pipe0` and `pipe1`; incorrect ref or quota updates can starve one component.
- `most_stop_channel()` waits for all MBO references to drain after poisoning; leaked MBOs can hang stop.
- The enqueue thread requeues an MBO and exits if `enqueue()` fails, leaving restart behavior dependent on later start/stop handling.
- `match_component()` and config setters traverse global state without an obvious global mutex in this file.

## Test/Build Signals

- Build coverage should verify exported symbols resolve with configfs and component modules.
- Runtime tests should register/deregister dummy interfaces with multiple channels, link/unlink one and two components, start/stop RX and TX channels repeatedly, exercise MBO allocation failure, enqueue failure, starvation reporting, and component deregistration while linked.
- Sysfs tests should verify interface/channel attributes and driver `links`/`components` output.
- The checked local source around channel attribute arrays is syntactically normal; compile testing remains the primary signal because many symbols cross `core.c`, `configfs.c`, and component modules.
