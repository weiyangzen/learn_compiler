# Research: sources/linux/drivers/media/usb/dvb-usb/dib07x0.h

## Purpose
This header defines shared GPIO numbering and direction constants for DiB07x0-family board code. It is a small hardware-description helper used by DiB0700 device setup paths to express bridge GPIO lines by stable names rather than raw numeric pins.

## Important APIs/Data Structures
- `enum dib07x0_gpios` maps symbolic names `GPIO0` through `GPIO10` to the bridge-specific GPIO line numbers. The values are not contiguous: for example `GPIO1` is `2`, `GPIO6` is `8`, and `GPIO10` is `15`.
- `GPIO_IN` and `GPIO_OUT` define direction values passed into GPIO helper calls.
- The include guard `_DIB07X0_H_` protects repeat inclusion.

## Control Flow
There is no runtime control flow in this file. Its values are compiled into board-specific attach routines that call bridge helpers such as `dib0700_set_gpio(dev, GPIO6, GPIO_OUT, value)`.

## Dependencies
The header has no includes of its own and depends only on C enum/macro syntax. Its consumers depend on a matching bridge GPIO API that interprets these line numbers and direction constants consistently.

## Integration Points
The main integration point is DiB0700 board code, especially reset, power, LED, LNA, and tuner-control sequences. The constants appear in attach paths that configure demod resets, tuner resets, frontend power enables, antenna/LNA switches, and status LEDs.

## Risks
The sparse GPIO numbering is hardware-specific. Treating the enum as a dense index or renumbering values would misdrive board pins. Because many devices share these names but wire pins differently, the constants should remain generic line identifiers; board semantics belong in the consuming attach routine.

## Test/Build Signals
Build signal is simple inclusion success from DiB07x0/DiB0700 sources. Runtime validation requires board-level tests that confirm GPIO-controlled reset, power, LNA, LED, and tuner operations behave correctly after any GPIO-related change.
