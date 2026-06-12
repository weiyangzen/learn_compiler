# Research: sources/linux/sound/soc/codecs/wcd-common.c

## Purpose

`wcd-common.c` provides shared Qualcomm WCD codec helpers for micbias voltage conversion, device-tree micbias parsing, SoundWire component runtime-PM setup, SoundWire attach/cache synchronization, bus configuration, and interrupt draining.

## Important APIs and Data Structures

- `wcd_get_micb_vout_ctl_val()` converts a micbias voltage in millivolts to a 50 mV hardware control step between 1.0 V and 2.85 V.
- `wcd_dt_parse_micbias_info()` fills `struct wcd_common` micbias millivolt and encoded-vout arrays from `qcom,micbiasN-microvolt` properties.
- `wcd_sdw_component_ops` binds/unbinds SoundWire component devices and configures runtime PM with autosuspend.
- `wcd_update_status()` syncs a regmap cache when a SoundWire slave attaches.
- `wcd_bus_config()` writes the host clock divide control for the next SoundWire bank.
- `wcd_interrupt_callback()` repeatedly handles nested IRQ 0 and rereads three interrupt status registers until all are clear.

## Control Flow

Device-specific drivers populate `struct wcd_common` and call `wcd_dt_parse_micbias_info()` during probe. Missing micbias DT properties fall back to 1.8 V; out-of-range values are reported and also fall back to the default encoded value.

For SoundWire devices, component bind enables runtime PM and autosuspend. When the bus reports `SDW_SLAVE_ATTACHED`, `wcd_update_status()` disables cache-only mode and syncs cached register writes. The interrupt callback handles the nested IRQ, then polls the supplied status registers until no pending status remains.

## Dependencies

This file depends on device tree property APIs, component framework, runtime PM, SoundWire core/types, regmap, IRQ domains, and the declarations in `wcd-common.h`.

## Integration Points

- SoundWire WCD codec drivers can use `wcd_sdw_component_ops`, `wcd_update_status()`, `wcd_bus_config()`, and `wcd_interrupt_callback()` in their bus glue.
- Codec-specific DT parsing can reuse the micbias parser and encoded control helper.
- The nested interrupt loop depends on the codec driver's IRQ domain mapping index 0 to the demultiplexing interrupt handler.

## Risks

- `wcd_get_micbias_val()` logs the converted negative control value rather than the original millivolt value in its fallback error message after conversion fails.
- `wcd_dt_parse_micbias_info()` trusts `common->max_bias`; values greater than `WCD_MAX_MICBIAS` would overrun the fixed arrays.
- `wcd_interrupt_callback()` does not check `regmap_read()` failures and can loop on stale status variables if bus reads fail.
- The interrupt loop assumes nested IRQ handling clears or advances the status registers; a stuck interrupt source can keep the callback spinning.
- `sprintf()` is safe with the current short property name but has no explicit bound.

## Test and Build Signals

Build should cover SoundWire, regmap, runtime PM, component, and IRQ-domain APIs. Runtime signals include correct micbias conversion for boundary values 1000 mV and 2850 mV, default fallback for missing DT properties, regcache sync after SoundWire attach, expected write to `SWRS_SCP_HOST_CLK_DIV2_CTL_BANK(next_bank)`, and interrupt callbacks exiting only after all three status registers read as zero.
