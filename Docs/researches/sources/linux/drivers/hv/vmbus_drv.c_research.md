# Research: sources/linux/drivers/hv/vmbus_drv.c

## Purpose

`vmbus_drv.c` implements the core Microsoft Hyper-V VMBus bus driver. It registers the `vmbus` bus type, discovers the root VMBus platform device through ACPI or device tree, initializes Hyper-V/SynIC/VMBus connectivity, dispatches channel messages and events, exposes device and channel sysfs state, registers child VMBus devices and drivers, manages VMBus MMIO ranges, and handles suspend, resume, panic, crash, and kexec integration.

## Important APIs and Data Structures

- `hv_bus` is the `struct bus_type` for VMBus. It provides match, probe, remove, shutdown, uevent, DMA configure, sysfs groups, and PM operations.
- `vmbus_root_device` is the root Linux device used as the parent for VMBus child devices. `hv_get_vmbus_root_device()` and `hv_vmbus_exists()` export this state.
- `struct vmbus_dynid` stores GUIDs added through driver sysfs `new_id` and removed through `remove_id`.
- Device sysfs attributes expose channel ID, state, monitor ID, class/device GUIDs, modalias, NUMA node, monitor metrics, inbound/outbound ring debug info, channel-to-VP mapping, vendor/device IDs, and `driver_override`.
- Channel sysfs attributes expose ring masks, read/write availability, target CPU, pending/latency, interrupt/event counters, ring full counters, monitor ID, subchannel ID, and an optional binary `ring` mmap attribute.
- Exported driver APIs include `__vmbus_driver_register()`, `vmbus_driver_unregister()`, `vmbus_channel_set_cpu()`, `hv_create_ring_sysfs()`, `hv_remove_ring_sysfs()`, `vmbus_device_unregister()`, `vmbus_allocate_mmio()`, and `vmbus_free_mmio()`.
- `vmbus_platform_driver` binds to ACPI IDs `VMBUS`/`VMBus` and OF compatible `microsoft,vmbus`.
- `hyperv_mmio`, `fb_mmio`, and `hyperv_mmio_lock` manage MMIO allocation windows granted by firmware.

## Control Flow

Initialization enters through `hv_acpi_init()` as a `subsys_initcall`. It verifies Hyper-V availability, skips unneeded root-partition cases, registers the platform driver, validates that a VMBus root device was found, sets interrupt configuration, initializes Hyper-V debug support, and calls `vmbus_bus_init()`. The bus init path calls `hv_init()`, registers `hv_bus`, configures the VMBus ISR path or percpu IRQ, caches confidential VMBus state, initializes SynIC state on online CPUs, connects to the host, registers the panic notifier, and requests channel offers.

Platform probing is split by firmware. `vmbus_acpi_add()` walks ACPI `_CRS` resources for the VMBus device and ancestors, collecting usable MMIO windows and IRQ data. `vmbus_device_add()` parses OF ranges and platform IRQ information. Both set `vmbus_root_device`.

Driver binding uses GUID-based matching. `vmbus_match()` routes hvsock offers to hvsock drivers and otherwise consults dynamic IDs, static ID tables, and `driver_override`. `vmbus_probe()` calls the matched `hv_driver` probe callback. `vmbus_remove()`, `vmbus_shutdown()`, and the PM wrappers delegate to corresponding `hv_driver` callbacks.

Message handling begins in `vmbus_isr()`, which either wakes a per-CPU RT thread or calls `__vmbus_isr()` directly. The ISR schedules channel callbacks from event pages through `vmbus_chan_sched()` and schedules or handles messages through `vmbus_message_sched()`. `vmbus_on_msg_dpc()` processes SynIC messages from hypervisor and paravisor message pages. It copies shared messages into private memory, validates message type and payload size, dispatches nonblocking handlers directly, and queues blocking handlers onto workqueues. Offer and rescind messages receive special ordering and workqueue treatment to avoid hangs and synchronize channel lifetime.

Device registration is handled by `vmbus_device_create()` and `vmbus_device_register()`. The latter names the device with its instance GUID, attaches it to `hv_bus`, configures DMA masks, calls `device_register()`, creates the `channels` kset, adds the primary channel kobject, and registers debug state. Unregistering removes the channel kset and unregisters the device; final release processes channel removal under `channel_mutex`.

