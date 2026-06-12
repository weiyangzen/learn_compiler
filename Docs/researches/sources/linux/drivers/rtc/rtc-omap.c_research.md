# Research: sources/linux/drivers/rtc/rtc-omap.c

## Purpose
This driver supports TI OMAP, AM33xx, DA8xx/OMAP-L13x, AM43xx, and DRA7xx RTC blocks. It provides BCD calendar time, alarm IRQs, optional PMIC power-off control, external wakeup pin configuration, scratch-register nvmem, and suspend/runtime PM behavior.

## Important APIs/Data Structures
- `struct omap_rtc_device_type` captures SoC capabilities such as 32 kHz clock enable, IRQ wake register, PMIC mode, power-up reset, and lock/unlock hooks.
- `struct omap_rtc` stores RTC device, MMIO base, clock, two IRQs, cached interrupt state, PMIC/pinctrl flags, and type data.
- `omap_rtc_ops` provides time, alarm, and alarm IRQ enable.
- Pinctrl and nvmem descriptors expose external wakeup pin configuration and scratch registers.

## Control Flow
Probe selects type data from OF or platform ID, gets timer and alarm IRQs, enables an external or internal clock if present, maps MMIO, enables runtime PM, unlocks protected registers, disables interrupts, enables the 32 kHz clock if supported, clears stale status bits, forces 24-hour mode, optionally selects external clock, allocates/registers the RTC, requests IRQs, registers pinctrl and nvmem, and optionally installs `pm_power_off`. Time and alarm access wait for BUSY to clear with local IRQs disabled, convert BCD fields, and lock/unlock protected registers around writes. The IRQ handler clears alarm status and reports alarm/update events. Power-off mode programs ALARM2 one second ahead and toggles PMIC control bits.

## Dependencies
The driver depends on platform/OF binding, MMIO, optional clocks, pm_runtime, pinctrl, nvmem through the RTC framework, RTC core APIs, and SoC-specific protected-register unlock sequences.

## Integration Points
Compatible strings include `ti,am3352-rtc` and `ti,da830-rtc`, while platform IDs cover `omap_rtc`, `am3352-rtc`, and `da830-rtc`. Wakeup uses the alarm IRQ. Scratch registers are exposed as `omap_rtc_scratch` nvmem. PMIC controller mode can own global `pm_power_off`.

## Risks
Register access windows are short and depend on BUSY polling with only a bounded delay and no explicit error return. The driver mutates `rtc_time` fields during BCD conversion. Global `pm_power_off` ownership must be carefully released on remove. Comments note unresolved wake behavior on some platforms during suspend.

## Test/Build Signals
Build with RTC, platform, OF, PM runtime, pinctrl, and nvmem support. Runtime tests should cover supported type variants, time/alarm BCD conversion, timer and alarm IRQ paths, suspend wake, external clock selection, nvmem scratch read/write, pinconf settings, and PMIC power-off programming where applicable.
