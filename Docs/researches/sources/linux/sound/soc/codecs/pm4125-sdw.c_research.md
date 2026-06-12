# Research: sources/linux/sound/soc/codecs/pm4125-sdw.c

## Purpose
`pm4125-sdw.c` implements the SoundWire slave side of the Qualcomm PM4125 audio codec. It discovers whether an enumerated SoundWire function is the TX or RX half, describes its SoundWire data ports and channel mapping, exposes a regmap over the TX CSR interface, bridges SoundWire out-of-band interrupts into the PM4125 IRQ domain, and supplies `pm4125_sdw_hw_params()` for the aggregate ASoC codec driver.

## Important APIs/Data Structures
The key private object is `struct pm4125_sdw_priv` from `pm4125.h`; this file fills its `sdev`, `sconfig`, `port_config`, `ch_info`, `master_channel_map`, `active_ports`, `is_tx`, `slave_irq`, and `regmap` fields. Static channel descriptions are held in `pm4125_sdw_rx_ch_info` for headphone left/right and `pm4125_sdw_tx_ch_info` for ADC1/ADC2. `pm4125_dpn_prop` defines two simple SoundWire data ports. `pm4125_defaults` and `pm4125_regmap_config` define an 8-bit-value, 32-bit-register `REGCACHE_MAPLE` regmap with explicit readable, writeable, and volatile register classifiers.

## Control Flow
During `pm4125_probe()`, the driver allocates `pm4125_sdw_priv`, checks device-tree properties to classify the slave as TX or RX, reads optional static port and channel mappings, stores the slave pointer, and configures common SoundWire properties such as implemented-defined interrupts, lane control, and clock-stop support. TX slaves expose source ports, wake capability, and the CSR regmap through `devm_regmap_init_sdw()`, initially cache-only until enumeration is complete. RX slaves expose sink ports and reuse the RX channel table without creating the CSR regmap.

At stream setup, `pm4125_sdw_hw_params()` scans the selected `port_config[]` entries, counts active channels, builds a compact local `sdw_port_config[]`, sets frame rate, direction, and PCM stream type, then calls `sdw_stream_add_slave()`. SoundWire interrupt callbacks call `wcd_interrupt_callback()` with the PM4125 interrupt status register block and the IRQ domain supplied later by the aggregate codec. Runtime suspend marks the TX regmap cache-only and dirty; runtime resume reenables bus access and syncs cached registers.

## Dependencies
This file depends on Linux SoundWire slave APIs, regmap-over-SoundWire, runtime PM, OF property parsing, component framework hooks via `wcd_sdw_component_ops`, and WCD helper callbacks from `wcd-common.h`. It also depends heavily on constants, channel enums, and `struct pm4125_sdw_priv` from `pm4125.h`.

## Integration Points
It registers an `sdw_driver` named `pm4125-codec` for slave ID `0x0217:0x10c`. The aggregate `pm4125.c` platform driver binds the RX and TX component devices, obtains their `pm4125_sdw_priv` objects, assigns the shared IRQ domain, and delegates DAI `hw_params` to `pm4125_sdw_hw_params()`. Device tree can provide `qcom,tx-port-mapping`, `qcom,rx-port-mapping`, `qcom,tx-channel-mapping`, and `qcom,rx-channel-mapping` to override static port/channel layout.

## Risks
`pm4125_sdw_hw_params()` initializes `sconfig.ch_count` to 1 and then increments per selected channel, so channel count behavior should be checked against the intended SoundWire contract. Optional static mapping failures are logged as informational and fall back silently to device channel maps. Only the TX SoundWire device owns the regmap, so aggregate driver ordering and runtime PM links must keep TX available whenever CSR access is needed. The interrupt callback assumes `slave_irq` has already been populated by the aggregate bind path. Several register classifier ranges are hand-maintained and must stay synchronized with PM4125 register definitions.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_SND_SOC_PM4125_SDW` and resolved symbols for SoundWire, regmap, and WCD helpers. Probe should enumerate separate RX/TX SoundWire devices, create the TX regmap without `regmap init failed`, and add both components. Runtime testing should verify SoundWire stream creation for playback and capture, correct master channel maps from `get_channel_map()`, interrupt delivery through the aggregate IRQ domain, and cache sync across runtime suspend/resume.
