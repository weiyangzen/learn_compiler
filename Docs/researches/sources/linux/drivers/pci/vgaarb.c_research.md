# Research: sources/linux/drivers/pci/vgaarb.c

## Purpose
This file implements the VGA arbiter for coordinating legacy VGA I/O and memory decoding among multiple PCI VGA devices. It provides kernel APIs for drivers, a `/dev/vga_arbiter` userspace protocol, default VGA device selection, hotplug tracking, and optional client decode callbacks.

## Important APIs and Data Structures
- `struct vga_device` tracks a PCI VGA device, decoded resources, owned resources, lock counts, bridge-control capability, firmware-default status, and optional `set_decode` callback.
- Global state includes `vga_list`, `vga_count`, `vga_decode_count`, `vga_default`, `vga_lock`, and `vga_wait_queue`.
- Exported APIs include `vga_default_device()`, `vga_set_default_device()`, `vga_remove_vgacon()`, `vga_get()`, `vga_put()`, `vga_set_legacy_decoding()`, and `vga_client_register()`.
- `struct vga_arb_private` and `struct vga_arb_user_card` track per-file target and lock counts for the misc-device ABI.
- `vga_arb_device_fops` implements read, write, poll, open, and release for `/dev/vga_arbiter`.

## Control Flow
Initialization registers the misc device, registers a PCI bus notifier, then scans existing PCI devices for VGA class devices. Add-device flow allocates a `vga_device`, infers current ownership from command and bridge VGA-forwarding bits, selects a default device based on firmware/default/legacy/integrated-device rules, computes whether bridge-level VGA control is safe, and adds it to the global list.

Kernel `vga_get()` attempts to acquire requested resources. It expands normal-resource requests to legacy locks when the device decodes legacy ranges, disables conflicting devices or bridge forwarding where possible, waits on `vga_wait_queue` if another device holds locks, then increments per-resource counters. `vga_put()` decrements counters and wakes waiters when lock bits clear.

The userspace write protocol parses `lock`, `trylock`, `unlock`, `target`, and `decodes` commands. Open defaults to the current VGA device; release drops all locks held by that file descriptor. Poll reports readiness on global arbiter changes.

## Dependencies
The arbiter depends on PCI class detection, config-space command/bridge-control bits, `pci_set_vga_state()`, misc-device and waitqueue APIs, console/vgacon APIs when configured, sysfb/screen-info on x86, ACPI video HID checks, and PCI bus notifiers.

## Integration Points
GPU drivers use the exported APIs to lock legacy VGA resources, remove vgacon, register decode callbacks, and report legacy decoding changes. Userspace display stacks use `/dev/vga_arbiter`. PCI hotplug events keep arbiter state aligned with device add/remove.

## Risks
The userspace protocol is string-parsed and preserves quirks such as treating `io` or `mem` as `io+mem` to avoid deadlocks. `trylock` control flow is delicate because success/failure semantics must match lock accounting. Bridge-sharing detection controls whether normal device decoding must be disabled, so topology mistakes can leave legacy VGA conflicts. Locking uses spinlocks and waitqueues; callbacks invoked under `vga_lock` must not sleep unexpectedly.

## Test/Build Signals
Build branches depend on VGA console, dummy console, ACPI, x86, and `CONFIG_VGA_ARB_MAX_GPUS`. Runtime signals include `/dev/vga_arbiter` registration, boot logs for added VGA devices and default selection, correct read output with decode/own/lock state, lock/unlock behavior across multiple GPUs, hotplug add/remove notifier behavior, and clean release of per-file locks on close.
