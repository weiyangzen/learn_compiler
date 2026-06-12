# Research: sources/linux/drivers/iio/adc/ad7091r-base.h

## Purpose

This header defines the shared AD7091R register layout, bit fields, channel macro, state structures, frontend initialization contract, and exported symbols used by the AD7091R base driver and bus-specific frontend drivers.

## Important APIs and Data Structures

- Register defines cover result, channel selection, configuration, alert, and per-channel low/high/hysteresis threshold registers.
- Result helper macros extract AD7091R5 and AD7091R8-style channel IDs and the common 12-bit conversion result.
- Configuration bits define internal reference enable, alert enable, autocycle mode, command mode, and the common mode mask.
- `AD7091R_CHANNEL()` builds an IIO voltage channel with raw and shared scale attributes plus optional event specs.
- `enum ad7091r_mode` names sample, command, and autocycle operating modes.
- `struct ad7091r_state` is the shared runtime object embedded in each IIO device.
- `struct ad7091r_chip_info` describes chip name, channel table, reference voltage, result-channel decoder, and mode setter.
- `struct ad7091r_init_info` is the frontend-to-base probe contract: IRQ/no-IRQ chip info, regmap config, regmap initializer, and optional setup callback.

## Control Flow

The header does not execute control flow directly, but it defines the contracts that shape base/frontend interaction. Frontends fill `ad7091r_init_info`, then call `ad7091r_probe()`. The base uses `init_adc_regmap()` to populate `st->map`, optional `setup()` for bus-specific GPIO/reset preparation, `set_mode()` to enter command mode, and `reg_result_chan_id()` to validate direct conversion results.

## Dependencies

The header includes regmap declarations and forward-declares device/GPIO structures. It relies on IIO channel/event constants through users that include IIO headers before or alongside this file.

## Integration Points

- `ad7091r_probe()`, `ad7091r_volatile_reg()`, and `ad7091r_writeable_reg()` are exported by the base C file for frontend modules.
- `ad7091r_events` is exported for frontend channel tables that support ALERT IRQ events.
- Frontend regmap configs reuse common writeable/volatile policies while supplying bus-specific register transport.

## Risks

The channel macro hardcodes 16 storage bits and a caller-provided real bit count; incorrect realbits or event table arguments would become part of the userspace ABI. `AD7091R_REG_CH_LOW_LIMIT(ch)` and related macros assume the family register spacing remains three registers per channel. The shared state includes DMA-aligned buffers for SPI frontends, so changes must preserve alignment-sensitive transfer use.

## Test and Build Signals

Header build signals are frontend compilation and namespace import success. ABI-level signals include generated channels exposing raw plus shared scale attributes, optional event specs matching frontend tables, and regmap helpers correctly marking result and alert registers as read-only/volatile through the exported base helpers.
