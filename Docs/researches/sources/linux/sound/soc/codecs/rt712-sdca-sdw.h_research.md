# Research: sources/linux/sound/soc/codecs/rt712-sdca-sdw.h

## Purpose
This header provides byte and MBQ regmap default values for the integrated RT712 SDCA SoundWire driver.

## Important APIs/data structures
`rt712_sdca_reg_defaults[]` defines default SDCA byte controls for jack codec, mic array, and amplifier functions, including sample-rate indices, mute controls, and PDE power states. `rt712_sdca_mbq_defaults[]` defines multi-byte defaults for vendor registers, HDA legacy controls, mixer and EAPD settings, HID controls, FU volumes, and platform gain controls.

## Control flow
There is no executable control flow. `rt712-sdca-sdw.c` references these arrays from the byte and MBQ regmap configurations during probe, and PM resume later uses regcache sync to restore cached state to hardware.

## Dependencies
The header includes regmap and SoundWire register definitions and relies on RT712 SDCA function/entity/control/channel macros from `rt712-sdca.h`, which is included by the C file before this header.

## Integration points
The defaults support the component behavior in `rt712-sdca.c`: jack codec playback/capture paths, optional DMIC mic-array controls, and optional amplifier paths. They also define the initial cache state used by mixer controls and DAPM power events.

## Risks
The table spans several SDCA functions, so wrong defaults can affect unrelated paths such as speaker output, headset jack, or DMIC capture. New readable/volatile registers in the SoundWire file must be kept consistent with cache defaults to avoid stale or unsynced state.

## Test/build signals
Compile signals include successful use by regmap configs and resolution of SDCA macros. Runtime signals include correct default mutes, sample rates at 48 kHz before stream setup, power-down defaults for PDEs, and stable regcache restoration after suspend/resume.
