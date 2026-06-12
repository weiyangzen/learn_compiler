# Research: sources/linux/drivers/staging/greybus/light.c

## Purpose
`light.c` implements the Greybus Lights protocol as Linux LED class, flash LED class, sysfs attribute, and optional V4L2 flash devices. It discovers lights and channels from the module, configures per-channel capabilities, and forwards brightness/color/fade/blink/flash operations to Greybus.

## Important APIs/Data Structures
- `struct gb_channel` represents a channel with id, mode, flags, color/fade state, LED/flash classdevs, flash settings, registration flags, and lock.
- `struct gb_light` groups channels under one remote light and tracks flash/V4L2 state.
- `struct gb_lights` stores the connection, light array, count, and global lock.
- LED callbacks: brightness get/set and optional blink set.
- Flash callbacks: flash intensity, strobe, timeout, and fault operations.
- Dynamic sysfs attributes are created for color and fade based on channel flags.

## Control Flow
Probe requires one lights CPort, creates a Greybus connection, enables TX-only, discovers light count, fetches each light and channel config, then enables full connection and registers all LED/flash/V4L2 devices. Channel configuration builds names, installs optional sysfs groups, sets LED operations, and fetches flash constraints for flash/torch/indicator modes. Brightness, blink, color, fade, and flash operations acquire bundle runtime PM, send synchronous Greybus operations, update cached state, and release PM references. Incoming config events release, reconfigure, and re-register the affected light under `lights_lock`. Disconnect disables/destroys the connection and releases all registered devices and allocated names/attributes.

## Dependencies
- Linux LED class, LED flash class, optional V4L2 flash LED class, Greybus operations, runtime PM, and kernel allocation APIs.
- Greybus Lights protocol structures from `<linux/greybus.h>`.

## Integration Points
- Registers as Greybus driver `lights` for `GREYBUS_CLASS_LIGHTS`.
- Exposes LED class devices named from remote light/channel color/mode metadata.
- Optional V4L2 integration creates flash subdevices for flash-capable lights.
- Uses TX-only connection setup before registration to avoid receiving events before state is ready.

## Risks
- Many allocations occur during channel configuration; partial failures rely on release paths that must tolerate half-built channels.
- Flash/torch attachment mutates LED names and shares a classdev pointer between related channels, making cleanup ordering sensitive.
- Runtime PM references are intentionally retained while LEDs become active; incorrect active-state transitions could leak or prematurely drop PM refs.
- Feature availability changes with `CONFIG_LEDS_CLASS_FLASH` and `CONFIG_V4L2_FLASH_LED_CLASS`; fallback stubs log but otherwise allow probe to continue.

## Test/Build Signals
- Build should cover configs with and without flash/V4L2 support.
- Runtime tests should cover light/channel discovery, normal LED registration, flash/torch/indicator combinations, sysfs color/fade writes, blink, config-change events, active PM behavior, and disconnect cleanup.
