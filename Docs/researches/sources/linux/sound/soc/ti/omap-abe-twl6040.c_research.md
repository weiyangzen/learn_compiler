# Research: sources/linux/sound/soc/ti/omap-abe-twl6040.c

## Purpose
This machine driver supports OMAP boards that combine ABE, McPDM, the TWL6040 codec, and optional DMIC capture. It creates a card with a primary TWL6040 link and, when a DMIC phandle is present, a second DMIC codec link.

## Important APIs/Data Structures
`struct abe_twl6040` wraps the `snd_soc_card`, two DAI links, a jack-detection flag, and the TWL6040 MCLK frequency. `omap_abe_ops` configures TWL6040 sysclk from the codec-selected PLL. `omap_abe_dmic_ops` configures DMIC input and output clocks using IDs from `omap-dmic.h`. `hs_jack` and `hs_jack_pins` connect TWL6040 headset detection to DAPM pins.

## Control Flow
`omap_abe_init()` first registers a simple `dmic-codec` platform device, then registers the platform driver. Probe parses `ti,model`, `ti,audio-routing`, the required `ti,mcpdm` phandle, optional `ti,dmic`, `ti,jack-detection`, and `ti,mclk-freq`. The TWL6040 link initializes McPDM downlink offsets from the codec trim value, then optionally installs headset jack detection. The DMIC link adds digital mic DAPM routes and configures DMIC clocks during hw_params.

## Dependencies
The file uses ASoC machine APIs, OF parsing, TWL6040 codec helper APIs, `omap-mcpdm.h` for downlink offset configuration, and `omap-dmic.h` for clock IDs. It also depends on a registered `dmic-codec` component for the optional capture link.

## Integration Points
The required CPU/platform component is provided by an McPDM node. The optional DMIC link uses the DMIC CPU/platform node and a simple `dmic-codec` codec DAI. `omap_mcpdm_configure_dn_offsets()` is the main cross-driver integration with the McPDM CPU driver.

## Risks
The first link is named `DMIC` while its stream name is `TWL6040`, which can confuse card inspection. Missing `ti,mclk-freq` is fatal. The file does not release parsed phandles explicitly in all paths. Optional DMIC behavior depends on module init successfully creating a companion platform device before the card binds.

## Test/Build Signals
Build requires TWL6040, DMIC, and McPDM declarations. Runtime signals include failure logs for missing OF nodes, DAPM routing parse failures, and card registration errors. A working system should expose the TWL6040 routes and optionally a `DMIC Capture` stream.
