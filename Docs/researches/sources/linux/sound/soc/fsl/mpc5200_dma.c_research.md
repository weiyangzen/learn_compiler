# Research: sources/linux/sound/soc/fsl/mpc5200_dma.c

## Purpose
`mpc5200_dma.c` implements the ASoC PCM platform for MPC5200 PSC audio using BestComm DMA. It manages PSC FIFO setup, BestComm buffer descriptors, IRQs, ALSA trigger/pointer callbacks, and fixed PCM buffer allocation.

## Important APIs/Data Structures
- `struct psc_dma` and `struct psc_dma_stream` from `mpc5200_dma.h` are the central device and stream state.
- `psc_dma_bcom_enqueue_next_buffer()` prepares and submits the next period descriptor.
- IRQ handlers `psc_dma_status_irq()` and `psc_dma_bcom_irq()` collect underrun/overrun stats and advance period queues.
- Component callbacks implement open, close, trigger, pointer, and pcm_new.
- Exported `mpc5200_audio_dma_create()` and `mpc5200_audio_dma_destroy()` are used by PSC AC97/I2S DAI drivers.

## Control Flow
Create maps PSC registers, reads `cell-index`, allocates stream state, initializes BestComm RX/TX tasks for the PSC FIFO, resets PSC/FIFO state, requests the PSC status IRQ and both BestComm task IRQs, stores driver data, and registers the PCM component. On trigger start, it resets the relevant BestComm task, fills the descriptor queue with periods, enables DMA, marks the stream active, and enables PSC underrun/overrun interrupts as needed. BestComm IRQ processing dequeues completed descriptors, enqueues replacements, advances `period_current`, and notifies ALSA. Trigger stop disables and resets the task. Destroy releases tasks, IRQs, and private data.

## Dependencies
- Depends on Freescale BestComm APIs, MPC52xx PSC register definitions, OF address/IRQ helpers, and ASoC PCM component APIs.
- Requires PSC DT nodes with `reg`, IRQ, and `cell-index`.

## Integration Points
- Called by `mpc5200_psc_ac97.c` and `mpc5200_psc_i2s.c` to provide the PCM platform.
- Exposes a component named `"mpc5200_dma"` to ASoC links.
- Uses PSC registers shared with the DAI mode drivers.

## Risks
- Private data is allocated with `kzalloc_obj()` and not devm-managed; every failure path must free correctly.
- BestComm queue state and ALSA ring-buffer state can diverge if enqueue is attempted when the queue is full.
- Interrupt request return codes are ORed together, which can obscure the specific failing IRQ.
- No pause/resume trigger commands are handled.

## Test/Build Signals
- Build requires MPC52xx, BestComm, OF, and ASoC support.
- Runtime signals include BestComm IRQs firing, ALSA pointer advancing by periods, and underrun/overrun counters changing only on error.
- Tests should include playback/capture start-stop cycles, buffer wraparound, IRQ cleanup on remove, and AC97/I2S callers.
