# Research: sources/linux/drivers/rtc/rtc-abx80x.c

## Purpose
`rtc-abx80x.c` supports the Abracon AB08xx/AB18xx and Micro Crystal RV1805 I2C RTC family. Beyond time and alarms it handles chip autodetection, oscillator/autocalibration sysfs controls, trickle charger setup, voltage-low ioctls, optional watchdog registration, and battery-backed NVMEM SRAM.

## Important APIs And Data Structures
- `enum abx80x_chip`, `struct abx80x_cap`, and `abx80x_caps[]` describe supported part numbers and capabilities.
- `struct abx80x_priv` stores the RTC, I2C client, and optional watchdog device.
- `abx80x_rtc_ops` implements time, alarm, alarm IRQ enable, and voltage-low ioctls.
- NVMEM callbacks `abx80x_nvmem_read()` / `abx80x_nvmem_write()` access 256 bytes of SRAM through a 64-byte window.
- Optional watchdog ops program `ABX8XX_REG_WDT`.

## Control Flow
Probe reads ID registers, logs model/revision/lot/UID, sets 24-hour/write mode, applies RV1805-specific reserved-bit and EXTI leakage fixes, autodetects generic `abx80x`, validates part number, parses and enables trickle charger if supported, configures countdown timer control, allocates private data and the RTC, registers watchdog and NVMEM if available, requests the shared alarm IRQ if supplied, adds sysfs calibration attributes, and registers the RTC.

Time reads check oscillator failure when in XT mode, bulk-read time registers, and decode BCD fields. Time writes reject pre-2000 dates, write BCD registers, and clear oscillator-failure status. Alarms require an IRQ, write/read alarm registers, and control AIE in the IRQ register. The IRQ handler reports alarm events, logs watchdog timeout status, and clears the status register. Ioctls expose backup-low read/clear.

## Dependencies
- I2C SMBus byte/block APIs, BCD, bitfield, kstrtox, OF, RTC core, watchdog, and the RTC NVMEM helper in `nvmem.c`.
- Device tree properties `abracon,tc-diode` and `abracon,tc-resistor`.
- Optional `CONFIG_WATCHDOG` for watchdog registration.

## Integration Points
- Matches many I2C IDs and OF compatibles, including `"abracon,abx80x"` autodetect and `"microcrystal,rv1805"`.
- Adds `autocalibration` and `oscillator` sysfs attributes to the RTC device.
- Registers battery-backed NVMEM through `devm_rtc_nvmem_register()`.
- Disables RTC alarm feature when no IRQ is available.

## Risks
- Several protected registers require config-key writes; missing or reordered keys can silently prevent oscillator/trickle changes.
- `abx80x_nvmem_xfer()` must manage banked SRAM windows and SMBus block length carefully to avoid crossing windows incorrectly.
- Alarm paths return `-EINVAL` without IRQ, so board files missing an IRQ lose alarm support.
- Watchdog writes reset or disable the hardware watchdog; wrong timeout encoding can affect system reset behavior.

## Test/Build Signals
- Build should cover with and without `CONFIG_WATCHDOG`.
- Runtime signals include model/revision logs, unknown part errors, trickle charger enable logs, and `"IRQ supplied"` or alarm-disabled messages.
- Tests should cover part autodetection, oscillator failure handling, sysfs autocalibration/oscillator writes, voltage-low ioctls, alarm IRQ, NVMEM window crossing, and watchdog start/ping/stop.
