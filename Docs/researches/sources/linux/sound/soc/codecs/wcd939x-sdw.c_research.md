# Research: sources/linux/sound/soc/codecs/wcd939x-sdw.c

## Purpose

`wcd939x-sdw.c` is the SoundWire slave driver for Qualcomm WCD939x codec RX/TX devices. It declares the SoundWire port/channel topology, exports stream helper functions used by the main WCD939x codec driver, initializes the TX-side CSR regmap, bridges SoundWire implementation-defined interrupts into the codec regmap IRQ domain, describes readable/writeable/volatile registers for regmap caching, and registers the `sdw_driver` for WCD9390-compatible SoundWire slave IDs.

The file is the bus-facing layer. It does not define the complete ASoC codec component; instead it supplies SoundWire child devices and helper APIs to the aggregate codec driver through `wcd939x.h` state.

## Important APIs/Data Structures

- `wcd939x_sdw_rx_ch_info[]` maps logical RX channels to SoundWire ports and channel masks, including headphone left/right, class-H, compander left/right, line-out, DSD left/right, and HiFi PCM left/right.
- `wcd939x_sdw_tx_ch_info[]` maps TX channels to SoundWire ports and masks, including four ADCs, MBHC, and DMIC0 through DMIC7. Some logical TX sources share the same physical port bits.
- `wcd939x_rx_dpn_prop[]` and `wcd939x_tx_dpn_prop[]` describe SoundWire data-port capabilities such as port number, simple port type, min/max channel count, and simple channel prepare state-machine usage.
- `wcd939x_sdw_hw_params()` builds a compact active port list from `wcd->port_config[]`, fills `wcd->sconfig` with channel count, sample rate, stream direction, and PCM type, then calls `sdw_stream_add_slave()`.
- `wcd939x_sdw_free()` removes the slave from the active SoundWire stream with `sdw_stream_remove_slave()`.
- `wcd939x_sdw_set_sdw_stream()` stores the SoundWire stream runtime pointer for later `hw_params` and free calls.
- `wcd9390_interrupt_callback()` calls `wcd_interrupt_callback()` with the WCD939x interrupt status register range so SoundWire out-of-band interrupt events are handled by the regmap IRQ machinery.
- `wcd939x_defaults[]` provides non-volatile register defaults for the WCD939x regmap cache.
- `wcd939x_rdwr_register()`, `wcd939x_readable_register()`, `wcd939x_writeable_register()`, and `wcd939x_volatile_register()` define the regmap access policy.
- `wcd939x_regmap_config` sets a 32-bit register address, 8-bit value, `REGCACHE_MAPLE`, defaults, max register, and access callbacks.
- `wcd9390_slave_ops` hooks SoundWire status updates, interrupt callbacks, and bus configuration through shared WCD helpers.
- `wcd9390_codec_driver` is the module's `sdw_driver`, matching SoundWire vendor/device entry `0x0217, 0x10e`.

## Control Flow

During SoundWire probe, `wcd9390_probe()` allocates `struct wcd939x_sdw_priv`, detects whether the node is TX by checking for `qcom,tx-port-mapping`, and reads either TX or RX static port mapping into `pdev->m_port_map[1]` because data-port numbering starts at one. Missing mappings are logged as informational rather than fatal.

Probe then stores the private pointer on the device, configures SoundWire slave properties such as implementation-defined interrupt mask, lane-control support, simple clock-stop capability, source or sink port bitmaps, DPN property arrays, channel-info tables, and TX wake capability. For TX devices only, it creates the CSR regmap with `devm_regmap_init_sdw()` and immediately sets it cache-only until the device enumerates. Finally, it registers the child with the component framework via `component_add()` and marks runtime PM suspended until the aggregate device binds.

Stream setup is driven externally by the aggregate codec. Before `hw_params`, the parent codec or controls prepare `wcd->port_config[]` with channel masks. `wcd939x_sdw_hw_params()` counts enabled channels, compacts enabled port configs into a local array, records PCM frame rate and direction, and asks SoundWire core to add the slave to the runtime stream. `wcd939x_sdw_free()` removes the slave from that stream.