Suspend and resume are implemented through noirq PM callbacks for hibernation. Suspend blocks new offers, drains VMBus workqueues, forces hvsock channels to be rescinded, waits for subchannel cleanup, invalidates relids, and unloads the VMBus connection. Resume renegotiates the previous protocol version, requests offers again, and reports channels that do not reappear.

Exit unregisters syscore, kexec/crash handlers, disconnects VMBus, removes IRQ handlers, kills message tasklets, removes debug state, frees channels, unregisters the panic notifier and bus, removes CPU hotplug state, frees SynIC resources, and unregisters the platform driver.

## Dependencies

This file depends on Hyper-V architecture hooks, SynIC and stimer helpers, VMBus protocol code, VMBus channel-management helpers, ring-buffer debug APIs, Linux device/bus/driver core, ACPI, OF address parsing, sysfs/kobject APIs, platform drivers, per-CPU interrupts, CPU hotplug, workqueues, tasklets, panic/kexec/crash hooks, syscore operations, DMA configuration, PCI framebuffer discovery, EFI/sysfb, and PM sleep infrastructure.

## Integration Points

- VMBus child drivers integrate through `struct hv_driver` and `__vmbus_driver_register()`.
- Userspace and driver tooling integrate through `/sys/bus/vmbus`, driver `new_id`/`remove_id`, device attributes, channel attributes, and optional ring-buffer mmap sysfs.
- Ring-buffer state comes from `ring_buffer.c` through `hv_ringbuffer_get_debuginfo()` and helpers used by sysfs display functions.
- Channel message handling integrates with `channel_message_table` and VMBus connection workqueues defined outside this file.
- Interrupt delivery integrates with either architecture-provided `HYPERVISOR_CALLBACK_VECTOR`, platform per-CPU IRQs, or PREEMPT_RT per-CPU kernel threads.
- MMIO allocation integrates with ACPI/OF resource discovery and the Linux resource tree via `request_mem_region_exclusive()` and shadow `__request_region()` reservations.
- Power and failure paths integrate with hibernation PM callbacks, panic notifiers, kexec handlers, crash handlers, and syscore suspend/resume of SynIC state.

## Risks

- Message memory is shared with the host. The file copies messages before dispatch, but future direct shared-memory use would reintroduce time-of-check/time-of-use hazards.
- Offer/rescind ordering is complex. The file relies on `offer_in_progress`, separate rescind workqueues, queueing memory-ordering properties, and `channel_mutex`; changes here can create hangs or use-after-free races.
- Sysfs creation order has known races with driver probe and userspace discovery. The comments document that probes accessing `channels` can fail if they run before channel sysfs is created.
- `vmbus_channel_set_cpu()` depends on channel state, protocol version, CPU online state, housekeeping masks, and host processing of MODIFYCHANNEL. Older protocol versions have acknowledged lag risks when CPUs go offline.
- MMIO allocation walks shared resource lists and special-cases framebuffer overlap. Incorrect range handling can overlap reserved regions or leak shadow reservations.
- PREEMPT_RT changes interrupt handling by deferring the ISR to a per-CPU FIFO thread, so assumptions about hardirq context differ by configuration.
- Suspend/resume expects subchannels and hvsock channels to disappear in controlled ways. Residual channels after resume are reported but not cleaned up in this file.

## Test and Build Signals

- Build coverage depends on Hyper-V core support, VMBus channel/ring definitions, ACPI or OF platform discovery, CPU hotplug, sysfs, PM sleep conditionals, and architecture interrupt configuration.
- Boot-time signals include platform driver probe success, root device discovery, VMBus IRQ/vector setup, SynIC allocation and initialization, host connection, bus registration, and receipt of channel offers.
- Driver binding can be checked through `MODALIAS=vmbus:<guid>`, static GUID matching, dynamic `new_id`/`remove_id`, and `driver_override` behavior.
- Runtime observability is strong through device/channel sysfs attributes, ring debug counters, channel interrupt/event counters, and channel CPU retargeting.
- Stress testing should cover offer/rescind races, rescind during open, channel CPU migration, PREEMPT_RT interrupt dispatch, hibernation/resume with subchannels and hvsock channels, MMIO allocate/free cycles, and panic/kexec unload paths.
