# Research: sources/linux/sound/soc/fsl/mpc5200_psc_i2s.c

## Purpose
`mpc5200_psc_i2s.c` configures an MPC5200 PSC in I2S mode and registers a CPU DAI backed by the common BestComm DMA platform. It supports I2S slave operation and selects PSC serial mode by sample format.

## Important APIs/Data Structures
- `PSC_I2S_RATES` advertises continuous rates because the external codec supplies the rate in slave mode.
- `PSC_I2S_FORMATS` supports S8 and big-endian 16/24/32-bit samples.
- DAI ops implement `hw_params`, `set_sysclk`, and `set_fmt`.
- `psc_i2s_dai[]` exposes `"mpc5200-psc-i2s.0"` for stereo playback/capture.

## Control Flow
Probe creates the common DMA platform, registers the I2S component/DAI, configures base SICR bits for I2S, and defaults to CODEC8 mode. If a `codec-handle` exists, it waits for frame-sync state transitions to work around DMA-mode errata, then enables PSC TX and RX. At hw_params, it maps ALSA sample format to the corresponding PSC `SIM_CODEC_*` mode and writes SICR. `set_sysclk()` accepts only clock input, and `set_fmt()` accepts only pure I2S format.

## Dependencies
- Depends on `mpc5200_dma.h`, MPC52xx PSC register definitions, OF, and ASoC core.
- Matches `"fsl,mpc5200-psc-i2s"` and `"fsl,mpc5200b-psc-i2s"`.

## Integration Points
- Uses `mpc5200_audio_dma_create()` for PCM services.
- Machine drivers bind to CPU DAI `"mpc5200-psc-i2s.0"`.
- Shares PSC register state with the common DMA layer.

## Risks
- Busy-wait loops on frame sync have no timeout.
- Only slave mode is accepted; master clock configurations fail.
- Probe failure after DMA creation does not explicitly destroy DMA state.

## Test/Build Signals
- Build requires MPC5200 PSC and BestComm DMA support.
- Runtime signals include successful DAI registration, correct SICR mode per sample format, and stereo playback/capture.
- Tests should cover all supported formats, invalid format/fmt/sysclk inputs, DT with and without `codec-handle`, and remove cleanup.
