# Research: sources/linux/sound/soc/sdca/Makefile

## Purpose
This Makefile assembles the SDCA ASoC modules from the library, optional service files, the generic SoundWire class driver, and the auxiliary class-function driver.

## Important APIs/Data Structures
`snd-soc-sdca-y` always includes `sdca_functions.o`, `sdca_device.o`, `sdca_function_device.o`, `sdca_regmap.o`, `sdca_asoc.o`, and `sdca_ump.o`. Optional objects are added under `CONFIG_SND_SOC_SDCA_HID`, `CONFIG_SND_SOC_SDCA_IRQ`, and `CONFIG_SND_SOC_SDCA_FDL`. `snd-soc-sdca-class-y` maps to `sdca_class.o`; `snd-soc-sdca-class-function-y` maps to `sdca_class_function.o`.

## Control Flow
There is no runtime flow. The build flow emits up to three modules: `snd-soc-sdca.o`, `snd-soc-sdca-class.o`, and `snd-soc-sdca-class-function.o`, controlled by Kconfig symbols.

## Dependencies
The object list assumes public headers from `include/sound/` provide SDCA data structures and that Kconfig selected the needed regmap, SoundWire, HID, IRQ, firmware, and auxiliary-bus support.

## Integration Points
This file is the bridge between `Kconfig` selections and the implementation files. The base module exports namespace `SND_SOC_SDCA` symbols consumed by the class and class-function modules.

## Risks
Link failures will occur if optional files are omitted while another selected module calls their exported symbols. The class Kconfig currently selects the optional pieces, which prevents that for the generic class driver.

## Test/Build Signals
Build with `CONFIG_SND_SOC_SDCA_CLASS=m` should produce all three modules. Build with only the library selected should produce `snd-soc-sdca.o` with optional objects matching the HID/IRQ/FDL booleans.
