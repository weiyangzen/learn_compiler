# Research: sources/linux/drivers/platform/mellanox/mlxreg-hotplug.c

## Purpose
`mlxreg-hotplug.c` implements a generic Mellanox/NVIDIA regmap-backed hotplug and event driver. Given platform data describing aggregation registers, group status/event/mask registers, labels, optional I2C or platform child devices, and notifiers, it exposes hwmon attributes, sends uevents, and creates or destroys child devices as hardware presence/health signals change.

## Important APIs and Data Structures
- The platform driver is named `mlxreg-hotplug` and consumes `struct mlxreg_core_hotplug_platform_data`.
- `struct mlxreg_hotplug_priv_data` stores the platform device, regmap, IRQ, delayed work, hwmon groups, top aggregation state, spinlock, and dynamically built sysfs attributes.
- `mlxreg_hotplug_device_create()` and `mlxreg_hotplug_device_destroy()` implement the action layer for I2C clients, platform devices, no-action events, uevents, and optional user notifiers.
- `mlxreg_hotplug_attr_init()` builds one read-only hwmon attribute per unmasked data item, honoring group and per-data capability registers.
- Work helpers handle normal topology events and special ASIC health events.
- IRQ setup and teardown are handled by `mlxreg_hotplug_set_irq()` and `mlxreg_hotplug_unset_irq()`.

## Control Flow
- Probe validates platform data, optionally defers until a required I2C adapter exists, allocates private state, resolves or reads the IRQ, requests the IRQ as falling-edge/shared, disables it, builds hwmon attributes, registers the hwmon device, and initializes interrupt masks/state through `mlxreg_hotplug_set_irq()`.
- The IRQ handler schedules delayed work immediately.
- The work handler masks the top aggregation interrupt, reads aggregation status, compares it to cached state, and dispatches asserted groups to either topology or health helpers.
- Topology helper masks the group, reads status, compares with cache, creates or destroys devices for changed bits according to `inversed`, acknowledges events, and unmasks the group.
- Health helper tracks ASIC health state, creates devices only after good health, and destroys them on later health failure.
- Teardown disables the IRQ, cancels work, masks aggregation/group events, clears events, and destroys all attached devices.

## Dependencies
- Uses hwmon, sysfs sensor attributes, I2C client creation/removal, platform child registration, regmap, workqueues, interrupts, spinlocks, and uevents.
- Depends on platform data structures from `<linux/platform_data/mlxreg.h>`.
- Child device behavior depends on board-info entries, platform-data pointers, optional notifier callbacks, and parent regmap export.

## Integration Points
- Used by platform description drivers in this set, including DPU, line-card-related flows, and SN2201.
- User space observes read-only hwmon attributes and `KOBJ_CHANGE` uevents with uppercased labels.
- Child drivers are instantiated when hardware presence or health allows them and are removed when signals deassert.
- Notifier hooks allow parent or peer drivers to react to hotplug events without going through user space.

## Risks
- Platform data arrays are mutated at runtime (`cache`, `mask`, `attached`, adapter/client handles), so sharers must provide per-instance copies when needed.
- The work handler reschedules itself to catch signals that arrive while interrupts are masked; incorrect cache or mask handling can produce missed events or work loops.
- Device creation can fail after uevents have already been sent, so user space may see an attach event without a usable child device.
- `mlxreg_hotplug_udev_envp` is a static global two-entry array, so concurrent events from multiple instances share storage.
- Cleanup destroys all configured devices even if some were never attached; helpers tolerate null clients but platform data consistency is important.

## Test and Build Signals
- Build requires hwmon, I2C, regmap, workqueue, interrupt, and platform-device support.
- Probe success creates an `mlxreg_hotplug` hwmon device and enables the IRQ.
- Runtime tests should simulate or trigger presence bits, verify hwmon attributes, observe uevents, confirm I2C/platform child creation and destruction, and test capability-masked components.
- Removal tests should ensure IRQs are disabled, work is canceled, and all child devices are gone.
