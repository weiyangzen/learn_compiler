# Research: sources/linux/sound/soc/codecs/simple-amplifier.c

## Purpose
`simple-amplifier.c` implements a generic ASoC component for simple external audio amplifiers. It models an input-to-output amplifier path with optional enable GPIO and regulator supply, without a DAI or register map.

## Important APIs/Data Structures
`struct simple_amp` stores the optional enable GPIO. `simple_amp_dapm_widgets` defines `INL`, `INR`, output driver `DRV`, `OUTL`, `OUTR`, and regulator supply `VCC`. `drv_event()` toggles the enable GPIO on DAPM power transitions. `simple_amp_component_driver` registers the DAPM widgets and routes.

## Control Flow
Platform probe allocates private state, stores it with platform driver data, obtains optional `enable` GPIO as output-low, and registers an ASoC component with no DAI. DAPM powers the `DRV` widget after inputs are routed; post-power-up sets the GPIO high, and pre-power-down sets it low. `VCC` is handled by the DAPM regulator supply widget with a 20 ms delay.

## Dependencies
The driver depends on platform bus registration, GPIO descriptors, regulator consumer support through DAPM, and ASoC component/DAPM APIs. It matches `dioo,dio2125` and `simple-audio-amplifier`.

## Integration Points
Machine audio graphs can route another codec or CPU DAI output into `INL`/`INR` and from `OUTL`/`OUTR` to speakers or downstream widgets. Device tree supplies optional `enable` GPIO and a `VCC` regulator matching the DAPM supply name.

## Risks
There is no DAI, regmap, volume control, or hardware-specific timing beyond the fixed regulator supply delay. The GPIO is optional; if absent, the component only models routing/regulator behavior. Unexpected DAPM events return `-EINVAL` after warning.

## Test/Build Signals
Build validation requires ASoC, GPIO, regulator, and platform driver support. Runtime signals include successful component registration, DAPM route activation, regulator supply sequencing, and enable GPIO transitions on `DRV` power-up/power-down.

