# Research: sources/linux/sound/soc/codecs/pcm186x.h

## Purpose
This header defines the PCM186x shared interface and register model used by transport wrappers and the core codec driver. It captures variant IDs, supported PCM capabilities, paged register addresses, bit masks, and the exported probe/regmap symbols.

## Important APIs/data structures
- `enum pcm186x_type` identifies PCM1862, PCM1863, PCM1864, and PCM1865.
- `PCM186X_RATES` and `PCM186X_FORMATS` advertise 8 kHz to 192 kHz and 16/20/24/32-bit little-endian capture formats.
- `PCM186X_PAGE_BASE()`, `PCM186X_PAGE_LEN`, and `PCM186X_PAGE` define the paged register addressing scheme.
- Register macros cover PGA, ADC input muxing, PCM/TDM format, clock dividers, PLL, signal detection, interrupts, power/status, memory map access, oscillator, mic bias, and trim.
- Bitfield macros define word lengths, format modes, TDM channel selection, clock source/provider control, PLL lock/enable, power states, and status bits.
- `extern const struct regmap_config pcm186x_regmap` and `pcm186x_probe()` are the public interface for bus drivers.

## Control flow
The header has no runtime control flow. It shapes control flow in the C files by defining which registers are writable or volatile, how page selection works, and what values DAI setup routines write for word length, TDM mode, clocking, and power.

## Dependencies
It includes Linux PM and regmap headers and relies on ALSA format/rate macros and bit helpers being available through users of the header. It is consumed by the PCM186x core and SPI wrapper in this work item.

## Integration points
Wrappers use the exported regmap config and probe signature. The core uses the register constants for ALSA controls, DAPM widgets, DAI operations, and power transitions. The register address scheme integrates with regmap range configuration in `pcm186x.c`.

## Risks
Because the header encodes virtual register addresses across pages, any incorrect page base or max-register value can break regmap paging globally. The enum values are used as driver data in bus ID tables, so changing their order would affect variant selection. Some bitfield names mirror datasheet terms and require care when adding formats or clock modes.

## Test/build signals
Build signals are successful inclusion by `pcm186x.c` and `pcm186x-spi.c` without missing ALSA/regmap definitions. Runtime validation is indirect: correct regmap page switching, valid DAI register writes, and expected variant control exposure all depend on this header.
