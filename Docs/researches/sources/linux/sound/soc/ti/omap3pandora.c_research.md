# Research: sources/linux/sound/soc/ti/omap3pandora.c

## Purpose
This is the ASoC machine driver for the OMAP3 Pandora handheld. It wires two McBSP links to TWL4030 codec functions, controls an external PCM1773 DAC path and headphone amplifier, and manages DAC regulator/GPIO power sequencing.

## Important APIs/Data Structures
Global state stores the DAC regulator and DAC/amp GPIO descriptors. `omap3pandora_ops` configures codec sysclk, McBSP external clock, and McBSP divider. DAPM event handlers power the DAC and headphone amplifier. The card has an output link on McBSP2 and input link on McBSP4.

## Control Flow
Module init checks `machine_is_omap3_pandora()`, allocates a legacy `soc-audio` device, registers it with the static card, gets DAC and amp GPIOs, and obtains the DAC regulator. On hw_params, the codec receives a 26 MHz sysclk, McBSP uses external CLKS at 256 times the sample rate, and CLKGDV is set to 8. DAPM output init disables unused TWL4030 output pins; input init disables unused mic pins. DAC DAPM event enables the regulator, waits, then asserts power GPIO, reversing on power down.

## Dependencies
The file depends on legacy machine detection, ASoC, GPIO descriptors, regulators, delays, and McBSP clock/divider IDs from `omap-mcbsp.h`.

## Integration Points
The output and input links both use `twl4030-hifi` but different McBSP CPU/platform components. DAPM routes connect an external `PCM DAC` and amplifier to board outputs, while TWL4030 handles input paths. Physical power rails are controlled by DAPM events.

## Risks
This legacy module-init driver is single-board and global-state based. Power sequencing relies on fixed 1 ms delays and correct GPIO/regulator polarity. Both links call the same hw_params routine, so input paths also set the DAC-oriented codec/sysclk and McBSP clock configuration.

## Test/Build Signals
Build requires regulator, GPIO, and legacy machine support. Runtime signals include `OMAP3 Pandora SoC init`, errors for platform device/GPIO/regulator acquisition, and DAPM-driven power changes when output routes are enabled.
