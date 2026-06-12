# Research: sources/linux/sound/soc/fsl/mpc5200_psc_ac97.c

## Purpose
`mpc5200_psc_ac97.c` configures an MPC5200 PSC in AC97 mode and registers analog and digital AC97 CPU DAIs. It also supplies AC97 bus read/write/reset operations backed by PSC registers and uses the common MPC5200 DMA platform.

## Important APIs/Data Structures
- Static `psc_dma` stores the single AC97 controller state used by AC97 bus ops.
- `psc_ac97_ops` implements AC97 read, write, cold reset, and warm reset.
- DAI ops include analog hw_params/trigger/probe and digital hw_params.
- `psc_ac97_dai[]` exposes `"mpc5200-psc-ac97.0"` for analog playback/capture and `"mpc5200-psc-ac97.1"` for SPDIF playback.
- `psc_ac97_of_probe()` creates DMA, registers AC97 ops, registers DAIs, and programs PSC AC97 mode.

## Control Flow
Probe calls `mpc5200_audio_dma_create()`, installs AC97 bus ops, registers two DAIs, stores the common `psc_dma`, disables interrupts, writes SICR for AC97 mode, and clears active slots. AC97 read/write operations lock the PSC, wait for command readiness, access `ac97_cmd`/`ac97_data`, and validate readback. Cold reset toggles board GPIO reset, notifies PSC reset, enables RX/TX, waits, then issues warm reset. Analog hw_params computes slot bits from channels and stream direction; trigger start/stop sets or clears those bits in `ac97_slots`.

## Dependencies
- Depends on MPC52xx PSC registers, board reset helper `mpc5200_psc_ac97_gpio_reset()`, AC97 core, and common `mpc5200_dma.h`.
- Matches `"fsl,mpc5200-psc-ac97"` and `"fsl,mpc5200b-psc-ac97"`.

## Integration Points
- Provides CPU DAI names consumed by `pcm030-audio-fabric.c`.
- Shares PCM component and PSC state from `mpc5200_dma.c`.
- Registers global AC97 bus ops through `snd_soc_set_ac97_ops()`.

## Risks
- ALSA AC97 supports only one device, reflected by static `psc_dma`; multiple instances are not safe.
- Probe error paths after DMA creation do not always destroy the DMA state.
- Read/write polling uses fixed timeouts and returns `-ENODEV` through an unsigned short read path.

## Test/Build Signals
- Build requires MPC52xx PSC, AC97, and common DMA support.
- Runtime signals include successful AC97 codec enumeration, slot enable changes on trigger, and playback/capture through analog and SPDIF DAIs.
- Tests should cover cold/warm reset, register read/write, mono/stereo slot selection, and remove cleanup.
