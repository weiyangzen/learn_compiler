# Research: sources/linux/drivers/leds/trigger/ledtrig-netdev.c

## Purpose
This trigger drives LEDs from network device link state, speed, duplex, traffic, and error activity, with optional hardware offload through LED hardware-control APIs.

## Important APIs/Data Structures
`struct led_netdev_data` stores the selected net_device name, notifier block, delayed work, mode bitmask, interval, last statistics, carrier/link details, hardware-control state, and LED class device. Sysfs attributes include `device_name`, link-speed/mode booleans, `interval`, and read-only `offloaded`. `DEFINE_NETDEV_TRIGGER()` generates attribute accessors for link, speed, duplex, tx/rx, and error mode bits.

## Control Flow
Activation allocates state, initializes work, registers a netdevice notifier, and exposes trigger attribute groups. Writing `device_name` resolves and tracks a net_device. Attribute writes update mode bits, try to enable hardware control when possible, and otherwise schedule software polling. Netdevice notifier events refresh link state, device rename/unregister state, and work scheduling. The delayed work samples carrier and network statistics, sets baseline LED state, and blinks for observed activity.

## Dependencies
The file depends on the LED trigger API, networking core, netdevice notifier chain, rtnl/dev reference handling, delayed work, sysfs attribute groups, and optional LED class hardware-control callbacks.

## Integration Points
Users select the `netdev` trigger on an LED and bind it to an interface by writing `device_name`. Hardware LED drivers can participate by implementing `hw_control_*` methods that accept netdev trigger flags.

## Risks
The trigger must handle device unregister and rename without stale references. Software polling can miss bursts between intervals or add periodic overhead. Hardware offload availability depends on both selected modes and the LED device's validation callbacks. Mode combinations involving link speed and duplex require accurate netdev carrier/link settings.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_NETDEV`. Runtime signals include `netdev` trigger attributes, successful binding to a network device, LED link indication, traffic blinking, and correct `offloaded` reporting when supported by hardware.
