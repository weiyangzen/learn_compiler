# Research: sources/linux/sound/aoa/soundbus/soundbus.h

## Purpose
`soundbus.h` defines the generic Apple Onboard Audio soundbus abstraction. It specifies how bus providers expose devices and how codec/fabric drivers describe transfer capabilities, lifecycle callbacks, clock switching, and ALSA PCM attachment.

## Important APIs/Data Structures
- `enum clock_switch` names codec-facing phases for switching master/slave clock ownership.
- `struct transfer_info` describes one codec transfer mode: ALSA format bits, rate bits, direction, clock-source requirement, and a codec tag.
- `struct codec_info` is the codec operation table, including transfer list, clock factors, `usable`, `open`, `close`, `prepare`, `start`, `stop`, `suspend`, and `resume`.
- `struct codec_info_item` links an attached codec to a `soundbus_dev` and stores provider-private codec data.
- `struct bus_info` communicates selected sysclock and bus factors during prepare.
- `struct soundbus_dev` wraps a `platform_device`, modalias, PCM identity, PCM pointer, attach/detach callbacks, codec list, and direction flags.
- `struct soundbus_driver` wraps a device-driver style probe/remove/shutdown interface.

## Control Flow
The header itself has no runtime flow. The intended sequence is: a provider registers a `soundbus_dev`; a soundbus driver probes; the card/fabric layer sets PCM name/id; codec drivers attach through `attach_codec`; ALSA stream operations call codec callbacks in the order open, prepare, start, stop, close; detach removes codec state and may destroy the PCM.

## Dependencies
- Linux platform device, list, and module support.
- ALSA PCM types.
- Soundbus core functions declared here but implemented elsewhere in the soundbus subsystem.

## Integration Points
- `soundbus_add_one()` and `soundbus_remove_one()` register provider devices.
- `soundbus_register_driver()` and `soundbus_unregister_driver()` register codec/fabric clients.
- `soundbus_dev_attrs` is consumed by the soundbus device type/sysfs setup.
- I2S provider code embeds this structure and implements attach/detach.

## Risks
- No generic matching is implemented in `soundbus_driver`; practical matching depends on modalias/device setup elsewhere.
- Clock-switch semantics are subtle because constants are from the codec point of view.
- Provider and codec lifetimes depend on correct list/module reference handling.

## Test/Build Signals
- Compile coverage comes from AOA soundbus providers and codec/fabric drivers.
- Runtime signals are correct modalias exposure, successful codec attachment, and balanced detach/removal.
- PM coverage should verify codec suspend/resume callbacks when providers support them.
