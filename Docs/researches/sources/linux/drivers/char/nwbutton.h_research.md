# Research: sources/linux/drivers/char/nwbutton.h

## Purpose
Defines the tiny public contract for the NetWinder button driver: constants for sequence timing and reboot count, the callback record layout, and callback registration prototypes.

## Important APIs/Data Structures
- `NUM_PRESSES_REBOOT`, `BUTTON_DELAY`, `VERSION`: fixed behavioral constants used by `nwbutton.c`.
- `struct button_callback`: `(callback, count)` pair stored in the driver's callback table.
- Public declarations for `button_add_callback()` and `button_del_callback()` when included outside the driver.
- Private declarations for timer/IRQ helpers when `__NWBUTTON_C` is defined inside the driver build unit.

## Control Flow
- The header does not own runtime logic, but it splits the interface into internal and external sections with `#ifdef __NWBUTTON_C`.
- Driver-internal compilation sees static helper prototypes; external users only see callback registration entry points.

## Dependencies
- Relies on kernel timer and IRQ types for the internal declarations.
- Paired tightly with `nwbutton.c`; no other implementation is implied.

## Integration Points
- External kernel code can include this header and call `button_add_callback()` / `button_del_callback()` without depending on driver internals.
- The constants in this header define user-visible timing and reboot behavior indirectly through `nwbutton.c`.

## Risks
- API surface is very small, but the internal/private split depends on the local `__NWBUTTON_C` convention rather than a separate private header.
- Declares `button_init()` even though the implementation file uses `nwbutton_init()`, which suggests historical drift in the header.

## Test/Build Signals
- No standalone build hooks or tests.
- Consistency between this header and `nwbutton.c` is itself the main signal; the stale `button_init()` prototype is a useful maintenance clue.
