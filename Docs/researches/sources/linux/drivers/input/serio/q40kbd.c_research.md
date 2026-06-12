# Research: sources/linux/drivers/input/serio/q40kbd.c

## Purpose
`q40kbd.c` implements the Q40 m68k PS/2 keyboard controller driver and exposes the keyboard as a serio port.

## Important APIs/data structures
`struct q40kbd` stores the serio port and a spinlock. The driver uses Q40 master registers such as `INTERRUPT_REG`, `KEYCODE_REG`, `KEYBOARD_UNLOCK_REG`, and `KEY_IRQ_ENABLE_REG`. Platform alias/name is `q40kbd`.

## Control flow
Probe allocates state and serio, initializes the port, disables keyboard IRQs, requests `Q40_IRQ_KEYBOARD`, registers the serio port, and stores driver data. Open flushes pending keyboard data, unlocks the keyboard, and enables keyboard IRQs. The interrupt handler checks the keyboard interrupt mask, reads a keycode, sends it via `serio_interrupt()`, and unlocks the keyboard. Close disables IRQs and flushes data. Remove unregisters the port, frees IRQ, and frees state.

## Dependencies
The driver depends on Q40 m68k hardware headers, platform devices, IRQ handling, spinlocks, and the serio core.

## Integration points
Upper keyboard protocol drivers bind to the single `SERIO_8042` port. Platform driver probing uses `module_platform_driver_probe()`, so the probe path is one-shot.

## Risks
The interrupt handler always returns `IRQ_HANDLED` after unlocking, even if no keyboard data bit was set. The write path is absent, so this is receive-only. Hardware flushing loops a fixed maximum of 100 reads.

## Test/build signals
Build with Q40 platform support. Runtime success includes `serio: Q40 kbd registered`, successful IRQ request, enabled keyboard IRQs on open, and keycodes read from `KEYCODE_REG`.
