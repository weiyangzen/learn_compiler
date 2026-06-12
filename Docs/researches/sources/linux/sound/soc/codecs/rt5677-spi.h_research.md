# Research: sources/linux/sound/soc/codecs/rt5677-spi.h

## Purpose
This header declares the RT5677 SPI helper interface used by RT5677 codec code to access DSP memory, write firmware, and notify the SPI PCM bridge about hotword detection. It also provides no-op/error inline stubs when the SPI support option is not enabled.

## Important APIs/data structures
The API consists of four functions:

- `rt5677_spi_read(u32 addr, void *rxbuf, size_t len)` reads DSP address space into a caller buffer.
- `rt5677_spi_write(u32 addr, const void *txbuf, size_t len)` writes caller data to DSP address space.
- `rt5677_spi_write_firmware(u32 addr, const struct firmware *fw)` writes a firmware blob to DSP address space.
- `rt5677_spi_hotword_detected(void)` notifies the SPI component that the DSP detected a hotword and should start or continue capture copying.

There are no data structures in this header. The conditional compilation block is the central contract: real declarations are visible when `CONFIG_SND_SOC_RT5677_SPI` is enabled, while static inline fallbacks return `-EINVAL` for data-transfer calls and do nothing for hotword notification when it is disabled.

## Control flow
The header does not implement runtime control flow when SPI support is enabled; it exposes declarations implemented by `rt5677-spi.c`. When SPI support is disabled, call sites compile against local inline stubs. Those stubs short-circuit SPI-dependent operations by returning `-EINVAL` or ignoring hotword notifications, allowing shared RT5677 code to build without the SPI transport.

## Dependencies
The function signatures depend on kernel integer and size types and on `struct firmware`, normally supplied by including kernel headers in the consuming source. The behavior depends on the Kconfig symbol `CONFIG_SND_SOC_RT5677_SPI`. The real implementations depend on the companion source file `rt5677-spi.c`; disabled builds depend only on the inline fallback definitions.

## Integration points
This header is the compile-time boundary between the main RT5677 codec logic and the optional SPI DSP transport. Firmware-loading paths can call `rt5677_spi_write_firmware()`, lower-level DSP access paths can call `rt5677_spi_read()` and `rt5677_spi_write()`, and voice-trigger/hotword code can call `rt5677_spi_hotword_detected()` without locally knowing whether the SPI component is built.

## Risks
When SPI support is disabled, transfer calls fail with `-EINVAL`; callers must treat that as an unavailable transport rather than a malformed request if the same code is used in non-SPI builds. The header does not document alignment, length, or address-range requirements; those are enforced in the implementation, so callers using only this header can still pass invalid buffers or unaligned addresses. The hotword fallback silently does nothing, which is convenient for optional builds but can hide missing SPI support during feature validation.

## Test/build signals
Build both configurations. With `CONFIG_SND_SOC_RT5677_SPI=y` or module-enabled, consumers should link to the exported implementations from `rt5677-spi.c`. With the option disabled, consumers should still compile and receive `-EINVAL` from read/write/firmware calls while hotword notifications have no effect. Runtime tests should verify callers handle the disabled-transport return path and that enabled builds propagate actual SPI helper errors.
