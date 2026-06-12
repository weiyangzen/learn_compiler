# Research: sources/linux/drivers/input/mouse/rpcmouse.c

## Purpose

`rpcmouse.c` is the Acorn RiscPC mouse driver. It reads platform mouse position and button hardware registers on VSYNC interrupts and reports relative mouse movement/buttons through the input subsystem.

## Important APIs/Data Structures

- Global `rpcmouse_lastx`/`rpcmouse_lasty` store previous hardware counter values.
- Global `rpcmouse_dev` owns the registered input device.
- `rpcmouse_irq()` reads IOMD mouse counters and button state, computes deltas, reports input events, and syncs.
- `rpcmouse_init()` allocates/configures/registers the input device and requests `IRQ_VSYNCPULSE`.
- `rpcmouse_exit()` frees the IRQ and unregisters the input device.

## Control Flow

Module init allocates an input device, sets identity and EV_KEY/EV_REL capabilities, initializes last X/Y from hardware, requests the shared VSYNC interrupt, then registers the input device. Each interrupt reads current X/Y counters and button bits, computes deltas against saved counters, updates saved counters, reports X and inverted Y relative motion, reports left/middle/right buttons, and syncs. Exit tears down the IRQ and input device.

## Dependencies

The file depends on ARM/RiscPC platform headers (`mach/hardware.h`, `asm/hardware/iomd.h`), raw I/O accessors, IRQ definitions, input core, and module/init infrastructure.

## Integration Points

It integrates directly with the platform VSYNC interrupt rather than serio/psmouse. The input subsystem receives a `BUS_HOST` mouse with fixed vendor/product IDs. Hardware access is specific to IOMD registers and a raw button register at `0xe0310000`.

## Risks

The driver is platform-specific and assumes stable hardware register semantics. Counter wraparound behavior depends on signed short subtraction. Requesting the IRQ before input registration means error unwinding must free the IRQ correctly, which it does. Button polarity is hard-coded with XOR `0x70`; incorrect platform variants would invert or mis-map buttons.

## Test/Build Signals

Build requires Acorn RiscPC/ARM platform support and IOMD headers. Runtime validation needs VSYNC interrupt delivery, correct relative motion signs, button mapping, and clean module unload. Probe failures log inability to allocate the VSYNC interrupt.
