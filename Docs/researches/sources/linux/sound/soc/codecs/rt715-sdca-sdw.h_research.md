# Research: sources/linux/sound/soc/codecs/rt715-sdca-sdw.h

## Purpose
This header provides byte and MBQ SDCA regmap default values for the RT715/RT714 SoundWire SDCA transport driver.

## Important APIs/data structures
`rt715_reg_defaults_sdca[]` defines default byte-register values for HDA/SDCA-visible state, sample controls, mute controls, clock selection, trigger controls, and mic-array function-unit mute state. `rt715_mbq_reg_defaults_sdca[]` defines MBQ defaults for vendor registers, volumes, and AMIC/DMIC gain controls across multiple channels.

## Control flow
There is no executable control flow. `rt715-sdca-sdw.c` references these arrays in its byte and MBQ regmap configurations during probe, and PM resume uses regcache sync to restore cached defaults and user-modified state.

## Dependencies
The header includes SoundWire register definitions and relies on RT715 SDCA constants such as function IDs, entity IDs, control IDs, and channel IDs supplied by the including C file through `rt715.h`.

## Integration points
The defaults seed the regmaps used by the RT715 SDCA core component. They support mic-array capture controls, mute/volume restoration, clock selection, and trigger state for the SoundWire transport driver.

## Risks
The default arrays contain hardware-specific SDCA addresses and duplicate-looking mute entries; edits must be made carefully to avoid changing cache behavior unintentionally. Missing or incorrect MBQ defaults can affect multi-channel gain restoration after suspend/resume.

## Test/build signals
Compile signals include successful resolution of all RT715 SDCA macros and `struct reg_default`. Runtime signals include stable default mute/gain state, clean regcache sync on resume, expected mic-array capture behavior, and no regmap access-policy violations from addresses listed here.
