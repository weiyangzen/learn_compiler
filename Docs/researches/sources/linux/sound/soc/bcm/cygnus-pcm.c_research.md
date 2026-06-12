# Research: sources/linux/sound/soc/bcm/cygnus-pcm.c

## Purpose
This file implements the PCM platform component for Broadcom Cygnus audio. It programs hardware ring buffers, handles DMA-related interrupts, reports ALSA PCM positions, manages stream interrupt masks, and exposes `cygnus_soc_platform_register()` for the Cygnus SSP driver.

## Important APIs and Data Structures
`cygnus_pcm_hw` describes the PCM capabilities: mmap interleaved S16_LE and S32_LE, period sizes from `PERIOD_BYTES_MIN` to 64 KiB, 2 to 8 periods, and a maximum 128 KiB buffer. The exported register/unregister APIs are `cygnus_soc_platform_register()` and `cygnus_soc_platform_unregister()`.

The central shared types come from `cygnus-ssp.h`. `struct cygnus_audio` holds the mapped audio register block, IRQ number, device pointer, and per-port `struct cygnus_aio_port` array. Each `cygnus_aio_port` stores playback and capture `struct ringbuf_regs` plus active substream pointers. `struct ringbuf_regs` stores register offsets and runtime period/buffer sizes for a selected hardware ring buffer.

The component driver `cygnus_soc_platform` provides `.open`, `.close`, `.prepare`, `.trigger`, `.pointer`, and `.pcm_new`.

## Control Flow
`cygnus_pcm_open()` retrieves the port object previously attached to the DAI by `cygnus_ssp_startup()`, installs hardware constraints, and records the substream pointer in the port. `cygnus_pcm_prepare()` maps a port number to a source or destination ring buffer register bank, computes buffer and period sizes from ALSA runtime state, and initializes hardware base, end, free/full mark, read pointer, and write pointer. Playback starts with the write pointer's top bit flipped to mark the buffer full; capture starts empty.

`cygnus_pcm_trigger()` enables or disables the per-stream interrupt path. Playback clears and unmasks ESR0, ESR1, and ESR3 status/masks, then unmasks R5 playback summary bits; capture uses ESR2 and ESR4. Stop and suspend set the corresponding ESR masks.

`cygnus_dma_irq()` reads the R5 interrupt status and dispatches to playback and capture handlers. Playback servicing filters ESR status through ESR mask registers, logs underflow sources, calls `cygnus_pcm_period_elapsed()` on freemark interrupts, clears ESR status, rearms freemark logic, and clears R5 summary bits. Capture follows the same pattern for overflow/fullmark and rearms fullmark logic. `cygnus_pcm_period_elapsed()` reports a period to ALSA and then forces playback buffers back to full or capture buffers back to empty by updating hardware ring pointers.

`cygnus_pcm_pointer()` reads the hardware playback read pointer or capture write pointer, masks off the high non-address bit, subtracts the base address, and converts the byte offset to frames.

## Dependencies
The implementation depends on Linux MMIO accessors, IRQ APIs, DMA mask setup, ALSA PCM/ASoC APIs, and `cygnus-ssp.h` for shared register-map structures and port limits. It assumes the SSP driver has mapped `cygaud->audio`, assigned `cygaud->irq_num`, initialized `portinfo`, and attached `cygnus_aio_port` instances as DAI DMA data before PCM callbacks run.

## Integration Points
`cygnus_soc_platform_register()` is called by `cygnus_ssp_probe()` after the SSP component and clocks are initialized. It requests a shared `cygnus-audio` IRQ and registers a PCM-only component. The PCM code and SSP code communicate through `snd_soc_dai_set_dma_data()`/`snd_soc_dai_get_dma_data()` and through the shared `cygnus_audio` port table.

## Risks
Interrupt handlers dereference `play_stream` or `capture_stream` for ports with ESR status; incorrect masking or a late interrupt after close could produce a null dereference. `configure_ringbuf_regs()` returns an error for invalid port mappings, but `cygnus_pcm_prepare()` does not check that return value before using the selected ring buffer. Pointer reporting assumes the ring base and current pointer are in the same hardware address space and that masking the high bit is always sufficient. The component uses a fixed 32-bit DMA mask, so platforms with different DMA constraints need scrutiny.

## Test and Build Signals
Build signals are successful compilation with `cygnus-ssp.h` and successful linkage to `cygnus_ssp.c`. Runtime signals include `cygnus_soc_platform_register()` successfully requesting the shared IRQ, ALSA streams accepting only 256-byte-aligned periods and buffers, period interrupts arriving through ESR3/ESR4, stable pointer increments, and no unexpected `IRQ_NONE` storms or underflow/overflow debug reports during normal playback/capture.