Interrupt control flows from SoundWire slave interrupt notification into `wcd9390_interrupt_callback()`, then into shared `wcd_interrupt_callback()` with the three WCD939x digital interrupt status registers. That shared helper is expected to trigger the first IRQ of the slave IRQ domain, which the aggregate codec/regmap-irq side handles.

Runtime suspend and resume only affect the TX regmap. Suspend switches to cache-only mode and marks the cache dirty; resume disables cache-only and synchronizes cached writes back to hardware. RX child devices have no local regmap in this file.

Removal calls `component_del()` for the SoundWire child. Device-managed allocations and regmap resources are then released by driver core.

## Dependencies

- Linux SoundWire core, including `struct sdw_slave`, stream runtime/configuration APIs, DPN properties, slave IDs, and `module_sdw_driver()`.
- Linux component framework for connecting this SoundWire child driver to the aggregate WCD939x codec component.
- Regmap over SoundWire with `devm_regmap_init_sdw()` and `REGCACHE_MAPLE`.
- Runtime PM for cache-only suspend/resume behavior.
- Local headers `wcd939x.h` and `wcd-common.h`, which provide WCD939x register constants, `struct wcd939x_sdw_priv`, port/channel IDs, shared component ops, and shared SoundWire callback helpers.
- Device-tree properties `qcom,tx-port-mapping` and `qcom,rx-port-mapping` for static SoundWire port mapping.

## Integration Points

- The aggregate WCD939x codec consumes the exported `wcd939x_sdw_hw_params()`, `wcd939x_sdw_free()`, and `wcd939x_sdw_set_sdw_stream()` symbols from its DAI callbacks.
- `component_add(dev, &wcd_sdw_component_ops)` makes each RX or TX SoundWire slave available to a parent component master.
- The TX SoundWire slave owns the CSR regmap used for codec-wide register access, while RX is mainly a SoundWire data-port endpoint in this file.
- SoundWire bus events integrate through shared `wcd_update_status`, `wcd_bus_config`, and `wcd_interrupt_callback` helpers.
- Regmap access tables define which WCD939x registers can be read, written, cached, or treated as volatile by higher codec code.

## Risks

- `wcd939x_sdw_hw_params()` initializes `wcd->sconfig.ch_count` to 1 and then increments once per enabled channel bit. That behavior is a source-level contract to verify against the SoundWire core and WCD939x hardware expectation because an off-by-one channel count would break stream configuration.
- The active port list is local to `wcd939x_sdw_hw_params()` and is passed to `sdw_stream_add_slave()` during the call. This is safe only if the SoundWire core copies the port configuration during setup.
- Register access policy is manually maintained over a very large register set. Missing an address from readable/writeable/volatile tables can cause regmap cache bugs, refused accesses, stale status reads, or unintended writes.
- Only TX devices create a regmap. Any aggregate-codec path that assumes RX has a regmap would fail; current integration must keep CSR access routed through TX.
- Probe treats missing static port mapping as non-fatal. Systems that require explicit mapping may still bind but later fail to route audio correctly.
- Runtime PM suspend marks the TX regmap dirty and cache-only; missed resume or failed cache sync can leave hardware out of sync with cached codec state.
- TX and RX channel-info arrays encode physical port/bit routing. Incorrect enum/table alignment with `wcd939x.h` would silently route channels to the wrong SoundWire ports.

## Test/Build Signals

- Build signals include successful compilation with the WCD939x codec driver and resolution of the exported `wcd939x_sdw_*` symbols.
- Probe-time signals are successful SoundWire ID match, optional successful parsing of TX/RX port mappings, successful TX regmap creation, and successful `component_add()`.
- Runtime stream tests should exercise RX playback and TX capture paths with different enabled port masks, then verify `sdw_stream_add_slave()` and `sdw_stream_remove_slave()` succeed.
- Runtime PM tests should suspend and resume the TX slave while checking that regmap cache-only mode toggles and `regcache_sync()` does not report errors.
- Interrupt tests should trigger SoundWire implementation-defined interrupts and confirm they propagate through `wcd9390_interrupt_callback()` into the shared WCD interrupt/regmap-irq path.
