# Research: sources/linux/sound/soc/fsl/fsl_utils.h

## Purpose

This header declares shared Freescale/NXP ASoC utility helpers and defines control-construction macros for volatile or read-only ALSA mixer controls that need runtime-PM-safe handlers.

## Important APIs/Data Structures

- `DAI_NAME_SIZE` defines the fixed buffer size expected by legacy DMA platform-name discovery.
- Forward declarations cover `struct snd_soc_dai_link` and `struct device_node`.
- Public helper prototypes cover DMA channel discovery, PLL clock lookup, PLL parent reparenting, PCM rate constraint filtering, and PM-safe control handlers.
- `FSL_ASOC_SINGLE_XR_SX_EXT_RO` builds a read-only volatile multi-register signed/extended mixer control.
- `FSL_ASOC_SINGLE_EXT` builds a volatile read/write single-value mixer control.
- `FSL_ASOC_ENUM_EXT` builds a volatile read/write enumerated mixer control.

## Control Flow

The header itself does not run code. The macros instantiate `struct snd_kcontrol_new` initializers that call helper functions implemented in `fsl_utils.c`. SAI and XCVR timestamp controls use these macros so reads/writes resume the device before touching volatile hardware registers.

## Dependencies

The header assumes ALSA SoC control types and macros such as `SNDRV_CTL_ELEM_IFACE_MIXER`, `SNDRV_CTL_ELEM_ACCESS_VOLATILE`, `SOC_SINGLE_VALUE`, `snd_soc_info_xr_sx`, `snd_soc_info_volsw`, `snd_soc_info_enum_double`, and `struct soc_mreg_control` are available from including files. Clock and PCM constraint types are also expected through including context.

## Integration Points

The utility prototypes are consumed by FSL CPU DAI drivers and older machine drivers. Control macros are used directly in `fsl_sai.c` and `fsl_xcvr.c` timestamp control arrays. Rate and PLL helper declarations allow drivers to constrain advertised rates to what their clock tree can actually produce.

## Risks

The macros create compound literals stored through `private_value`, so they must only be used in static control initializers with lifetime that remains valid. Include order matters because this header does not include all ALSA and clock declarations itself. `DAI_NAME_SIZE` must match the buffer actually allocated by callers of `fsl_asoc_get_dma_channel`.

## Test/Build Signals

Build signals are compile-time: missing ALSA SoC declarations or changed control helper signatures will fail users of the macros. Runtime signals are indirect and include timestamp control access failing under runtime PM, incorrect control volatility/access flags, or legacy DMA platform-name truncation.
