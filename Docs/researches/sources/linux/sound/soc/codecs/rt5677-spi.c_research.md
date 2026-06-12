# Research: sources/linux/sound/soc/codecs/rt5677-spi.c

## Purpose
This file implements the SPI-side ASoC component for the RT5677 codec DSP. It provides a capture-only PCM interface that streams hotword/microphone samples from a DSP memory ring buffer over SPI, and it exports aligned SPI read/write helpers for other RT5677 code to access DSP address space and load firmware.

## Important APIs/data structures
Important constants define the transport and DSP buffer contract: `RT5677_SPI_BURST_LEN`, `RT5677_SPI_HEADER`, `RT5677_SPI_FREQ`, SPI command opcodes, `RT5677_BUF_BYTES_TOTAL`, `RT5677_MIC_BUF_ADDR`, `RT5677_MODEL_ADDR`, `RT5677_MIC_BUF_BYTES`, and `RT5677_MIC_BUF_FIRST_READ_SIZE`.

`struct rt5677_dsp` is the component runtime state. It stores the device pointer, delayed copy work, DMA mutex, active PCM substream, current ALSA DMA offset, bytes accumulated toward the next period, DSP mic-buffer read offset, and a `new_hotword` flag.

The exported helper APIs are `rt5677_spi_read()`, `rt5677_spi_write()`, `rt5677_spi_write_firmware()`, and `rt5677_spi_hotword_detected()`. Internal PCM/component callbacks include open, close, hw_params, hw_free, prepare, pointer, pcm_new, and component probe. Internal transport helpers include `rt5677_spi_select_cmd()` and `rt5677_spi_reverse()`.

## Control flow
Module registration creates an SPI driver named `rt5677spi`. `rt5677_spi_probe()` records the global SPI device pointer and registers one ASoC component plus one capture DAI. Component probe allocates `struct rt5677_dsp`, initializes its mutex and delayed work, and stores it as driver data.

PCM open installs fixed hardware capabilities: mmap-capable, interleaved, mono, 16-bit little-endian, 16 kHz capture with eight periods and a buffer up to `RT5677_BUF_BYTES_TOTAL`. `hw_params` records the active substream under `dma_lock`; `prepare` enables DSP VAD through the main `rt5677` codec component, resets DMA progress counters, and leaves streaming ready for a hotword. `close` cancels pending copy work and disables DSP VAD. `hw_free` clears the substream pointer.

When `rt5677_spi_hotword_detected()` is called, it marks `new_hotword` under `dma_lock` and schedules copy work immediately. The delayed work reads the DSP write pointer from `RT5677_MIC_BUF_ADDR`, initializes the read pointer to the prior `RT5677_MIC_BUF_FIRST_READ_SIZE` bytes on the first hotword, computes how many new bytes are present in the DSP circular buffer, copies them one PCM period at a time through `rt5677_spi_copy()`, calls `snd_pcm_period_elapsed()` whenever a period is filled, and reschedules itself after roughly one period of audio. Copying handles wraparound both in the DSP mic buffer and in ALSA's `runtime->dma_area`.

For raw SPI I/O, `rt5677_spi_read()` and `rt5677_spi_write()` validate global SPI availability and 4-byte address alignment, split requests into 32-bit or burst commands via `rt5677_spi_select_cmd()`, construct 5-byte command/address headers, reverse byte order per protocol word with `rt5677_spi_reverse()`, and serialize `spi_sync()` calls with the global `spi_mutex`.

## Dependencies
This file depends on Linux SPI, ASoC component/DAI/PCM APIs, workqueues, mutexes, firmware objects, ACPI/SPI device tables, and RT5677 codec state from `rt5677.h`. It directly calls into the main codec component by looking up component `"rt5677"` and invoking `rt5677_priv->set_dsp_vad()`. It includes `rt5677-spi.h` for exported declarations. Runtime operation requires a bound SPI device and the DSP firmware/buffer layout expected by the hard-coded DSP addresses.

## Integration points
The SPI driver binds to SPI ID `"rt5677"` and ACPI IDs `"10EC5677"` and `"RT5677AA"`. It registers an ASoC component named `rt5677spi` and a DAI whose registered name follows the SPI device because legacy DAI naming is enabled and only one DAI is registered. Other RT5677 code can call the exported SPI helpers for DSP memory access and firmware writes. Hotword detection code calls `rt5677_spi_hotword_detected()` to start buffered capture. The PCM side integrates with ALSA through managed vmalloc buffers, period callbacks, and component PCM operations.

## Risks
The file uses a single global `g_spi`, so it is effectively designed for one RT5677 SPI device; multiple devices or stale global state on unbind would be risky. `rt5677_spi_hotword_detected()` fetches driver data from `&g_spi->dev`, while component probe stores DSP state with `snd_soc_component_set_drvdata()`, so correctness depends on ASoC/device driver-data behavior outside this file. SPI access requires 4-byte aligned addresses and read lengths; misaligned callers receive errors. `rt5677_spi_select_cmd()` rounds burst sizes and writes may pad zeros, so firmware/data callers must tolerate padded trailing bytes. Copy work must coordinate correctly with PCM close and hw_free; the DMA mutex and `cancel_delayed_work_sync()` protect most paths, but unexpected substream absence stops streaming with an error. The scheduling delay is computed as integer seconds from one period of audio, which can be zero for normal small periods; that can cause immediate rescheduling rather than a timed period delay.

## Test/build signals
Build signals are successful compilation with `CONFIG_SND_SOC_RT5677_SPI`, SPI support, ASoC, and the main RT5677 codec objects. Probe tests should confirm ACPI/SPI matching, component and DAI registration, and proper failure propagation from `devm_snd_soc_register_component()`. Transport tests should exercise aligned reads/writes of 4-byte and burst-sized lengths, byte reversal, firmware writes with non-8-byte sizes, unavailable-SPI failures, and serialized concurrent access. PCM/runtime tests should open, prepare, trigger hotword detection, copy across DSP-buffer and DMA-buffer wraparound, observe period elapsed callbacks, and verify close cancels work and disables VAD.
