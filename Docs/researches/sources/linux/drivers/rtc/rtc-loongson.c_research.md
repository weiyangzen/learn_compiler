# Research: sources/linux/drivers/rtc/rtc-loongson.c

## Purpose
This file implements the Loongson RTC driver for TOY counter based RTC hardware. It provides RTC time, alarms, wakeup integration, and workarounds for Loongson variants whose RTC control or alarm registers cannot be safely accessed.

## Important APIs and Data Structures
`struct loongson_rtc_config` records the PM-domain offset and workaround flags. `struct loongson_rtc_priv` stores the regmap, PM-domain base, RTC device, spinlock, match data, and a `fix_year` compensation value for the hardware's 6-bit alarm year field. `loongson_rtc_ops` exposes normal RTC class operations.

## Control Flow
Probe maps the RTC MMIO resource, creates a 32-bit regmap, chooses OF or ACPI match data, allocates the RTC device, configures alarm support, clears UIE support, sets the 2000-2099 range, and registers the device. Reads bulk-read `TOY_READ0_REG` and `TOY_READ1_REG` and decode bitfields. Writes encode fields to `TOY_WRITE0_REG` and `TOY_WRITE1_REG`, then enable the TOY counter and oscillator unless blocked by the control workaround. Alarm setup writes `TOY_MATCH0_REG` and toggles PM-domain `RTC_EN`.

## Dependencies
The driver uses `regmap-mmio`, bitfield helpers, platform resources, OF and ACPI matching, RTC core, ACPI fixed event hooks, and direct PM-domain MMIO access. The PM-domain base is computed from the RTC register base and the model-specific offset.

## Integration Points
Device-tree compatibles include several Loongson SoCs, while ACPI uses `LOON0001`. Alarm wakeup integrates through platform IRQs and, on ACPI systems, `ACPI_EVENT_RTC`. PM status and enable registers are touched directly to enable/disable wake and clear fixed events.

## Risks
The `fix_year` alarm compensation is seeded by `read_time()`, so alarm behavior before a valid time read may be wrong. Variants with `LOONGSON_RTC_ALARM_WORKAROUND` intentionally clear alarm support. PM-base offset assumptions are tightly coupled to hardware layout. ACPI event handlers must be removed on driver removal to avoid stale callbacks.

## Test and Build Signals
Build should cover OF and ACPI configurations. Runtime validation should include time read/write, alarm IRQ clearing by zeroing `TOY_MATCH0_REG`, wake enable/disable in PM registers, ACPI fixed-event delivery, and no register hangs on workaround variants.
