# Research: sources/linux/sound/soc/fsl/imx-pcm-fiq.c

## Purpose
`imx-pcm-fiq.c` implements the FIQ-backed PCM path for older i.MX SSI audio. It allocates fixed buffers, installs an assembly FIQ handler, tracks position through FIQ registers, and uses an hrtimer to notify ALSA period completion.

## Important APIs/Data Structures
- `struct imx_pcm_runtime_data` stores period geometry, current byte offset, hrtimer, substream, and playback/capture atomics.
- `imx_pcm_fiq_init()` claims the FIQ, marks the SSI IRQ as FIQ, installs component operations, and adjusts DMA burst sizes for the FIQ handler.
- Component callbacks include open/close, hw_params, prepare, trigger, pointer, pcm_new, and pcm_free.
- External FIQ symbols from the SSI layer provide `imx_ssi_fiq_start/end`, buffer addresses, and base address.

## Control Flow
Open allocates runtime data, initializes the hrtimer, installs integer-period constraints, and applies fixed hardware limits. `hw_params` records period size/count and computes poll time. `prepare` seeds FIQ registers `ARM_r8` or `ARM_r9` with buffer end state. Trigger start/resume sets the stream active, starts the hrtimer, and enables the FIQ; stop/suspend clears active state and disables the FIQ when neither direction is active. The hrtimer reads FIQ registers for the current offset, calls `snd_pcm_period_elapsed()`, and re-arms itself.

## Dependencies
- Depends on ARM FIQ APIs, i.MX SSI FIQ assembly symbols, SSI register definitions, and fixed buffer size `IMX_SSI_DMABUF_SIZE`.
- Requires platform data in `struct imx_pcm_fiq_params` to provide IRQ, MMIO base, and DMA parameter pointers.

## Integration Points
- Exposed through `imx-pcm.h` when `CONFIG_SND_SOC_IMX_PCM_FIQ` is enabled.
- Registers an ASoC component for the owning SSI platform device.
- Cooperates tightly with `imx-ssi.h` and the SSI implementation that supplies FIQ globals.

## Risks
- FIQ register conventions are implicit; mismatches with assembly code break pointer tracking.
- Uses global `imx_pcm_fiq` and `ssi_irq`, limiting concurrent independent instances.
- `imx_pcm_fiq_exit()` is empty; cleanup mainly happens through component `pcm_free`.
- Timer-derived period notifications can drift if rate or period calculations overflow or if FIQ state is stale.

## Test/Build Signals
- Build requires ARM FIQ support and `CONFIG_SND_SOC_IMX_PCM_FIQ`.
- Runtime signals include successful `claim_fiq()`, fixed DMA buffer allocation, valid pointer progress, and period interrupts without DMAengine.
- Tests should cover playback, capture, simultaneous directions, pause/resume, and component removal.
