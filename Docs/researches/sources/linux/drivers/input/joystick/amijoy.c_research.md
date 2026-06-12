# Research: sources/linux/drivers/input/joystick/amijoy.c

## Purpose
This driver exposes the two built-in Amiga joystick ports on Linux/m68k as input devices. It samples Amiga custom-chip joystick registers on vertical blank interrupts and reports a trigger button plus two digital axes per enabled port.

## Important APIs/data structures
The module-level `amijoy` map parameter selects the two ports. `amijoy_dev[2]`, `amijoy_used`, and `amijoy_mutex` manage shared input devices and the single vertical blank IRQ. It uses Amiga-specific globals such as `amiga_custom.joy0dat`, `amiga_custom.joy1dat`, `ciaa.pra`, `IRQ_AMIGA_VERTB`, and `MACH_IS_AMIGA`.

## Control flow
`amijoy_init()` exits unless running on Amiga hardware, then allocates one input device per configured port, reserves the relevant custom-chip memory region, configures EV_KEY/EV_ABS capabilities, and registers each device. `amijoy_open()` requests the VBL IRQ on the first opener, and `amijoy_close()` frees it after the last close. `amijoy_interrupt()` reads both configured ports, derives X/Y direction values and trigger state, reports events, and syncs.

## Dependencies
The file depends on m68k Amiga architecture headers, the input subsystem, IRQ handling, memory-region reservation, and mutexes. It is not a portable platform driver; hardware detection is through `MACH_IS_AMIGA`.

## Integration points
The driver registers legacy module init/exit hooks rather than a bus driver. Users configure attached ports through the `map` module parameter. Each input device uses `BUS_AMIGA`, fixed vendor/product IDs, and physical names `amijoy/input0` or `amijoy/input1`.

## Risks
The code programs `keybit` with left/middle/right mouse buttons while the interrupt reports `BTN_TRIGGER`, so button capability exposure may be inconsistent. Shared IRQ lifetime depends on `amijoy_used` staying balanced. Failure cleanup unregisters earlier devices and releases memory regions but is sensitive to partial initialization order.

## Test/build signals
Build coverage requires m68k Amiga configuration and input support. Runtime signals are successful memory-region reservation, no IRQ allocation error on first open, VBL-driven event delivery, and correct cleanup when closing the last evdev handle or unloading the module.
