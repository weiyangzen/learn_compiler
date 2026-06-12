# Research: sources/linux/drivers/rtc/rtc-stm32.c

## Purpose
This file implements the STM32 RTC driver across STM32, STM32H7, STM32MP1, and STM32MP25 variants. It covers BCD calendar time, Alarm A, wake IRQs, backup-domain access, prescaler setup, optional LSCO and alarm output pinmux, and STM32MP25 RIF access checks.

## Important APIs and Data Structures
`struct stm32_rtc_registers`, `struct stm32_rtc_events`, and `struct stm32_rtc_data` describe per-variant register offsets, event bits, clear semantics, clock requirements, DBP needs, RIF protection, and output capabilities. `struct stm32_rtc` stores the RTC device, MMIO base, syscon DBP regmap, clocks, variant data, alarm IRQ, and optional LSCO gate. The file also defines a pinctrl and pinmux provider for `lsco` and `alarm-a`.

## Control Flow
Probe maps MMIO, selects variant data from OF match, optionally enables backup-domain write access through `st,syscfg`, obtains and enables `pclk` and `rtc_ck`, checks RIF resources on protected variants, computes prescalers for a 1 Hz calendar clock, initializes 24-hour mode, sets wake IRQ, registers the RTC device, requests a threaded alarm IRQ, cleans output configuration, registers pinctrl, and reports uninitialized calendar or hardware revision. Time setting unlocks WPR, enters init mode, writes TR/DR BCD fields, exits init mode, waits for synchronization, and relocks. Alarm setting validates the date is within the hardware-supported upcoming-month window, disables Alarm A, waits for writable alarm state, writes `ALRMAR`, and toggles IRQ enable. The alarm IRQ reports `RTC_AF` and clears event flags using variant-specific semantics.

## Dependencies
Dependencies include MMIO, clocks, syscon/regmap for backup-domain protection, PM wake IRQ helpers, pinctrl, clk provider APIs, OF compatibles `st,stm32-rtc`, `st,stm32h7-rtc`, `st,stm32mp1-rtc`, and `st,stm32mp25-rtc`, plus RTC and BCD helpers.

## Integration Points
It integrates with the RTC core, wake IRQ framework, pinctrl subsystem, optional LSCO clock provider, and STM32 system configuration registers. The variant table is the central integration contract for new STM32 RTC layouts.

## Risks
The driver is highly variant-sensitive: wrong offsets, clear semantics, DBP policy, or RIF checks can block time or alarm access. Prescaler calculation balances exact 1 Hz accuracy versus power preferences. Alarm hardware cannot encode month/year, so the driver restricts valid alarms to about one month ahead. WPR unlock/lock and init-mode polling must be preserved around writes.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_STM32`, pinctrl, clock, and syscon support. Runtime checks should include each compatible variant, DBP enable/disable, RIF-denied probe on MP25, 1 Hz prescaler programming for different `rtc_ck` rates, alarm IRQ and wake behavior, LSCO and alarm pinmux selection, suspend/resume sync, and date-range rejection for unsupported alarms.
