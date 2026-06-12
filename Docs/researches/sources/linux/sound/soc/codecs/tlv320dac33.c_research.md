# Research: sources/linux/sound/soc/codecs/tlv320dac33.c

## Purpose

This file implements an I2C-only ASoC codec driver for the TI TLV320DAC33 stereo DAC. In addition to basic playback controls and DAPM routes, it manages the DAC33 internal FIFO modes, IRQ/workqueue-driven FIFO refill sequencing, cached register access while powered off, playback delay reporting, reset GPIO, and regulator-backed power sequencing.

## Important APIs/Data Structures

- `struct tlv320dac33_priv` stores synchronization primitives, work item, component pointer, supplies, active substream, reset GPIO, IRQ, reference clock, FIFO timing parameters, timestamps, FIFO state, I2C client, and a flexible register cache.
- `enum dac33_state` tracks `IDLE`, `PREFILL`, `PLAYBACK`, and `FLUSH` work states.
- `enum dac33_fifo_modes` supports bypass, mode 1, and mode 7.
- Low-level helpers `dac33_read()`, `dac33_write()`, `dac33_write16()`, and `dac33_write_locked()` implement manual I2C register access and cache updates.
- `dac33_dai_ops` implements startup, shutdown, hw_params, trigger, delay, sysclk, and format callbacks.
- `soc_component_dev_tlv320dac33` exposes component read/write, bias control, probe/remove, controls, widgets, and routes.

## Control Flow

I2C probe allocates private data plus register cache, initializes locks, sets defaults for burst divider and mode1 latency, records IRQ, acquires optional reset GPIO and three supplies, then registers the component and DAI. Component probe powers the chip briefly, reads ID registers, powers it off, requests IRQ if present, initializes the work item, and adds FIFO mode controls only when an IRQ is available.

Bias transition from off to standby hard-powers the chip and calls `dac33_init_chip()` to initialize core DAC registers and restore cached gain/output settings. Bias off hard-powers down the chip. DAPM pre-playback recalculates FIFO timing and calls `dac33_prepare_chip()`; DAPM post-playback disables digital clocks and DAC/oscillator bits.

`hw_params()` accepts only 44.1/48 kHz and 16-bit or 32-bit PCM, deriving FIFO size and burst rate. `dac33_prepare_chip()` performs a strict register sequence for oscillator setup, ASRC, FIFO mode, audio interface width, BCLK divider, and thresholds. PCM triggers schedule work for FIFO prefill or flush. The IRQ handler timestamps FIFO events and schedules work except in mode 7. `dac33_dai_delay()` estimates FIFO latency from timestamps and mode-specific timing.

## Dependencies

The driver depends on I2C SMBus/master-send APIs, IRQ handling, GPIO consumer APIs, regulator bulk APIs, ASoC/DAPM, ALSA PCM params, TLV controls, and register definitions from `tlv320dac33.h`. It does not use regmap; it maintains its own register cache.

## Integration Points

Machine drivers use the DAI named `"tlv320dac33-hifi"` for stereo playback, call `set_sysclk()` with `TLV320DAC33_MCLK` or `TLV320DAC33_SLEEPCLK`, select DAI format, and may expose FIFO mode control when IRQ is wired. DAPM routes connect `DACL`/`DACR`, analog bypass inputs, output amplifiers, and line outputs.

## Risks

Register access is manually cached and only writes hardware when `chip_power` is true, so cache coherency depends on all paths using the local helpers. FIFO delay math relies on timestamp ordering and IRQ/workqueue timing and can be inaccurate under scheduling latency. `dac33_prepare_chip()` comments state register order is strict; refactors may break hardware behavior even if writes look equivalent. Probe requests FIFO IRQ with non-devm `request_irq()` and frees it in component remove, so component lifetime must remain aligned with driver data. Only 44.1/48 kHz and 16/32-bit formats are accepted.

## Test/Build Signals

Build signals are successful I2C codec compilation. Runtime signals include successful supply enable/disable, ID register reads, optional IRQ request, DAPM playback preparation without oscillator calibration failure, valid FIFO mode changes only while idle, and stable playback delay reporting in modes 1 and 7.
