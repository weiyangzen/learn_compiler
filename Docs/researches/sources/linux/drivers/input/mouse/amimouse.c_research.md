# Research: sources/linux/drivers/input/mouse/amimouse.c

## Purpose
`amimouse.c` is the Linux/m68k Amiga mouse driver. It exposes the Amiga mouse as an input device by sampling custom chip joystick counters during the vertical-blank interrupt and reporting relative motion plus three mouse buttons.

## Important APIs/Data Structures
- `amimouse_interrupt()` is the IRQ handler that reads hardware counters and emits input events.
- `amimouse_open()` and `amimouse_close()` allocate and free `IRQ_AMIGA_VERTB`.
- `amimouse_probe()` allocates, configures, and registers the input device.
- `amimouse_driver` is a platform driver registered with `module_platform_driver_probe()`.
- Static `amimouse_lastx` and `amimouse_lasty` retain previous 8-bit counter values for delta calculation.

## Control Flow
Probe allocates an `input_dev`, sets `BUS_AMIGA`, declares `EV_KEY` and `EV_REL` capabilities, and registers the device. Opening the input device snapshots `joy0dat` and requests the vertical-blank IRQ. Each interrupt reads `amiga_custom.joy0dat`, converts 8-bit wraparound counter changes into signed deltas, reads button bits from `ciaa.pra` and `amiga_custom.potgor`, reports `REL_X`, `REL_Y`, `BTN_LEFT`, `BTN_MIDDLE`, and `BTN_RIGHT`, then syncs. Close frees the IRQ; remove unregisters the device.

## Dependencies
The driver depends on Amiga architecture headers and globals such as `amiga_custom`, `ciaa`, `IRQ_AMIGA_VERTB`, and `BUS_AMIGA`, plus the platform-driver and input subsystems. It is selected by `CONFIG_MOUSE_AMIGA`.

## Integration Points
The platform bus matches the `"amiga-mouse"` platform alias. The input subsystem is the consumer-facing integration point, while the architecture-specific Amiga interrupt and hardware register definitions provide the producer side.

## Risks
Delta calculation depends on correct 8-bit wrap handling; mistakes create large cursor jumps. Button polarity comes directly from hardware bit conventions. Because sampling occurs on vertical blank, missed or delayed interrupts can affect perceived motion. The driver is architecture-specific and depends on m68k Amiga platform setup.

## Test/Build Signals
Build signal is successful compilation for a m68k Amiga configuration with `CONFIG_MOUSE_AMIGA`. Runtime signals include successful platform probe, IRQ allocation, visible relative events from `/dev/input`, correct three-button reporting, and no IRQ allocation errors in logs.
