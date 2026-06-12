# Research: sources/linux/sound/soc/codecs/rt712-sdca-dmic.h

## Purpose
This header defines the private state and default regmap cache contents for the standalone RT712 SDCA DMIC SoundWire driver.

## Important APIs/data structures
`struct rt712_sdca_dmic_priv` stores normal and MBQ regmaps, component, SoundWire slave, bus params, hardware initialization flags, and FU1E DAPM/mixer mute shadows. `struct rt712_sdca_dmic_kctrl_priv` describes custom mixer controls with register base, channel count, maximum value, and inversion. `rt712_sdca_dmic_reg_defaults[]` and `rt712_sdca_dmic_mbq_defaults[]` provide default byte and MBQ register values for mic-array controls, vendor/HDA float controls, gains, mutes, and sample-rate controls.

## Control flow
This header has no executable flow. Probe-time regmap configuration in `rt712-sdca-dmic.c` references the default arrays to seed cache state. The private structures are allocated and initialized during component init, then consumed by control callbacks, DAPM events, PCM callbacks, PM, and SoundWire status handling.

## Dependencies
The header includes regmap and SoundWire register definitions, and relies on SDCA macros and RT712 constants supplied through the including C file and `rt712-sdca.h`. It is tightly coupled to the standalone DMIC implementation.

## Integration points
The default tables are assigned to the byte and MBQ regmap configurations in `rt712-sdca-dmic.c`. The private state is the shared context for ASoC controls, DAI callbacks, PM hooks, and SoundWire slave operations in that file.

## Risks
Default register values are hardware contract data; incorrect defaults can restore wrong mic routing, sample rates, gain state, or mute state after resume. Because the header relies on constants from the broader RT712 SDCA header, include ordering and macro consistency matter.

## Test/build signals
Compile signals include successful resolution of SDCA macros, RT712 entity/control constants, and `struct reg_default`. Runtime signals include correct cache sync for byte and MBQ regmaps, stable default mute state, working four-channel capture controls, and expected sample-rate defaults before user configuration.
