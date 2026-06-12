# Research: sources/linux/sound/soc/codecs/wcd939x.h

## Purpose

`wcd939x.h` is the local register and SoundWire interface header for the WCD939x codec family. It defines analog, digital, MBHC, RX/TX, interrupt, efuse, compander, DSD, and SoundWire constants consumed by `wcd939x.c` and related SoundWire support code, plus the shared SoundWire private structure and helper prototypes.

## Important APIs/Data Structures

- Register constants span the codec map from `WCD939X_BASE`/`WCD939X_ANA_PAGE` through `WCD939X_MAX_REGISTER`.
- Bit masks use `BIT()` and `GENMASK()` for named fields such as micbias enable/vout, RX supplies, HPH enable/reference bits, MBHC mechanical/electrical/zdet controls, digital clock gates, TX ADC modes, DMIC controls, PDM watchdog controls, interrupts, efuse ID fields, and path/compander controls.
- `enum wcd939x_tx_sdw_ports` and `enum wcd939x_rx_sdw_ports` name TX/RX SoundWire port groups.
- `enum wcd939x_tx_sdw_channels` and `enum wcd939x_rx_sdw_channels` name logical capture/playback channel IDs used by mixer controls and channel metadata.
- `struct wcd939x_sdw_priv` is the per-SoundWire-child state shared with the parent codec driver. It holds the SoundWire slave, stream config/runtime, per-port configs, channel metadata, port-enable bitmap, active port count, TX/RX role flag, parent pointer, slave IRQ domain, and regmap.
- `wcd939x_sdw_free()`, `wcd939x_sdw_set_sdw_stream()`, and `wcd939x_sdw_hw_params()` are exported when `CONFIG_SND_SOC_WCD939X_SDW` is enabled and stubbed to `-EOPNOTSUPP` otherwise.

## Control Flow

This header has no executable control flow, but it controls how the parent and SoundWire child implementations agree on register programming and stream setup. `wcd939x.c` uses the register macros in DAPM callbacks, controls, IRQ setup, MBHC calculations, probe/reset, and SoundWire clock/port programming. The SoundWire private structure lets the child side publish port/channel/regmap state that the parent consumes after component binding.

The conditional helper declarations create a build-time split: with SoundWire companion support enabled, DAI operations reach the actual helper implementations; without it, the parent can still compile but runtime DAI callbacks fail with `-EOPNOTSUPP`.

## Dependencies

- Includes `linux/soundwire/sdw.h` and `linux/soundwire/sdw_type.h` for SoundWire slave, stream, and port types.
- Relies on standard kernel bit macros such as `BIT()` and `GENMASK()`.
- Uses `struct wcd_sdw_ch_info`, which is expected from the wider WCD SoundWire support included by implementation files.
- Closely coupled to `wcd939x.c` register usage and the separate SoundWire implementation selected by `CONFIG_SND_SOC_WCD939X_SDW`.

## Integration Points

- `WCD939X_MAX_REGISTER` bounds the codec regmap/register space for companion code.
- SoundWire port/channel enums are used by ALSA controls to map user-visible switches to channel masks and port configs.
- `struct wcd939x_sdw_priv.regmap` is the TX SoundWire regmap that the parent codec binds as its register interface.
- `struct wcd939x_sdw_priv.slave_irq` receives the synthetic IRQ domain from the parent so SoundWire interrupt callbacks can drive regmap IRQ handling.
- The fallback inline helpers let code compile without SoundWire implementation support, while making unsupported operation explicit at runtime.

## Risks

- Register definitions are hardware-contract data. A wrong address or mask can silently program the wrong codec block.
- Several fields share closely named registers and duplicate-looking masks; maintenance changes should verify that each macro matches the datasheet bit layout.
- `WCD939X_MAX_SWR_PORTS` aliases RX maximum ports, so TX/RX port array sizing depends on RX being at least as large as TX.
- `port_enable` is sized by `WCD939X_MAX_SWR_CH_IDS`; controls using channel IDs beyond this size would corrupt state.
- The stubs returning `-EOPNOTSUPP` protect compilation but may be surprising if the parent codec is enabled without the SoundWire implementation.

## Test/Build Signals

- Compile coverage should catch missing SoundWire type definitions, missing `struct wcd_sdw_ch_info`, and mismatches between implementation prototypes and this header.
- Runtime signals for this header are indirect: successful register writes/read fields in `wcd939x.c`, valid SoundWire stream setup through the helpers, and correct IRQ/regmap behavior.
- Kconfig combinations should be checked both with and without `CONFIG_SND_SOC_WCD939X_SDW` to confirm the real helper and stub paths compile.
