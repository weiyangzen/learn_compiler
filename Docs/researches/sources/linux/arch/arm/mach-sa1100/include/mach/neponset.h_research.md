# Research: sources/linux/arch/arm/mach-sa1100/include/mach/neponset.h

## Purpose
This header defines the Neponset daughterboard NCR control bits and exposes a small helper API for modifying them. It gives higher-level board code named access to touch-panel power, memory-stick power, Ethernet oscillator, and VPP control.

## Important APIs/Data Structures
The core elements are `NCR_GP01_OFF`, `NCR_TP_PWR_EN`, `NCR_MS_PWR_EN`, `NCR_ENET_OSC_EN`, `NCR_SPI_KB_WK_UP`, `NCR_A0VPP`, and `NCR_A1VPP`. `neponset_ncr_frob()` is the fundamental setter, while `neponset_ncr_set()` and `neponset_ncr_clear()` are convenience wrappers.

## Control Flow
The file has no runtime flow on its own. Consumers call the helper to translate symbolic bit names into updates against the Neponset NCR GPIO register implemented by `neponset.c`.

## Dependencies
It depends on `neponset.c` exporting `neponset_ncr_frob()` and on that driver having probed successfully enough to populate its global state. Without the driver, callers only have declarations, not hardware access.

## Integration Points
The direct integration point is `neponset.c`, which uses the same NCR bit semantics and exports the helper. Other Assabet/Neponset-aware board code can include this header to drive daughterboard power or flash VPP.

## Risks
These bits touch power and programming-voltage lines, so wrong sequencing can disable devices or mis-handle flash write voltage. The helper also assumes a single global active Neponset instance, which matches the platform model but is structurally inflexible.

## Test/Build Signals
Build success comes from symbol resolution against `neponset.c`. Runtime signals include successful daughterboard power control, Ethernet oscillator behavior, and flash VPP switching on systems that physically have a Neponset attached.
