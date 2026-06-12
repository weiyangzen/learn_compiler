# Research: sources/linux/sound/aoa/soundbus/i2sbus/pcm.c

## Purpose
`pcm.c` implements ALSA PCM support for Apple AOA I2S soundbus devices. It negotiates codec transfer capabilities, creates playback/capture streams, programs I2S clocks and DBDMA rings, handles stream triggers, services DMA interrupts, and attaches/detaches codec drivers.

## Important APIs/Data Structures
- `i2sbus_playback_ops` and `i2sbus_record_ops` provide ALSA PCM callbacks.
- `clock_and_divisors()` selects a hardware clock source plus MCLK/SCLK divisors for a rate and codec bus/sysclock factors.
- `i2sbus_pcm_open()`, `i2sbus_pcm_prepare()`, `i2sbus_pcm_trigger()`, and `i2sbus_pcm_pointer()` implement common stream behavior.
- `handle_interrupt()` advances DBDMA periods, corrects frame-count drift, detects graceful stop branches, and calls `snd_pcm_period_elapsed()`.
- `i2sbus_attach_codec()` and `i2sbus_detach_codec()` manage `codec_info_item` entries, ALSA PCM creation, substream setup, and module/device references.
- PM helpers `i2sbus_wait_for_stop_both()` and `i2sbus_pcm_prepare_both()` support the core suspend/resume path.

## Control Flow
Open intersects all attached codec transfer formats/rates, filters rates through valid clock divisor calculations, applies duplex constraints when the opposite direction is active, and calls codec `open()` callbacks. Prepare builds a circular DBDMA command ring with a stop branch, validates duplex format/rate, selects 16-bit or 24-bit transport settings, asks codecs to prepare, stops clocks if registers need reprogramming, writes serial format/data word registers, restarts clocks, and marks the direction active.

Start/resume triggers notify codecs, program DBDMA branch selection and command pointer, snapshot the I2S frame counter, and set RUN. Stop/suspend sets the S0 bit for a graceful branch to the stop command and notifies codecs. IRQ handling consumes completed command statuses, updates period/frame accounting, completes any stop waiter, and reports elapsed periods outside the spinlock.

## Dependencies
- ALSA PCM core, managed DMA buffer helpers, and PCM constraints.
- PowerMac DBDMA register definitions.
- `i2sbus_dev`, register macros, and control helpers from local headers.
- Generic soundbus codec contracts from `soundbus.h`.

## Integration Points
- Codec drivers provide `transfer_info`, `usable`, `prepare`, `start`, `stop`, `switch_clock`, and PM callbacks.
- ALSA card owners must set `soundbus_dev.pcmname` and `pcmid` before codec attachment.
- `core.c` wires TX/RX IRQs to `i2sbus_tx_intr()` and `i2sbus_rx_intr()`.

## Risks
- Scatter/gather DMA is not supported; the driver uses one managed contiguous buffer.
- ALSA stream creation is forced for both directions due to registration timing constraints.
- Multiple codecs must have identical `sysclock_factor` and `bus_factor`.
- Graceful stop relies on DBDMA status bits and has timeout/fallback logic.
- Shared I2S transport prevents mixed duplex rate or format.

## Test/Build Signals
- Build requires ALSA PCM and macio/DBDMA support.
- Runtime tests should exercise open/prepare/start/stop for playback and capture, duplex with matching parameters, and rejection of mismatched duplex settings.
- Useful failure signals include `i2sbus_wait_for_stop: timed out`, DMA stop timeout logs, and `-EINVAL` from unsupported rate/format combinations.
