# Research: sources/linux/sound/soc/codecs/wcd938x.h

## Purpose

`wcd938x.h` is the shared WCD938x codec contract used by the platform codec driver and its SoundWire helper implementation. It defines the complete WCD938x CSR register address map, important bit masks and field values, RX/TX SoundWire port and channel identifiers, the SoundWire-side private structure, and the exported helper prototypes that the parent ASoC codec uses for stream setup and teardown.

The header is mostly declarative. It does not implement codec behavior except for fallback inline stubs when the WCD938x SoundWire helper is not enabled.

## Important APIs/Data Structures

- Register constants begin at `WCD938X_BASE_ADDRESS` and cover analog pages, MBHC, micbias, TX ADC front-end, class-H/flyback, RX headphone/ear/AUX paths, digital CDC, SoundWire control, DMIC, interrupt, pad, efuse, debug, and feedback registers.
- Bit masks and field values capture commonly programmed register fields such as RX bias enable, regulator mode, VNEG/VPOS, headphone reference/PA enables, ear gain, TX high-pass initialization bits, MBHC detect fields, micbias voltage/enable modes, RCO and moisture settings, TX/RX clock enables, compander enables, gain source select, DMIC rates, PDM watchdog enables, interrupt registers, and efuse ID extraction.
- `WCD938X_MAX_REGISTER` marks the highest CSR in the declared map and is the natural bound for regmap configurations used by the SoundWire implementation.
- `WCD938X_MAX_SWR_CH_IDS` defines the size of the per-channel enable bitmap used by `struct wcd938x_sdw_priv`.
- `enum wcd938x_tx_sdw_ports` identifies TX data ports for ADC, DMIC/MBHC, and the maximum TX port count.
- `enum wcd938x_tx_sdw_channels` identifies logical TX SoundWire channels for four analog ADCs, MBHC, and DMIC0 through DMIC7.
- `enum wcd938x_rx_sdw_ports` identifies RX data ports for headphone, class-H, compander, line-out, and DSD.
- `enum wcd938x_rx_sdw_channels` identifies logical RX channels such as HPH_L, HPH_R, CLSH, COMP_L/R, LO, and DSD_L/R.
- `struct wcd938x_sdw_priv` is the SoundWire child-side state shared with the parent codec. It stores the `sdw_slave`, current stream config/runtime, per-port configs, channel info table, per-channel enable state, active port count, TX/RX direction flag, parent `wcd938x_priv` backpointer, slave IRQ domain, and regmap.
- `wcd938x_sdw_hw_params()`, `wcd938x_sdw_free()`, and `wcd938x_sdw_set_sdw_stream()` are the helper API used by the parent codec DAI callbacks.

## Control Flow

At compile time, the header gives both sides of the WCD938x driver a common vocabulary. The platform codec includes the register names and uses them in DAPM event handlers, MBHC callbacks, IRQ setup, reset/init sequences, controls, and mode programming. The SoundWire helper includes the same channel, port, and private-state definitions to translate logical ASoC stream choices into SoundWire stream and port configuration.

When `CONFIG_SND_SOC_WCD938X_SDW` is enabled, the three SoundWire helper functions are external symbols implemented by the companion SoundWire source. The platform codec's DAI operations call those functions through the `wcd938x_sdw_priv` pointers obtained from bound SoundWire child devices.

When `CONFIG_SND_SOC_WCD938X_SDW` is not enabled, the inline stubs compile in and return `-EOPNOTSUPP`. That lets code referencing the helper API compile while making stream operations fail explicitly at runtime if no SoundWire implementation is present.

## Dependencies

- Kernel SoundWire definitions from `<linux/soundwire/sdw.h>` and `<linux/soundwire/sdw_type.h>`.
- Generic bit helpers such as `BIT()` and `GENMASK()` through included kernel headers in users of this header.
- A local `struct wcd_sdw_ch_info` definition supplied through the shared WCD codec headers included by source files that use `struct wcd938x_sdw_priv`.
- The external SoundWire implementation selected by `CONFIG_SND_SOC_WCD938X_SDW` for non-stub stream behavior.

## Integration Points

- `wcd938x.c` uses almost every register and mask family in this header to program codec initialization, DAPM transitions, MBHC, micbias, class-H, PDM watchdog, interrupt, efuse, ADC, DAC, and DMIC behavior.
- The WCD938x SoundWire helper uses the port/channel enums and `struct wcd938x_sdw_priv` to expose RX/TX child state to the aggregate platform codec.
- Device-tree SoundWire port mapping and ASoC DAI stream setup ultimately map onto the port and channel identifiers defined here.
- Regmap and regmap-irq users rely on the address constants and interrupt/status/mask/clear register definitions staying consistent with silicon.

## Risks

- The header encodes a large hardware register ABI. Any wrong address, mask, enum order, or max-register value can silently corrupt the wrong CSR or make regmap reject valid accesses.
- The port and channel enum values are positional contracts with the SoundWire channel-info tables and parent codec controls. Reordering them without synchronized table changes can route audio channels to the wrong SoundWire ports or bits.
- The fallback stubs return `-EOPNOTSUPP`, so builds without the SoundWire helper may compile but cannot successfully run WCD938x streams.
- `struct wcd938x_sdw_priv` is shared across parent and child drivers. Field changes require coordinated updates in both users, especially for stream runtime, IRQ domain, regmap, and parent backpointer ownership.
- Many masks use full register-bit semantics. Callers must use write-field/update-bits APIs correctly so unrelated bits in packed hardware registers are preserved.

## Test/Build Signals

- Compile signals are strongest with both the parent codec and `CONFIG_SND_SOC_WCD938X_SDW` enabled, because that validates the external helper prototypes and shared struct contract.
- A stub-only build should still compile but should produce `-EOPNOTSUPP` from stream operations, which is expected from this header's fallback path.
- Runtime validation should confirm that the parent codec can retrieve RX/TX `wcd938x_sdw_priv` objects, find a non-null TX regmap, and configure SoundWire streams using the port/channel layout defined here.
- Register-map validation should focus on accesses near `WCD938X_BASE_ADDRESS`, the interrupt register block, efuse ID fields, SoundWire clock-rate fields, micbias fields, and DAPM-controlled RX/TX clock bits.
