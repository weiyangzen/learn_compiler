# Research: sources/linux/sound/soc/codecs/wcd938x-sdw.c

## Purpose

This file is the SoundWire slave-side driver for the Qualcomm WCD938x codec family. It provides RX/TX SoundWire channel maps, data port properties, stream attach/detach helpers, the WCD938x CSR regmap over the TX SoundWire slave, interrupt forwarding, and runtime PM cache handling.

It is analogous to the WCD937x SoundWire helper but targets the larger WCD938x register map and channel set. The main WCD938x codec component in another file consumes this driver's private data and exported stream helpers.

## Important APIs/Data Structures

- `wcd938x_sdw_rx_ch_info[]` maps playback channel IDs for HPH, Class-H, compander, line-out, and DSD paths to SoundWire sink ports and channel masks.
- `wcd938x_sdw_tx_ch_info[]` maps ADC1-4, DMIC0-7, and MBHC logical channels to SoundWire source ports and channel masks.
- `wcd938x_dpn_prop[]` describes five simple SoundWire ports with one to eight or one to four channels.
- `wcd938x_sdw_hw_params()` compacts selected port configs and attaches the slave to an SDW PCM stream.
- `wcd938x_sdw_free()` removes the SoundWire slave from the stream.
- `wcd938x_sdw_set_sdw_stream()` stores the stream runtime pointer.
- `wcd9380_interrupt_callback()` forwards SoundWire interrupt callbacks to the common WCD interrupt helper over the WCD938x digital interrupt status register range.
- `wcd938x_defaults[]` is a large WCD938x register default table for regmap cache initialization.
- `wcd938x_rdwr_register()`, `wcd938x_readonly_register()`, `wcd938x_readable_register()`, `wcd938x_writeable_register()`, and `wcd938x_volatile_register()` define regmap access and volatility.
- `wcd938x_regmap_config` uses 32-bit registers, 8-bit values, `REGCACHE_MAPLE`, defaults, and WCD938x access callbacks.
- `wcd9380_slave_ops` registers common status updates, WCD938x interrupt callback, and `wcd_bus_config`.
- `wcd9380_codec_driver` is the module SoundWire driver for slave ID `0x0217:0x10d`.

## Control Flow

`wcd9380_probe()` allocates `struct wcd938x_sdw_priv`, reads `qcom,tx-port-mapping` or `qcom,rx-port-mapping` into the SoundWire master's port map starting at index one, stores private data, and configures common SoundWire properties such as implementation-defined interrupt reporting, bus clash/parity interrupts, lane control, and simple clock stop capability.

For TX slaves, probe sets source port capabilities, assigns the TX channel table, marks the device wake-capable, initializes the regmap with `devm_regmap_init_sdw()`, and places the cache in cache-only mode until enumeration. For RX slaves, it sets sink port capabilities and assigns the RX channel table. Both variants register `wcd_sdw_component_ops` with the component framework and mark runtime PM suspended until the aggregate codec binds.

`wcd938x_sdw_hw_params()` scans `wcd->port_config[]`, counts set channel bits, copies active ports into a compact local array, fills `wcd->sconfig` with one-byte slots, `params_rate(params)`, TX/RX direction, and PCM stream type, then calls `sdw_stream_add_slave()`. `wcd938x_sdw_set_sdw_stream()` records the SoundWire runtime pointer before that setup, and `wcd938x_sdw_free()` removes the slave from the stream during hw-free.

Interrupt flow starts when the SoundWire core calls `wcd9380_interrupt_callback()`. The callback gets the driver's private data and calls common `wcd_interrupt_callback()` with the WCD938x status registers and the aggregate IRQ domain pointer.

Runtime suspend marks the TX regmap cache-only and dirty. Runtime resume disables cache-only, syncs the cache, and marks the device last-busy. Remove unregisters the component child.

## Dependencies

- Linux SoundWire core for driver registration, slave properties, data port configuration, stream add/remove, bus configuration, and SDW regmap initialization.
- Linux regmap and regcache for CSR defaults, access policies, cache-only mode, dirty marking, and sync.
- Linux component framework through common `wcd_sdw_component_ops`.
- Common WCD helpers from `wcd-common.h` for `WCD_SDW_CH`, channel info structures, `wcd_update_status()`, `wcd_interrupt_callback()`, and `wcd_bus_config()`.
- WCD938x-specific register/channel definitions from `wcd938x.h`.
- Device tree properties `qcom,tx-port-mapping` and `qcom,rx-port-mapping`.

## Integration Points

- The main WCD938x codec component uses the SoundWire child private data produced here to find RX/TX slaves, use the TX regmap, configure streams, and map ALSA controls to SoundWire port configs.
- The exported stream helper symbols are the codec DAI operations' bridge into SoundWire stream management.
- Interrupt callbacks depend on the aggregate codec component assigning `wcd->slave_irq` after it creates the IRQ domain.
- TX slave regmap availability is a core integration point: WCD938x CSR access is initialized only on the TX SoundWire device.
- Device tree port mapping determines how codec data ports map to SoundWire master ports.

## Risks

- Like WCD937x, `wcd938x_sdw_hw_params()` initializes channel count to 1 before incrementing for each enabled channel bit. This convention should be checked against expected SoundWire stream channel counts when changing port selection.
- `wcd938x_sdw_hw_params()` passes `&port_config[0]` even when no active ports were selected.
- Unlike the WCD937x SoundWire file, this probe does not parse per-channel `qcom,*-channel-mapping` properties. It relies on static channel info and master port mapping only.
- Probe logs missing static port mapping but proceeds, so faulty firmware can become a later stream routing problem rather than an immediate probe failure.
- The register access lists are long and manually maintained; missing a volatile/read-only register can produce stale regcache values or invalid writes.
- The source port mask uses `GENMASK(WCD938X_MAX_SWR_PORTS - 1, 0)` for TX rather than a TX-specific max in the snippet, while the TX enum includes ports through `WCD938X_DMIC_4_7_PORT`. This should be kept aligned with `wcd938x.h`.
- Regmap exists only for TX; aggregate binding must not select the RX private regmap for CSR access.

## Test/Build Signals

- Build coverage requires the WCD938x SoundWire codec configuration and matching `wcd938x.h` definitions for all register and channel names.
- Module/device binding should match SoundWire slave ID `0x0217:0x10d` and driver name `wcd9380-codec`.
- Probe validation should cover TX and RX SoundWire slaves, static port mapping presence/absence, TX regmap creation, component child registration, and runtime PM initial suspended state.
- Stream validation should exercise `set_sdw_stream`, `hw_params`, and `hw_free` for both playback and capture with representative channel combinations including ADC1-4 and DMIC0-7.
- PM validation should check regcache cache-only transitions and sync after SoundWire enumeration and autosuspend/resume.
- Interrupt validation should verify SoundWire out-of-band interrupts reach the aggregate regmap IRQ handling through `WCD938X_DIGITAL_INTR_STATUS_0` through `_2`.
