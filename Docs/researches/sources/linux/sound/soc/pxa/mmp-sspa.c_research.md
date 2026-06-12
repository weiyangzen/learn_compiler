# Research: sources/linux/sound/soc/pxa/mmp-sspa.c

## Purpose
This file implements the Marvell MMP SSPA ASoC DAI and PCM component. It programs separate RX/TX SSPA register windows, configures I2S timing, manages clocks/runtime PM, and optionally registers a dmaengine PCM backend for DT systems.

## Important APIs/data structures
`struct sspa_priv` stores TX/RX bases, DMA data, clocks, running count, and cached serial/control register values. DAI ops include startup, shutdown, trigger, hw_params, set_sysclk, set_pll, and set_fmt. `mmp_pcm_hardware[]` and `mmp_pcm_config` define the DT dmaengine PCM constraints.

## Control flow
Probe maps RX/TX resources differently for DT and non-DT platforms, obtains clocks, initializes DMA addresses/bursts, registers dmaengine PCM for DT, registers the ASoC component/DAI, enables runtime PM, and prepares the audio clock. Startup enables sysclk/bitclk; `set_fmt` caches master/slave, polarity, and I2S delay bits; `hw_params` writes sample size, frame width, period fields, and sets bitclk for DT; trigger enables RX always and TX for playback, with `running_cnt` keeping RX active while any stream runs.

## Dependencies
The file depends on ASoC, dmaengine PCM, PXA2xx-lib headers, MMIO access, clocks, runtime PM, and local `mmp-sspa.h`.

## Integration points
OF compatible `marvell,mmp-sspa` is supported; non-DT platform resources use a single IO resource with TX at offset `0x80`. Machine drivers connect to this DAI and may use legacy clock APIs when not DT.

## Risks
Startup ignores return values from `clk_prepare_enable()`, so failed clock enables may be detected only later. `running_cnt` is not guarded by a lock in the trigger path. DT and non-DT clock ownership differs, making remove/error unwinding sensitive.

## Test/build signals
Build requires `CONFIG_SND_MMP_SOC_SSPA` and generic dmaengine PCM. Runtime tests should validate DT and legacy probe paths, mono/stereo and 8/16/24/32-bit formats, RX-always-on trigger behavior, mmap with noncached pages, and audio clock cleanup on remove.
