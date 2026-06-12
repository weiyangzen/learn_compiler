# Research: sources/linux/include/sound/ac97/controller.h

## Purpose
This header defines the newer ALSA AC97 bus controller-facing contract. It models an AC-Link controller, the codecs discoverable on its slots, and the callbacks that controller drivers must provide so the AC97 bus code can reset the link and perform register I/O.

## Important APIs/Data Structures
`AC97_BUS_MAX_CODECS` fixes the bus at four codec slots, and `AC97_SLOTS_AVAILABLE_ALL` marks all slots scanable. `struct ac97_controller` stores controller operations, the shell adapter device, slot availability, parent device, per-slot codec device pointers, and per-codec platform data. `struct ac97_controller_ops` supplies `reset`, `warm_reset`, `write`, and `read` callbacks; register access callbacks use a slot number and 16-bit AC97 register/value fields. `snd_ac97_controller_register()` and `snd_ac97_controller_unregister()` expose the registration lifecycle when `CONFIG_AC97_BUS_NEW` is enabled, otherwise registration returns `ERR_PTR(-ENODEV)`.

## Control Flow
A hardware controller fills `ac97_controller_ops` and calls `snd_ac97_controller_register()` with the parent device, available slot mask, and optional codec platform data. The AC97 bus layer owns the returned `struct ac97_controller`, invokes reset and I/O callbacks while probing codecs, and later releases the controller through `snd_ac97_controller_unregister()`. If the new AC97 bus is not built, the inline stubs make callers fail early without linking bus code.

## Dependencies
The header depends on Linux device and list primitives from `<linux/device.h>` and `<linux/list.h>`. It forward-declares `struct ac97_controller_ops` and references `struct ac97_codec_device` without defining codec internals here.

## Integration Points
This is the controller side of the AC97 bus abstraction and complements codec-side AC97 register definitions in `sound/ac97/regs.h` and legacy codec APIs in `sound/ac97_codec.h`. Platform drivers integrate by providing the callback table and by passing per-codec platform data that the AC97 bus can attach to created codec devices.

## Risks
Slot numbering must stay within 0-3 and must match the physical AC-Link codec address. The comments say only the last two callbacks are optional, but the struct does not enforce callback presence, so bus users must validate operations before calling them. Stubs under disabled configuration can hide missing feature support unless callers check for `IS_ERR()`.

## Test/Build Signals
Compile coverage depends on `CONFIG_AC97_BUS_NEW`. Useful build signals are successful compilation of controller drivers that include this header, correct handling of the `-ENODEV` stub path when the bus is disabled, and probe logs showing reset/read/write callbacks discovering expected codecs.

