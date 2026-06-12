# Research: sources/linux/sound/soc/fsl/imx-hdmi.c

## Purpose
`imx-hdmi.c` is an i.MX HDMI/SII902x audio machine driver. It binds a CPU DAI to an HDMI codec instance, configures stream direction from DT, sets SAI clocks and TDM slots, and registers HDMI jack detection.

## Important APIs/Data Structures
- `struct cpu_priv` stores per-direction sysclk IDs and slot width.
- `struct imx_hdmi_data` owns the DAI link, card, jack structures, CPU clock settings, and selected DAI format.
- `imx_hdmi_hw_params()` computes MCLK as `8 * slot_width * rate` and sets a two-slot TDM layout.
- `imx_hdmi_init()` creates `"HDMI Jack"` and calls `snd_soc_component_set_jack()`.

## Control Flow
Probe allocates three DAI-link components, parses the `audio-cpu` phandle, and builds one CPU/platform/codec link. It chooses SAI sysclk IDs if the CPU node name is `"sai"`, selects left-justified 24-bit slots for `"fsl,imx-audio-sii902x"` or I2S 32-bit slots otherwise, validates that exactly one of `hdmi-out` or `hdmi-in` is present, then assigns codec device names `"hdmi-audio-codec.1"` or `"hdmi-audio-codec.2"` and matching clock-provider format. It parses `model` and registers the card. Runtime `hw_params` programs CPU sysclk and TDM slots.

## Dependencies
- Depends on ASoC HDMI codec helpers, jack support, OF, and SAI clock definitions from `fsl_sai.h`.
- Matches `"fsl,imx-audio-hdmi"` and `"fsl,imx-audio-sii902x"`.
- Expects an HDMI codec platform device with DAI `"i2s-hifi"`.

## Integration Points
- Integrates i.MX SAI or another CPU DAI with generic HDMI codec devices.
- Exposes HDMI jack state through the codec component.
- Uses `snd_soc_pm_ops` for card power management.

## Risks
- Codec device names are hard-coded by stream direction.
- CPU sysclk setup silently tolerates `-ENOTSUPP`, so unsupported CPU DAIs may still register but depend on external clocking.
- Probe rejects DTs with both or neither `hdmi-out` and `hdmi-in`.

## Test/Build Signals
- Build requires HDMI codec support and ASoC core.
- Runtime signals include card registration, HDMI jack state reporting, and successful hw_params for both SII902x and generic HDMI bindings.
- Tests should cover output-only, input-only, missing `audio-cpu`, and unsupported set_sysclk/set_tdm_slot paths.
