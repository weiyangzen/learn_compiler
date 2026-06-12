# Research: sources/linux/drivers/hid/hid-sony.c

## Purpose

`hid-sony.c` is a broad HID driver for Sony and Sony-compatible controllers, remotes, instruments, and related PS3/PS4/PS5-era devices. It fixes descriptors, remaps nonstandard usages, initializes controllers into operational modes, manages LEDs, battery reporting, force feedback, motion sensors, touchpads, duplicate USB/Bluetooth controller detection, and special instrument keepalive/full-report behavior.

## Important APIs/Data Structures

- Quirk bits such as `SIXAXIS_CONTROLLER_*`, `MOTION_CONTROLLER_*`, `NAVIGATION_CONTROLLER_*`, `BUZZ_CONTROLLER`, `PS3REMOTE`, instrument flags, and Rock Band/Guitar Hero flags select behavior.
- `struct sony_sc` is the central per-device state with locks, HID/input devices, LED class devices, work item, output report buffer, battery descriptor, MAC address, device ID, force-feedback state, Guitar Hero Live URB/timer, and Rock Band 3 poke timing.
- Static descriptor/keymap/absmap tables define replacement descriptors and usage mappings for remotes, controllers, navigation devices, Buzz, instruments, and guitars.
- Main callbacks are `sony_probe()`, `sony_remove()`, `sony_report_fixup()`, `sony_mapping()`, `sony_input_configured()`, `sony_raw_event()`, `sony_suspend()`, and `sony_resume()`.
- Helper subsystems include `sony_leds_init()`, `sony_battery_probe()`, `sony_register_sensors()`, `sony_register_touchpad()`, `sony_init_ff()`, and Sixaxis/Motion output report senders.

## Control Flow

Probe derives quirk bits from the ID table plus selected name checks, allocates `struct sony_sc`, parses the descriptor, adjusts the connection mask for hiddev-forced devices, patches the Sixaxis version for userspace mapping compatibility, and starts HID hardware. HID input configuration then allocates a device ID, performs duplicate MAC detection for Sixaxis/Navigation USB versus Bluetooth, allocates output report buffers, initializes transport-specific operational modes, registers sensors or touchpads when needed, configures LEDs, registers battery supply support, opens devices that need battery reports, and enables force feedback.

Descriptor fixup returns replacement descriptors for Motion and PS3 remote devices, fixes VAIO RF receiver mouse input flags, and repairs knock-off Sixaxis USB dongle button counts. Input mapping dispatches to controller/remotes/instrument-specific mapping tables. Raw-event handling parses Sixaxis/Motion/Navigation battery and accelerometer data, NSG remote multitouch reports, Rock Band 4 guitar whammy/tilt/battery fields, and periodically pokes Rock Band 3 Pro instruments to enable full reports. Deferred initialization schedules output-report work once the first real input report arrives. Removal tears down Guitar Hero Live timer/URB, closes HID hardware, cancels work, removes duplicate-detection entries, releases device IDs, and stops HID.

## Dependencies

The file depends on HID core, USB control URBs for Guitar Hero Live, Linux input and multitouch APIs, LED class devices, power_supply, IDA allocation, workqueues, timers, spinlocks, and `hid-ids.h`. Optional force feedback is guarded by `CONFIG_SONY_FF`.

## Integration Points

The driver integrates deeply with HID parsing and input setup through descriptor fixup, input mapping, and input-configured callbacks. It exposes LEDs via the LED subsystem, batteries via power_supply, sensors/touchpads as additional input devices, rumble through evdev FF, and hiddev for selected legacy controller/report access. Duplicate detection coordinates multiple physical transports through a global list keyed by controller MAC address.

## Risks

The file is large and quirk-heavy; product IDs, report offsets, and magic reports are tightly coupled to specific hardware. Duplicate detection intentionally allows some matching MACs when connection type matches, but rejects cross-transport duplicates; incorrect MAC reads can allow duplicates or block valid devices. Deferred initialization and work cancellation must be ordered carefully around removal. Special URB/timer handling for Guitar Hero Live depends on USB-only assumptions. In this source snapshot there are apparent syntax/structural artifacts, including duplicated blocks/braces and a duplicated `NAVIGATION_CONTROLLER_USB` entry line, which are strong build-risk signals if present in the active compilation tree.

## Test/Build Signals

Build signals include successful registration through `sony_init()`, no syntax errors in the large quirk table and helper functions, and optional builds with/without `CONFIG_SONY_FF`. Runtime signals include Sixaxis/Navigation operational-mode reports succeeding over USB/Bluetooth, duplicate USB/Bluetooth controllers being handled correctly, LEDs and blink controls appearing, battery capacity/status updating from reports, DS3 accelerometer input events, NSG multitouch events, Guitar Hero Live periodic URB pokes, Rock Band Pro full-report enabling, and clean suspend/resume reinitialization for USB Sixaxis/Navigation devices.
