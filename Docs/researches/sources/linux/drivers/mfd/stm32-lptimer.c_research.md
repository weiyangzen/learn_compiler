# Research: sources/linux/drivers/mfd/stm32-lptimer.c

## Purpose

This file is the STM32 low-power timer MFD parent driver. It maps the timer register block, creates a clocked MMIO regmap, discovers hardware capabilities, and populates child devices.

## Important APIs/Data Structures

- `stm32_lptimer_regmap_cfg` defines a 32-bit, 4-byte-stride MMIO regmap up to `0x3fc`.
- `stm32_lptimer_detect_encoder()` probes legacy encoder support by writing and reading the encoder bit.
- `stm32_lptimer_detect_hwcfgr()` reads version and hardware configuration registers.
- `stm32_lptimer_probe()` allocates and initializes `struct stm32_lptimer`.

## Control Flow

Probe allocates state, maps the MMIO resource, initializes a regmap gated by the `"mux"` clock, obtains the main clock, detects hardware configuration, stores driver data, and populates child devices from DT. Capability detection reads `VERR` and `HWCFGR1`; if `HWCFGR1` is zero, it falls back to the legacy write/read encoder probe. Otherwise it derives encoder presence and capture/compare channel count from hardware config fields.

## Dependencies

The file depends on platform devices, OF platform population, regmap MMIO with clock handling, clocks, bitfield helpers, and STM32 low-power timer definitions from `<linux/mfd/stm32-lptimer.h>`.

## Integration Points

Child timer, counter, PWM, or trigger drivers use the parent `struct stm32_lptimer` stored as platform driver data and share the regmap and clock. The driver binds to `"st,stm32-lptimer"`.

## Risks

The legacy encoder detection temporarily writes `STM32_LPTIM_ENC`; running this on active hardware would be unsafe, so it must happen before child users start. A zero `HWCFGR1` is treated as absence of hardware config, which may mis-detect if a future valid configuration encodes zero. Any missing `"mux"` clock support in firmware or clock providers prevents probe.

## Test/Build Signals

Build should resolve STM32 LPTIM register and bitfield macros. Runtime signals include successful regmap creation, correct version/capability values, fallback encoder detection on legacy parts, and child DT population with accessible parent regmap and clock.
