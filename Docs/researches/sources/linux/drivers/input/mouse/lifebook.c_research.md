# Research: sources/linux/drivers/input/mouse/lifebook.c

## Purpose

`lifebook.c` supports Fujitsu Lifebook and selected Panasonic PS/2 touchscreen/touchpad devices. It uses DMI-based detection, switches devices into absolute touchscreen mode, optionally creates a second relative touchpad input device, and decodes 3-byte or 6-byte packet formats.

## Important APIs/Data Structures

- `lifebook_module_init()` runs DMI matching and sets global detection/quirk flags.
- `lifebook_detect()` accepts only matched systems and, for some models, only a specific serio port.
- `lifebook_init()` configures absolute input capabilities, optional relative device, packet handler, and callbacks.
- `struct lifebook_data` stores the optional relative `input_dev` and physical path.
- DMI callbacks set `desired_serio_phys` and `lifebook_use_6byte_proto`.

## Control Flow

At module initialization, the DMI table decides whether Lifebook support is present and whether the driver must use a 6-byte protocol or limit itself to `isa0060/serio3`. Initialization sends reset plus a special set-resolution command to enable absolute output, clears default relative mouse capabilities, sets absolute touchscreen axes, and creates a second relative input device unless restricted to a desired serio port. Runtime packet handling validates packet structure for 6-byte absolute packets, distinguishes relative packets with bit 3 of byte 0, reports absolute coordinates and `BTN_TOUCH` on the primary device, and reports standard buttons/motion on the secondary device when present.

## Dependencies

The file depends on DMI, libps2, serio, input core, psmouse helpers, and dynamic allocation. It includes `psmouse.h` and `lifebook.h`.

## Integration Points

`psmouse-base.c` calls `lifebook_module_init()` at psmouse module init and registers `lifebook_detect()`/`lifebook_init()` as the `PSMOUSE_LIFEBOOK` protocol when configured. The primary input device represents the touchscreen; the optional secondary `input_dev` represents the relative touchpad. Reconnect re-enters absolute mode; disconnect resets and unregisters the secondary device.

## Risks

Detection is entirely DMI/port based and may miss compatible machines or match machines with different firmware behavior. The absolute-mode command is documented to fail while still being required, so command return values are intentionally ignored in that path. Mixed relative/absolute packet handling depends on packet bit conventions and 6-byte validation rules; invalid packets cause sync loss. Secondary device allocation/registration failures force relative mode and abort initialization.

## Test/Build Signals

Build depends on `CONFIG_MOUSE_PS2_LIFEBOOK` for module initialization support in the header/core. Runtime validation needs matched Lifebook/Panasonic hardware, correct absolute coordinate range (`1024` or `4096`), relative device creation where expected, DMI serio restriction, reconnect/resume behavior, and packet validation under both protocols.
