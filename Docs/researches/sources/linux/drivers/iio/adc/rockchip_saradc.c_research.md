# Research: sources/linux/drivers/iio/adc/rockchip_saradc.c

## Purpose

This file implements Rockchip SARADC and related TSADC-compatible SAR blocks as an IIO voltage ADC driver. It supports direct reads, triggered buffers, multiple SoC channel layouts, v1/v2 register programming, regulator voltage tracking, and suspend/resume.

## Important APIs/Data Structures

- `struct rockchip_saradc_data` selects channel specs, channel count, ADC clock rate, and start/read/power-down callbacks for an SoC variant.
- `struct rockchip_saradc` stores MMIO registers, clocks, completion, VREF regulator, mutex, optional reset, current VREF microvolts, last conversion value/channel, and regulator notifier.
- `SARADC_CHANNEL()` builds IIO voltage channels with scan metadata.
- Variant data covers generic Rockchip SARADC, RK3066 TSADC, RK3399, RK3528, RK3562, RK3568, and RK3588.
- `rockchip_saradc_iio_info` provides direct `read_raw`; triggered-buffer setup uses `rockchip_saradc_trigger_handler()`.

## Control Flow

Probe matches variant data, maps MMIO, gets optional reset, requests IRQ, enables VREF, reads VREF voltage, enables APB and SARADC clocks, sets the ADC clock rate, sets IIO channels, installs a triggered buffer, registers a regulator notifier, initializes the mutex, and registers IIO. Direct raw reads lock, start a single conversion through the variant callback, wait for IRQ completion, return `last_val`, and power down on timeout. The ISR reads the variant-specific result register, masks to channel resolution, powers down if supported, and completes the wait. Triggered-buffer reads iterate active channels under the same lock and push timestamped samples.

## Dependencies

The driver depends on platform MMIO/IRQ resources, `apb_pclk` and `saradc` clocks, a `vref` regulator, optional reset control `saradc-apb`, IIO triggered buffer support, and OF compatible match data for the Rockchip SoC.

## Integration Points

It serves standard IIO consumers and buffered sampling users. The regulator notifier updates `uv_vref` on voltage changes so scale reads remain current. v2 hardware support resets the controller before conversions and reads per-channel data registers, while v1 uses the older control/data registers and explicit power-down callback.

## Risks

IRQ completion is mandatory for conversions; missing IRQs produce timeouts. The lock serializes direct and buffered conversions, but triggered buffers can be slow because each active channel is converted sequentially. Suspend disables clocks and regulator; resume must re-enable all three resources in order. The source snapshot contains a duplicated declaration line for `rockchip_rk3399_saradc_iio_channels[]`, which is a build risk if present.

## Test/Build Signals

Build with Rockchip clocks/resets/regulators and IIO buffer support. Runtime tests should cover direct raw and scale reads, triggered buffer sampling with multiple active channels, regulator voltage-change notifier behavior, v1 and v2 compatible paths, reset-enabled boards, timeout handling, and suspend/resume followed by successful conversion.
