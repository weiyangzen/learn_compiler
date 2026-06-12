# Research: sources/linux/drivers/iio/adc/nxp-sar-adc.c

## Purpose

This file implements the NXP S32G2 SAR-ADC IIO driver. It supports eight 12-bit voltage channels, direct single-channel reads, sample-frequency configuration, interrupt-driven triggered buffering, and software buffering through cyclic DMA.

## Important APIs/Data Structures

- `struct nxp_sar_adc` stores MMIO/physical base, current direct-read channel/value, reference voltage, saved PM state, clock, DMA channel/buffer, completion, spinlock, active buffered channel list, and IIO scan buffer.
- `struct nxp_sar_adc_data` provides model name and reference voltage.
- `nxp_sar_adc_iio_channels[]` defines eight voltage channels plus a soft timestamp at index 32.
- `nxp_sar_adc_read_channel()` enables one channel, starts one conversion, waits for completion, and disables hardware again.
- `nxp_sar_adc_buffer_postenable()` configures active channels and chooses DMA software buffering or IRQ-triggered buffering.
- `nxp_sar_adc_dma_cb()` drains cyclic DMA samples into IIO buffers.

## Control Flow

Probe maps registers, requests the ADC IRQ, enables the clock, initializes completion/spinlock, assigns IIO metadata, writes documented default register values, runs calibration, allocates a coherent DMA buffer, sets up a triggered buffer, and registers the device. Direct raw reads claim direct mode, enable the selected channel and IRQ, power up the ADC, start a one-shot conversion, wait up to 100 ms for the ISR to read the channel data and complete, stop conversion, then disable channel/IRQ/power. Buffered mode enables all active scan channels and powers the ADC; software-buffer mode requests the `rx` DMA channel, enables DMA registers, starts cyclic DMA, and starts chain conversion, while trigger mode enables IRQ collection and starts conversions from the trigger handler.

## Dependencies

- Platform MMIO resource and IRQ.
- Clock framework.
- DMAengine and coherent DMA allocation for software buffering.
- IIO direct mode, triggered buffer, and trigger consumer APIs.
- OF compatible `nxp,s32g2-sar-adc`.

## Integration Points

The driver exports sample-frequency reads/writes by mapping requested frequency to the conversion timing register. Its active scan mask maps directly onto the lower eight normal conversion mask bits. DMA mode uses the physical channel data register address of the first buffered channel and relies on source port windowing/maxburst to read multiple channels.

## Risks

- Calibration failure is logged through `dev_err_probe()` but does not abort probe, so hardware can register after failed calibration.
- DMA buffering has several race-sensitive pieces: residue-based head calculation, channel-count alignment, and coherent buffer synchronization.
- `write_raw` sample-frequency calculation can underflow before clamp if users request an unsupported high frequency.
- The timestamp channel is declared at 32 while only eight real channels are supported, so scan-mask assumptions must remain aligned with IIO expectations.
- Direct reads and buffers rely on `iio_device_claim_direct()` and IIO buffer state to avoid concurrent hardware use.

## Test/Build Signals

Build with IIO triggered buffers, DMAengine, clocks, and platform support. Runtime tests should include direct raw/scale/sample-frequency reads, sample-frequency writes with low/high values, calibration logging, triggered-buffer capture, software DMA buffer capture, DMA teardown on buffer disable, suspend/resume restoring clock and timing, and timeout behavior when the end-of-chain interrupt is absent.
