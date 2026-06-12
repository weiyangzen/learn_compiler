# Research: sources/linux/sound/soc/codecs/wcd937x.h

## Purpose

This header is the register map and shared interface contract for the WCD937x codec driver pair. It defines analog/digital register addresses, bit masks, SoundWire port/channel identifiers, IRQ identifiers, shared private SoundWire state, and exported SoundWire helper prototypes used by `wcd937x.c` and `wcd937x-sdw.c`.

It is not a standalone implementation file. Its main job is to keep the platform codec and SoundWire slave driver synchronized on register addresses, channel numbering, stream helper availability, and interrupt numbering.

## Important APIs/Data Structures

- Register definitions cover the WCD937x analog page starting near `WCD937X_BASE_ADDRESS`, MBHC registers, micbias registers, Class-H/flyback/RX path controls, digital clock/path controls, SoundWire test controls, interrupt status/mask/clear/level registers, GPIO/debug registers, and efuse registers.
- Bit masks define important fields such as MBHC mechanical/electrical detection, micbias enable and voltage, ramp controls, headphone PA ground controls, gain source selection, PDM watchdog control bits, moisture polling, and interrupt register bits.
- `WCD937X_MAX_REGISTER` anchors the regmap maximum to `WCD937X_DIGITAL_EFUSE_REG_31`.
- SoundWire topology constants include `WCD937X_MAX_MICBIAS`, `WCD937X_MAX_SWR_CH_IDS`, and `WCD937X_SWRM_CH_MASK(ch_idx)`.
- `enum wcd937x_tx_sdw_ports` names TX ports for ADC1, ADC2/ADC3, DMIC0-3 plus MBHC, and DMIC4-6.
- `enum wcd937x_rx_sdw_ports` names RX ports for headphone, Class-H, compander, line-out, and DSD paths.
- `struct wcd937x_sdw_priv` is the state shared between the SoundWire driver and the ASoC component. It stores the slave pointer, stream config/runtime, per-port configs, channel info pointer, port enable flags, master channel map, active/total port counts, TX/RX role flag, backlink to the codec private state, slave IRQ domain, and optional regmap.
- Function prototypes expose `wcd937x_sdw_free()`, `wcd937x_sdw_set_sdw_stream()`, and `wcd937x_sdw_hw_params()` when `CONFIG_SND_SOC_WCD937X_SDW` is enabled; otherwise inline stubs return `-EOPNOTSUPP`.
- The anonymous IRQ enum defines all regmap IRQ indexes consumed by `wcd937x.c`.
- `enum wcd937x_tx_sdw_channels` and `enum wcd937x_rx_sdw_channels` define logical channel IDs used by ALSA controls and SoundWire channel maps.

## Control Flow

The header participates in control flow by fixing numeric relationships. `wcd937x-sdw.c` uses the SoundWire port/channel enums to populate channel info tables, uses register constants in the regmap defaults/access callbacks, and uses interrupt status constants in the SoundWire interrupt callback. `wcd937x.c` uses the same constants to issue register updates, create controls, define DAPM widgets/routes, initialize regmap IRQs, and manipulate SoundWire channel masks.

Compile-time control flow is also present through the `CONFIG_SND_SOC_WCD937X_SDW` guard. When the SoundWire helper implementation is not built, codec-side callers see stub functions returning `-EOPNOTSUPP`, allowing the platform driver to compile while making runtime stream setup unsupported.

## Dependencies

- Linux SoundWire headers provide `struct sdw_slave`, `struct sdw_stream_config`, `struct sdw_stream_runtime`, `struct sdw_port_config`, and `SDW_MAX_PORTS`.
- Common WCD definitions from `wcd-common.h` provide `struct wcd_sdw_ch_info`, common channel macros, micbias request constants, Class-H modes, and MBHC-related values used by the C files.
- Linux bit macros such as `BIT()` and `GENMASK()` are used throughout the register field definitions.
- ASoC types in the function prototypes are pulled indirectly by implementation users for `snd_pcm_substream`, `snd_pcm_hw_params`, and `snd_soc_dai`.

## Integration Points

- `wcd937x.c` depends on the IRQ enum indexes matching `wcd937x_irqs[]` order and the digital interrupt register layout.
- `wcd937x-sdw.c` depends on the port/channel enums matching the hardware data port tables and ALSA control indices in `wcd937x.c`.
- Device tree channel mapping uses `WCD937X_SWRM_CH_MASK()` to translate one-based master channel IDs into bit masks.
- The regmap configuration in `wcd937x-sdw.c` uses `WCD937X_MAX_REGISTER` and the register address table from this header.
- Conditional stubs make the platform codec driver's dependency on the SoundWire helper explicit at build and runtime.

## Risks

- `WCD937X_MICB_DISABLE`, `WCD937X_MICB_ENABLE`, and `WCD937X_MICB_PULL_UP` are defined twice with the same values in the micbias section. This is currently benign but can trigger maintenance mistakes if one copy changes.
- `WCD937X_AUXPA_CLK_EN_MASK` is also defined twice with the same value.
- The TX and RX channel enums must remain aligned with the static channel info arrays and mixer control register fields. Reordering without updating those tables would silently route controls to the wrong SoundWire channels.
- `WCD937X_SWRM_CH_MASK(ch_idx)` assumes one-based channel indices. A zero channel value from firmware would shift by a negative amount.
- `struct wcd937x_sdw_priv.port_config` is sized by `WCD937X_MAX_SWR_PORTS`, the RX maximum of five. Current TX max is four, but future TX expansion would require revisiting this shared sizing.
- The inline stubs return `-EOPNOTSUPP`; call sites need to handle that path cleanly if the SoundWire helper is disabled.

## Test/Build Signals

- Header correctness is mainly validated by building `wcd937x.c` and `wcd937x-sdw.c` together with `CONFIG_SND_SOC_WCD937X_SDW` enabled and disabled.
- A successful enabled build confirms the prototypes match the exported implementations and that all register/enum names used by both C files resolve.
- A successful disabled build confirms the inline stubs satisfy codec-side references.
- Runtime validation should focus on register access correctness, interrupt index mapping, SoundWire control-to-channel mapping, and firmware channel map handling because those are the places where header constants directly affect behavior.
