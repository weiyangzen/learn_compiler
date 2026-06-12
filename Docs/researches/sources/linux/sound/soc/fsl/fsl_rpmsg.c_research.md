# Research: sources/linux/sound/soc/fsl/fsl_rpmsg.c

## Purpose

`fsl_rpmsg.c` implements an ASoC CPU DAI front end for NXP remote-processor audio paths using RPMsg-backed PCM infrastructure. It exposes playback/capture capabilities, applies SoC-specific rate/format masks, sizes DMA buffers for normal or low-power audio, manages optional clocks, and switches master-clock PLL parents by audio sample-rate family.

## Important APIs/Data Structures

- `fsl_rpmsg_rates` and `fsl_rpmsg_rate_constraints` define KNOT-style explicit supported rates used at stream startup.
- `fsl_rpmsg_hw_params()` selects the 8 kHz or 11.025 kHz PLL parent when possible and enables `mclk` per stream.
- `fsl_rpmsg_hw_free()` disables `mclk` when the stream releases it.
- `fsl_rpmsg_startup()` applies the explicit rate constraint list.
- `fsl_rpmsg_dai` defines symmetric playback/capture with up to 32 channels and is cloned in probe for per-device mutation.
- `struct fsl_rpmsg_soc_data` instances define rates/formats for i.MX7ULP, i.MX8M variants, i.MX93, and i.MX95.
- Runtime PM hooks manage optional `ipg` and `dma` clocks.

## Control Flow

Probe clones the static DAI template, allocates private state, applies OF match data to playback/capture rates and formats, reads `fsl,rpmsg-channel-name` or defaults to `rpmsg-audio-channel`, adjusts capture capabilities for `rpmsg-micfil-channel`, chooses large low-power-audio buffer sizes when `fsl,enable-lpa` is present, obtains optional clocks, enables runtime PM, and registers the component/DAI.

At stream startup ALSA receives the explicit rate list. During `hw_params`, the driver walks up from `mclk` to find a current PLL parent matching `pll8k` or `pll11k`, selects the PLL based on whether the rate is a multiple of 8 kHz, switches the parent if needed, and enables `mclk` once per stream direction. `hw_free` reverses the stream bit and disables `mclk`. Runtime resume/suspend enable and disable `ipg` and `dma` clocks.

## Dependencies

The driver depends on Linux clocks, clock-provider helpers, DMAengine headers, runtime PM, OF matching, RPMsg headers, ALSA SoC/PCM APIs, `fsl_rpmsg.h`, and `imx-pcm.h` for default DMA buffer sizing.

## Integration Points

- Device tree compatibles map SoC data for i.MX7ULP, i.MX8MM/MN/MP/ULP, i.MX93, and i.MX95.
- `fsl,rpmsg-channel-name` controls the CPU DAI name and lets RPMsg machine cards bind to the proper channel.
- `fsl,enable-lpa` changes preallocated playback/capture buffer sizes for low-power audio.
- Optional clocks are named `ipg`, `mclk`, `dma`, `pll8k`, and `pll11k`.
- Removal unregisters an optional card platform device stored in private state.

## Risks

Clock-parent switching mutates the parent of the clock just below the discovered PLL and warns rather than failing hard on parent-set errors. The rate-family test uses division side effects on a `u64` copy of the rate; clarity matters because 11.025 kHz-family rates should select `pll11k`. `mclk_streams` is not protected by a lock, so concurrent stream transitions rely on ALSA serialization. This snapshot shows an extra closing brace after SoC-data application in probe, making build validation important.

## Test/Build Signals

Build signals include RPMsg, ASoC, clock, runtime PM, and i.MX PCM headers. Runtime signals include successful OF match, expected DAI naming, correct SoC format/rate masks, correct buffer size selection for LPA, `mclk` enable/disable pairing across playback and capture, PLL parent warnings absent for supported clock trees, and runtime PM clock toggling without leaks.
