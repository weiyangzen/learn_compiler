# Research: sources/linux/sound/soc/codecs/wcd937x-sdw.c

## Purpose

This file is the SoundWire slave-side driver for the Qualcomm WCD9370/WCD937x codec family. It describes RX and TX SoundWire channel layouts, SoundWire data port properties, the codec CSR regmap exposed through the TX SoundWire device, interrupt forwarding from SoundWire out-of-band events into a regmap IRQ domain, and runtime PM cache handling.

The driver is deliberately split from `wcd937x.c`: this file binds each SoundWire slave device and exports `wcd937x_sdw_hw_params()` for the ASoC codec component to attach an already selected set of SoundWire ports to an ALSA PCM stream.

## Important APIs/Data Structures

- `wcd937x_sdw_rx_ch_info[]` maps playback channel IDs such as `WCD937X_HPH_L`, `WCD937X_HPH_R`, `WCD937X_CLSH`, compander, line-out, and DSD channels to SoundWire sink ports and per-port channel masks.
- `wcd937x_sdw_tx_ch_info[]` maps capture channel IDs such as ADCs, DMICs, and MBHC to SoundWire source ports. Several logical channels share a SoundWire port with distinct channel bits.
- `wcd937x_dpn_prop[]` describes five simple SoundWire data ports, each with `min_ch = 1`, `max_ch` of either 8 or 4, and `simple_ch_prep_sm = true`.
- `wcd937x_defaults[]` is the regmap default table for writable/cacheable WCD937x analog and digital registers.
- `wcd937x_rdwr_register()`, `wcd937x_readable_register()`, and `wcd937x_volatile_register()` define the register access policy used by `wcd937x_regmap_config`.
- `wcd937x_regmap_config` uses 32-bit register addresses, 8-bit values, `REGCACHE_MAPLE`, `WCD937X_MAX_REGISTER`, and the access tables above.
- `wcd9370_slave_ops` plugs into the SoundWire core with common `wcd_update_status` and a WCD937x-specific interrupt callback.
- `wcd9370_codec_driver` is the `struct sdw_driver` registered by `module_sdw_driver()`.

The public symbol in this file is `wcd937x_sdw_hw_params()`. Prototypes and the associated `struct wcd937x_sdw_priv` live in `wcd937x.h`.

## Control Flow

Probe starts in `wcd9370_probe()`. The driver allocates `struct wcd937x_sdw_priv`, decides whether this slave is TX by checking for `qcom,tx-port-mapping`, reads either TX or RX static port maps into `pdev->m_port_map[1]`, and stores the private data on the device. It then sets SoundWire slave properties for implementation-defined interrupts, bus clash/parity reporting, lane control, and simple clock stop.

If optional `qcom,tx-channel-mapping` or `qcom,rx-channel-mapping` properties exist, probe rewrites the `master_ch_mask` fields in the selected channel info table using `WCD937X_SWRM_CH_MASK()`. For TX slaves it exposes source ports, marks the slave wake-capable, creates the regmap through `devm_regmap_init_sdw()`, and starts the regmap in cache-only mode until SoundWire enumeration completes. For RX slaves it exposes sink ports and does not create the shared CSR regmap. Both variants register with the component framework through `component_add(..., &wcd_sdw_component_ops)` and mark runtime PM suspended until the aggregate codec binds.

PCM setup runs through `wcd937x_sdw_hw_params()`. The codec component has already populated `wcd->port_config[]` through control callbacks in `wcd937x.c`; this function scans all possible SoundWire ports, counts enabled channel bits, compacts active port configs into a local array, sets stream attributes (`bps = 1`, `frame_rate = params_rate(params)`, TX or RX direction, PCM stream type), and calls `sdw_stream_add_slave()`.

Interrupt handling enters through `wcd9370_interrupt_callback()`, which retrieves the private data from the SoundWire slave device and calls common `wcd_interrupt_callback()` with the WCD937x digital interrupt status register range. Runtime suspend and resume only affect the TX regmap if present: suspend switches to cache-only and marks dirty; resume disables cache-only and syncs.

Remove calls `component_del()` for the SoundWire component.

## Dependencies

- Linux SoundWire core: `struct sdw_slave`, `struct sdw_driver`, `sdw_stream_add_slave()`, `devm_regmap_init_sdw()`, SoundWire data port properties, device IDs, and slave operations.
- Linux regmap: CSR defaults, register access predicates, cache-only mode, dirty marking, and cache sync.
- Linux component framework: `component_add()`/`component_del()` and common `wcd_sdw_component_ops`.
- Common WCD helpers from `wcd-common.h` through `wcd937x.h` and direct helper calls such as `wcd_update_status()` and `wcd_interrupt_callback()`.
- Device tree properties: `qcom,tx-port-mapping`, `qcom,rx-port-mapping`, `qcom,tx-channel-mapping`, and `qcom,rx-channel-mapping`.
- ASoC PCM parameter helpers for `params_rate(params)`.

## Integration Points

- `wcd937x.c` consumes `struct wcd937x_sdw_priv` instances after component binding, uses the TX slave regmap as the codec CSR regmap, assigns both RX/TX `slave_irq` pointers, and calls `wcd937x_sdw_hw_params()` from its DAI `.hw_params` operation.
- ALSA mixer controls in `wcd937x.c` manipulate `wcd->port_config[]`, `wcd->port_enable[]`, and `wcd->master_channel_map[]`; this file translates the resulting port configs into an actual SoundWire stream attachment.
- SoundWire interrupt callbacks bridge hardware interrupt status into the regmap IRQ chip installed by the platform codec driver.
- Runtime PM ordering depends on device links created by the platform component driver; this file only exposes per-slave PM callbacks.

## Risks

- `wcd937x_sdw_hw_params()` initializes `sconfig.ch_count` to 1 and then increments once per set channel bit. This may be intentional for SoundWire framing, but it is easy to misread as an off-by-one if future channel accounting changes.
- The channel mapping update mutates entries in the static channel info arrays. Because those arrays are global, multiple device instances with different DT channel maps could interfere with one another.
- `master_ch_mask_size = of_property_count_u8_elems(...)` is only checked for truth before reading. Negative error values are truthy, so a missing or invalid property can still flow into `of_property_read_u8_array()` with a negative length argument.
- Only the TX side initializes the regmap; any accidental dependency on an RX regmap would fail later during aggregate binding.
- Probe logs missing static port/channel mapping with `dev_info()` and proceeds, so misdescribed firmware may not fail early.
- `wcd937x_sdw_hw_params()` passes `&port_config[0]` even if `active_ports` is zero. The SoundWire core may ignore the pointer when count is zero, but empty streams are a boundary case worth testing.

## Test/Build Signals

- Build coverage comes from enabling the WCD937x SoundWire codec option, referenced by `CONFIG_SND_SOC_WCD937X_SDW` in `wcd937x.h`.
- Successful module load should bind SoundWire device ID `0x0217:0x10a` with driver name `wcd9370-codec`.
- Probe-time signals include optional info messages about missing port/channel mapping, regmap initialization failure, and component registration failure.
- Runtime validation should exercise both RX and TX SoundWire slave probes, aggregate component binding in `wcd937x.c`, PCM `.hw_params` stream attachment, `.hw_free` stream removal from the codec side, and suspend/resume regcache sync.
- Interrupt validation requires SoundWire out-of-band interrupt delivery and regmap IRQ handling over `WCD937X_DIGITAL_INTR_STATUS_0` through `_2`.
