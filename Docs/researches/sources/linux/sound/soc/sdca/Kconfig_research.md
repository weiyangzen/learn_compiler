# Research: sources/linux/sound/soc/sdca/Kconfig

## Purpose
This Kconfig fragment defines the selectable pieces of the ASoC SDCA support stack, including the base SDCA library, HID reporting, IRQ handling, file download support, the generic SDCA SoundWire class driver, and auxiliary class-function drivers.

## Important APIs/Data Structures
The important symbols are `SND_SOC_SDCA`, `SND_SOC_SDCA_HID`, `SND_SOC_SDCA_IRQ`, `SND_SOC_SDCA_FDL`, `SND_SOC_SDCA_OPTIONAL`, `SND_SOC_SDCA_CLASS`, and `SND_SOC_SDCA_CLASS_FUNCTION`. `SND_SOC_SDCA_CLASS` selects the function driver, FDL, HID, IRQ, and `REGMAP_SOUNDWIRE`; `SND_SOC_SDCA_CLASS_FUNCTION` selects `REGMAP_SOUNDWIRE_MBQ`.

## Control Flow
There is no runtime control flow. The dependency flow is declarative: enabling the class driver pulls in the SDCA library and all optional pieces needed for a generic class-compliant SoundWire SDCA device.

## Dependencies
The base symbol depends on ACPI and selects the auxiliary bus. HID requires either built-in HID or HID built the same way as SDCA. The class driver depends on SoundWire, SDCA, compatible HID linkage, and SoundWire regmap support.

## Integration Points
This file feeds the SDCA `Makefile` symbol selection. It also controls whether `sdca_hid.c`, `sdca_interrupts.c`, `sdca_jack.c`, and `sdca_fdl.c` are compiled into the base SDCA module.

## Risks
Because `SND_SOC_SDCA` is tristate without a prompt, users normally reach it through selecting drivers. The HID dependency expression is important: a modular SDCA stack cannot depend on unavailable built-in-only HID combinations. Disabling optional IRQ or FDL symbols would remove services expected by the class driver unless the class driver selects them.

## Test/Build Signals
Build checks should verify `SND_SOC_SDCA_CLASS=m` pulls in `snd-soc-sdca`, `snd-soc-sdca-class`, and `snd-soc-sdca-class-function`, and that invalid HID/module combinations are rejected by Kconfig.
