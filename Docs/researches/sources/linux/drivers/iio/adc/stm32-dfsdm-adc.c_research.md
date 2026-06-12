# Research: sources/linux/drivers/iio/adc/stm32-dfsdm-adc.c

## Purpose
This file implements the IIO ADC and DMIC/audio frontend for STM32 DFSDM filters. It binds child `st,stm32-dfsdm-adc` and `st,stm32-dfsdm-dmic` platform devices to the common DFSDM core, configures DFSDM channels/filters, exposes raw ADC reads and sampling controls, and supports DMA-backed buffered capture for IIO and ASoC-style audio consumers.

## Important APIs/Data Structures
- `struct stm32_dfsdm_adc` is the per-IIO-device state: parent `struct stm32_dfsdm`, filter id, scan mask, oversampling/sample rate, optional legacy `iio_hw_consumer`, optional generic `iio_backend` array, DMA state, and optional audio buffer callback.
- `struct stm32_dfsdm_dev_data` selects ADC versus audio behavior through `type` and an `init` callback.
- `stm32_dfsdm_info_adc` and `stm32_dfsdm_info_audio` expose `read_raw`, `write_raw`, scan update, and FIFO watermark operations; ADC mode also validates STM32 timer/LPTIM hardware triggers.
- Exported functions `stm32_dfsdm_get_buff_cb()` and `stm32_dfsdm_release_buff_cb()` let a consumer register or clear the DMA period callback used by the audio path.
- Channel parsing supports both legacy properties (`st,adc-channels`, `st,adc-channel-*`) and generic child-node bindings with optional IIO backends.

## Control Flow
Probe gets the parent DFSDM core from `dev_get_drvdata(dev->parent)`, reads the filter id from `reg`, requests the filter IRQ, stores filter order/sync settings, then dispatches to `stm32_dfsdm_adc_init()` or `stm32_dfsdm_audio_init()`. ADC init computes default oversampling, allocates channels/backends, optionally requests DMA, sets up a triggered buffer, and enables hardware-triggered mode. Audio init builds one channel and requires DMA.

Direct raw reads claim direct mode, enable the hw consumer or backend if present, call `stm32_dfsdm_single_conv()`, then disable the helper device. Single conversion starts the global DFSDM core, enables regular end-of-conversion IRQ, configures and starts the conversion, waits on a completion filled by `stm32_dfsdm_irq()`, stops conversion, processes the sample, and stops the global core.

Buffered capture uses `stm32_dfsdm_postenable()` to enable hw consumers/backends, start the core, start cyclic DMA, and start conversions. DMA callbacks compute available bytes from DMA residue, process each scan with `stm32_dfsdm_process_data()`, push IIO samples for ADC mode, and call the private audio callback for DMIC mode. `stm32_dfsdm_predisable()` unwinds conversion, DMA, core, backends, and consumers.

## Dependencies
- Depends directly on the shared DFSDM definitions and exported core start/stop functions from `stm32-dfsdm.h` and `stm32-dfsdm-core.c`.
- Uses IIO core, triggered buffers, hardware consumers, IIO backend APIs, STM32 timer and LPTIM trigger identification helpers, DMA engine, regmap, platform IRQs, OF child population for audio DAI nodes, and completion-based IRQ synchronization.

## Integration Points
- Parent `stm32-dfsdm` platform driver supplies the common `struct stm32_dfsdm`, regmap, channel/filter arrays, clock-derived SPI master frequency, and runtime power management.
- Generic channel nodes can bind per-channel IIO backends via `devm_iio_backend_fwnode_get()`, while legacy bindings use an `iio_hw_consumer` SD modulator.
- Hardware trigger validation is limited to known STM32 timer/LPTIM trigger names; invalid trigger names are rejected before use.
- Audio/DMIC nodes are populated below the ADC child after IIO registration, and can consume the exported buffer callback interface.

## Risks
- Oversampling computation is exhaustive over large bounds and has many resolution/shift corner cases; wrong `st,filter-order`, SPI frequency, or sample frequency can make a configuration impossible.
- DMA callback bypasses normal IIO trigger flow for cyclic operation and must keep buffer position, residue, and callback sizes consistent.
- Error paths in `stm32_dfsdm_postenable()` only disable the hw consumer in the common failure label; backend enable failures before core start can leave already-enabled earlier backends unless carefully audited.
- `adc->backend` is allocated with `num_ch` entries but later loops use a NULL sentinel style; this relies on devm zeroing and may read one entry past the allocated array if every channel has a backend.
- The audio `dfsdm_adc_audio_set_spiclk()` contains an unconditional `dev_err()` trace on entry, which can be noisy for normal sysfs writes.

## Test/Build Signals
- Build coverage should include `stm32-dfsdm-adc` with DMA engine, IIO backend, IIO triggered buffers, and STM32 timer trigger symbols enabled.
- Runtime smoke tests should cover direct raw reads, oversampling/sample-frequency writes, single-channel DMA buffering, multi-channel injected buffering, timer-triggered scans, generic backend channels, and legacy SD-modulator channels.
- Suspend/resume should be tested with buffers active because the PM hooks explicitly predisable and postenable active buffers.
