# Research: sources/linux/drivers/platform/cznic/Makefile

## Purpose
This Makefile composes the CZ.NIC Turris platform drivers from Kconfig symbols.

## Important APIs/Data Structures
The main `turris-omnia-mcu` module always includes `turris-omnia-mcu-base.o`. Feature objects are conditionally appended: GPIO, keyctl, system-off/wakeup, TRNG, and watchdog. The standalone `turris-signing-key.o` is built for `CONFIG_TURRIS_SIGNING_KEY`.

## Control Flow
Kbuild creates `turris-omnia-mcu.o` when `CONFIG_TURRIS_OMNIA_MCU` is enabled. Conditional `turris-omnia-mcu-$(CONFIG_...)` lines add feature object files into the same module, ensuring they share the core `struct omnia_mcu` state.

## Dependencies
The Makefile relies on Kconfig for subsystem dependency enforcement and does not add extra library rules.

## Integration Points
Feature files call registration functions from the base probe path through declarations in `turris-omnia-mcu.h`. The signing-key helper remains a separate module/object selected by keyctl support.

## Risks
Because feature objects are linked into the core module, missing stubs or mismatched `#ifdef` declarations in the shared header would cause build failures across configurations. Keyctl support also needs `turris-signing-key.o` available.

## Test/Build Signals
Build with core only, with all default feature objects, and with `TURRIS_SIGNING_KEY` as module or built-in where allowed. Confirm object composition matches the enabled Kconfig symbols.
