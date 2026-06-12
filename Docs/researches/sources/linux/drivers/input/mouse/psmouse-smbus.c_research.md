# Research: sources/linux/drivers/input/mouse/psmouse-smbus.c

## Purpose

`psmouse-smbus.c` manages SMBus companion devices for PS/2 mice/touchpads. It bridges a detected PS/2 device to an I2C client, watches for host-notify-capable adapters, handles companion removal/rescan, and provides psmouse callbacks for protocols whose actual input reporting happens over SMBus.

## Important APIs/Data Structures

- `struct psmouse_smbus_dev` stores I2C board info, owning `psmouse`, created `i2c_client`, list node, dead flag, and deactivate policy.
- Public functions: `psmouse_smbus_init()`, `psmouse_smbus_cleanup()`, `psmouse_smbus_module_init()`, and `psmouse_smbus_module_exit()`.
- `psmouse_smbus_notifier_call()` watches I2C adapter/client add/remove events.
- `psmouse_smbus_process_byte()` is a stub psmouse packet handler for disabled PS/2-side reporting.
- `psmouse_smbus_disconnect()` removes or schedules removal of the companion client.

## Control Flow

Module init creates an unbound workqueue and registers an I2C bus notifier. `psmouse_smbus_init()` allocates a companion descriptor, copies board info/platform data, optionally deactivates PS/2, installs psmouse stub callbacks, adds the descriptor to a global list, and scans existing I2C adapters for host-notify support. If a client is created, a stateless device link is added from the I2C client to the serio device. If no client exists and breadcrumbs are allowed, the descriptor remains so a future adapter add can trigger `serio_rescan()`; otherwise it is removed and `-EAGAIN` is returned.

When a suitable adapter appears, the notifier asks matching live descriptors without clients to rescan their serio ports. When an I2C client is removed, the descriptor is marked dead, platform data is freed, device links are removed, and the PS/2 side is rescanned. Disconnect either frees an already dead descriptor or marks it dead and schedules asynchronous `i2c_unregister_device()` to avoid psmouse mutex deadlocks.

## Dependencies

The file depends on I2C core APIs, bus notifiers, workqueues, libps2/serio for psmouse integration, list/mutex primitives, device links, and slab allocation. It includes `psmouse.h`.

## Integration Points

Elantech and Synaptics SMBus protocol initializers call `psmouse_smbus_init()` with appropriate `i2c_board_info` and platform data. `psmouse-base.c` treats such protocols as `smbus_companion`, avoiding input registration/activation on the PS/2 side. I2C client drivers perform actual event reporting after creation.

## Risks

The code explicitly notes a race with I2C adapter removal while scheduled removal work may also unregister a client. Breadcrumb descriptors must be cleaned to avoid stale list entries. Platform data ownership transfers to the I2C client and is freed on removal; incorrect client lifecycle assumptions can leak or double-free. Rescanning from adapter notifications may try multiple host-notify adapters without a positive device-presence check. Device-link creation failure is only warned.

## Test/Build Signals

Build depends on `CONFIG_MOUSE_PS2_SMBUS`, I2C, and workqueue support. Runtime signals include debug logs for candidate adapter appearance, companion removal scheduling, dead companion marking, and warnings for device-link failures. Validation should cover adapter hotplug, delayed companion creation with breadcrumbs, client removal, psmouse disconnect, reconnect/fast reconnect deactivation, and module unload notifier/workqueue cleanup.
