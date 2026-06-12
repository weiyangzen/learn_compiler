# Research: sources/linux/drivers/rtc/rtc-meson.c

## Purpose
This file implements the RTC driver for internal RTC blocks in Amlogic Meson6, Meson8, Meson8b, and Meson8m2 SoCs. It manages both the AHB front-end registers and a bit-serialized backend register bus, exposing timekeeping and a small battery-backed NVMEM area.

## Important APIs and Data Structures
`struct meson_rtc` stores the device, reset control, regulator, peripheral regmap, and serial regmap. `meson_rtc_peripheral_regmap_config` describes the MMIO front end. `meson_rtc_serial_bus` implements custom regmap read/write operations over the serialized RTC bus. `meson_rtc_ops` exposes read and set time. NVMEM callbacks read/write `RTC_REGMEM_0..3`.

## Control Flow
Probe allocates RTC state and device, maps front-end MMIO, creates the peripheral regmap, gets reset and `vdd` regulator, enables power, writes static analog configuration, creates the serial regmap, verifies the counter can be read, registers NVMEM, and registers the RTC. Serial reads acquire the bus, assert SEN, send the 3-bit address, switch direction, and clock out 32 data bits. Serial writes acquire the bus, send 32 data bits, send the address, and switch direction. Time operations read/write the 32-bit `RTC_COUNTER`.

## Dependencies
The driver depends on platform MMIO resources, regmap including a custom bus, reset controller, regulator framework, RTC core, NVMEM provider support, OF matching, and microsecond delays for bit banging.

## Integration Points
It binds to `amlogic,meson6-rtc`, `meson8-rtc`, `meson8b-rtc`, and `meson8m2-rtc`. NVMEM is registered as battery-backed `meson-rtc-regmem` with 4-byte stride and 16-byte size. The regulator is enabled during probe but no remove callback disables it after successful bind.

## Risks
Serialized bus access is timing-sensitive and retries by resetting the RTC when the bus is not ready. `meson_rtc_write_static()` waits on `RTC_REG4` while checking a bit defined for `RTC_ADDR0`, so the polling condition deserves hardware validation. NVMEM callbacks divide byte counts by four and assume aligned access matching the configured stride. Time range is `U32_MAX` seconds.

## Test and Build Signals
Build requires regmap, reset, regulator, RTC, NVMEM, OF, and platform support. Runtime checks should cover regulator enable and error cleanup, bus-ready retry/reset behavior, counter read/write, static configuration programming, NVMEM aligned reads/writes, and probe failure when the RTC counter cannot be read.
