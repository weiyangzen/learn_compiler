# Research: sources/linux/drivers/input/keyboard/hilkbd.c

## Purpose
Basic HP Human Interface Loop keyboard driver for HP300 m68k and some HP700 parisc systems. It discovers a HIL keyboard, switches it to raw mode, and reports HIL key events through the Linux input subsystem.

## Important APIs and Data Structures
The central state is the static `hil_dev` object, containing the input device, current HIL device id, small packet buffer, interrupt state, spinlock, and bus device id. `hphilkeyb_keycode` maps HIL set 1 scan codes to `KEY_*` values. The driver uses platform-specific HIL I/O macros over parisc GSC accessors or HP300 raw I/O.

## Control Flow
`hil_init()` chooses the parisc bus driver path or HP300 direct-register path. `hil_keyb_init()` allocates and registers the input device, requests the HIL IRQ, enables HIL interrupts, reads keyboard presence, and writes raw keyboard address mode. `hil_interrupt()` dispatches status, data, and command replies. Status/data bytes build a small block; `poll_finished()` converts keyboard blocks into `input_report_key()` events.

## Dependencies
Depends on `CONFIG_PARISC` or `CONFIG_HP300`, HIL definitions from `<linux/hil.h>`, architecture I/O helpers, IRQ support, and the input core.

## Integration Points
Registers either as a parisc driver for a specific HIL bus id or as an HP300 module init path. It exposes a `BUS_HIL` input device named `HIL keyboard`.

## Risks
The driver is global singleton state, uses busy-waiting in `hil_do()`, and has a wait queue that is initialized locally but not woken by the IRQ path. Packet buffering wraps at 16 bytes, so malformed HIL traffic could hide overflow symptoms.

## Test and Build Signals
Build coverage requires one of the supported architectures. Runtime signals include IRQ acquisition, keyboard id logging, input registration success, and visible key events from `input_report_key()`.
