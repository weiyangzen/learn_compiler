# Research: sources/linux/drivers/input/mouse/psmouse-base.c

## Purpose

`psmouse-base.c` is the core Linux PS/2 mouse serio driver. It registers the `psmouse` serio driver, probes and switches protocols, handles byte-stream reception/resync/reconnect/disconnect, exposes common sysfs/module parameters, and provides shared helpers used by protocol-specific mouse and touchpad drivers.

## Important APIs/Data Structures

- Module parameters: `proto`, `resolution`, `rate`, `smartscroll`, `a4tech_workaround`, `resetafter`, and `resync_time`.
- Public helpers: `psmouse_from_serio()`, standard button/motion/packet reporters, `psmouse_process_byte()`, `psmouse_reset()`, `psmouse_set_state()`, `psmouse_set_resolution()`, `psmouse_activate()`, `psmouse_deactivate()`, and `psmouse_matches_pnp_id()`.
- `psmouse_protocols[]` maps `enum psmouse_type` to names, aliases, detect/init callbacks, passthrough permissions, parity quirks, and SMBus companion status.
- `psmouse_drv` is the serio driver with interrupt, connect, reconnect, fast reconnect, disconnect, and cleanup callbacks.
- Sysfs attributes are created through `PSMOUSE_DEFINE_ATTR` and helper functions in `psmouse.h`.

## Control Flow

Module init runs Lifebook and Synaptics module setup, initializes psmouse SMBus support, then registers the serio driver. Connect deactivates a parent passthrough device if needed, allocates `struct psmouse` and `input_dev`, initializes `ps2dev`, opens serio, probes basic mouse identity, sets defaults from module parameters, switches protocol through `psmouse_extensions()`, registers input unless the selected protocol is an SMBus companion, and activates stream reporting. Byte reception flows from `ps2_interrupt()` through `psmouse_pre_receive_byte()` and `psmouse_receive_byte()`, which handle errors, OOB data, BAT announcements, idle resync scheduling, packet accumulation, and protocol handler dispatch.

Protocol probing has a deliberate order to avoid devices disturbed by other probes: FocalTech and Lifebook are checked safely, then VMMouse/ThinkingMouse/Synaptics/Cypress/ALPS/Elantech and other extensions, then reset and IntelliMouse/Explorer/bare PS/2 fallback. Sysfs protocol changes allocate a replacement input device, tear down child ports and old protocol state, switch protocol, register the new device or SMBus companion, and roll back on registration failure. Resync work disables/polls/validates/re-enables the device and triggers full serio reconnect if validation fails.

## Dependencies

The core depends on Linux serio, libps2, input, module parameters, mutex/workqueue primitives, and the protocol headers for Synaptics, Logitech, ALPS, Lifebook, TrackPoint, TouchKit, Elantech, Sentelic, Cypress, FocalTech, VMMouse, and BYD. SMBus integration is abstracted through `psmouse_smbus_module_init()`/exit and companion protocol flags.

## Integration Points

This file is the hub for all assigned PS/2 protocol implementations. Protocol-specific files provide detect/init callbacks and may replace `psmouse` callbacks, packet size, input capabilities, private data, and cleanup/reconnect behavior. The serio bus invokes `psmouse_drv`; the input subsystem receives registered devices; sysfs exposes per-serio configuration; passthrough ports coordinate with parent `psmouse` devices through deactivate/reactivate hooks. SMBus companions are represented as psmouse protocols that keep the PS/2 side disabled while another bus reports events.

## Risks

Protocol probe ordering is fragile because some probes disturb unrelated hardware. Global `psmouse_mutex` serializes slow state changes but makes deadlock avoidance important, especially during child unregister and SMBus removal. Resync can misclassify devices behind KVMs or devices with short poll replies, so `resync_time` is disabled in several cases. Sysfs protocol switching has complex rollback behavior and must not leak devices or leave children active. Error handling around SMBus companions differs because no input device may exist. PNP ID parsing allocates a firmware-id copy and depends on exact `"PNP: "` formatting.

## Test/Build Signals

Build coverage depends on many `CONFIG_MOUSE_PS2_*` options and protocol headers. Runtime signals include psmouse logs for lost sync, reconnect requests, failed enable/deactivate/reset, protocol names in sysfs, and device registration behavior. Validation should cover bare PS/2, IntelliMouse, Explorer, Logitech, touchpads, passthrough ports, sysfs protocol/rate/resolution changes, suspend/resume cleanup, OOB button data, SMBus companion selection, and forced reconnect after repeated bad packets.
