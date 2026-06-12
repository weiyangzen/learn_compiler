# Research: sources/linux/sound/soc/stm/stm32_i2s.c

## Purpose
`stm32_i2s.c` implements the STM32 SPI/I2S ASoC DAI. It provides playback and capture with DMAengine PCM, programs I2S protocol/format/clock registers through regmap, optionally exposes an MCLK provider, and handles underrun/overrun IRQs.

## Important APIs/Data Structures
- `struct stm32_i2s_data` stores regmap, platform data, DAI driver, TX/RX DMA data, clocks, MMIO addresses, locks, MCLK/divider state, DAI format, reference count, and clock-rate callbacks.
- `struct stm32_i2s_conf` selects regmap config and optional parent-clock acquisition behavior per compatible.
- `struct stm32_i2smclk_data` implements a child MCLK clock with `mclk_ops`.
- DAI ops include `.set_sysclk`, `.set_fmt`, `.startup`, `.hw_params`, `.trigger`, `.shutdown`, and `.probe`.
- `stm32_h7_i2s_regmap_conf` defines readable, writable, volatile, and cached registers.

## Control Flow
Probe allocates state, parses device tree resources/clocks/reset/IRQ, creates the DAI, initializes regmap over `pclk`, registers DMAengine PCM and the ASoC component, switches the SPI block into I2S mode, validates hardware capability registers when present, and enables runtime PM. `set_fmt` programs I2S/left/right/DSP_A protocol, inversion, and master/slave mode. `set_sysclk` optionally sets and enables MCLK in master mode. `hw_params` configures data length, channel length, master/slave mode, FIFO threshold, and master clock dividers. Trigger start enables DMA, enables and starts I2S, clears flags, updates full-duplex refcount, and enables underrun/overrun/frame-error IRQs; trigger stop disables stream IRQs and turns off the block when the refcount reaches zero. The ISR clears status and stops the active substream on XRUN.

## Dependencies
The driver depends on common clock and clock-provider APIs, regmap MMIO, reset controls, PM runtime/system sleep, DMAengine PCM, ASoC DAI APIs, and compatible data for `st,stm32h7-i2s` or `st,stm32mp25-i2s`.

## Integration Points
Machine drivers configure the DAI through standard ASoC format/sysclk/hw_params callbacks. DMAengine PCM receives TX/RX FIFO addresses from DAI probe. Device tree may expose `#clock-cells`, in which case this driver registers an MCLK provider for codecs. H7-style instances can use separate `x8k` and `x11k` parent clocks; MP25-style instances use exclusive clock-rate management.

## Risks
Clock ownership is complex: MCLK, parent rate exclusivity, startup clock enable, and shutdown release paths must stay balanced. Full-duplex refcounting protects shared enable/disable but relies on trigger pairing. Only non-DSP formats are constrained to two channels at startup; DSP_A has broader channel implications that need machine-driver validation. Error IRQ handling tracks only one `substream` pointer despite full-duplex support.

## Test/Build Signals
Build with `CONFIG_SND_SOC_STM32_I2S`. Runtime tests should cover master/slave operation, I2S/MSB/LSB/DSP_A formats, S16/S32 playback and capture, MCLK provider use, 8 kHz and 11.025 kHz rate families, full-duplex start/stop, suspend/resume regcache sync, and IRQ-induced XRUN behavior.
