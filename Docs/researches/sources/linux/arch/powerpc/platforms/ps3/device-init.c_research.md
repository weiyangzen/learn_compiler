# Research: sources/linux/arch/powerpc/platforms/ps3/device-init.c

## Purpose
This file discovers PS3 platform devices and registers them onto the PS3 system bus. It handles both static devices known at boot and dynamically appearing storage devices reported through the hypervisor notification mechanism.

## Important APIs/Data Structures
- Per-device setup helpers such as `ps3_setup_gelic_device()`, `ps3_setup_uhc_device()`, `ps3_setup_storage_dev()`, and `ps3_setup_vuart_device()`.
- `ps3_register_lpm_devices()`, `ps3_register_vuart_devices()`, `ps3_register_sound_devices()`, `ps3_register_graphics_devices()`, and `ps3_register_ramdisk_device()`.
- `struct ps3_notification_device`, `struct ps3_notify_cmd`, and `struct ps3_notify_event` implement asynchronous storage-device notification.
- `ps3_probe_thread()` is the background worker that waits for new storage devices.
- `ps3_register_devices()` is the `device_initcall()` entry point.

## Control Flow
At initcall time, `ps3_register_devices()` first checks that LV1 firmware is active. It then starts the background probe thread for the storage bus, registers VUART endpoints, registers the graphics device, enumerates static system-bus devices through `ps3_repository_find_devices(..., ps3_setup_static_device)`, and finally registers sound, LPM, and RAM-disk devices.

Static setup helpers allocate a device-specific layout, fill in IDs, fetch interrupts or MMIO ranges from the repository, initialize DMA/MMIO regions when needed, and register the resulting `ps3_system_bus_device`. Dynamic storage setup reads block geometry and regions from the repository, builds a flexible array of storage regions, finds the event-port interrupt, and registers the storage device.

The probe thread opens a pseudo notification device, binds a system-bus event receive port, requests an IRQ, writes a notification request to LV1, then loops reading asynchronous events. For valid `notify_region_probe` events on the target bus it resolves the repository entry and calls `ps3_find_and_add_device()`.

## Dependencies
- PS3 repository accessors, system-bus registration, DMA/MMIO helpers, and LV1 storage calls.
- Kthread, freezer, reboot notifier, and RCU wait support.
- PS3 storage and device-type definitions.

## Integration Points
- Feeds registered devices to downstream PS3 drivers such as GELIC, USB HCDs, storage, AV settings, and system manager.
- Uses `ps3_sb_event_receive_port_setup()` from `interrupt.c`.
- Depends on `mm.c` for DMA-region initialization and physical-to-LPAR translation.

## Risks
- Most registration helpers log and continue on individual device failures, so partial device trees are possible.
- The asynchronous notification path depends on a pseudo-device protocol and a background thread; teardown is notifier-driven and easy to get wrong if the thread is blocked in LV1-facing logic.
- Some inaccessible storage devices are intentionally downgraded to non-fatal `-ENODEV`.

## Test/Build Signals
- Activated by `device_initcall(ps3_register_devices)`.
- Runtime discovery is gated by `firmware_has_feature(FW_FEATURE_PS3_LV1)`.
- The mix of static repository enumeration plus a storage notification thread is the clearest signal of how PS3 devices are expected to appear.
