# Research: sources/linux/drivers/rtc/rtc-cpcap.c

## Purpose
`rtc-cpcap.c` implements RTC support for Motorola CPCAP PMICs. It converts the PMIC's day plus time-of-day counters into Linux RTC time, supports alarm and update interrupts, and handles vendor-specific set-time sequencing.

## Important APIs/Data Structures
`struct cpcap_time` stores the PMIC representation: day, lower TOD byte, and upper TOD bits. `struct cpcap_rtc` keeps the parent regmap, RTC device, vendor id, alarm/update IRQ numbers, and enable state booleans. `cpcap_rtc_ops` provides time, alarm, and alarm IRQ enable callbacks.

## Control Flow
Probe obtains the parent regmap, allocates an RTC with range based on the 15-bit day counter, reads the vendor, requests the alarm IRQ and 1 Hz update IRQ, disables both IRQs initially, enables wakeup, and registers the RTC. Time reads sample `TOD2`, `DAY`, `TOD1`, then `TOD2` again; if the upper TOD wrapped, it rereads `DAY`. Time writes temporarily disable active IRQs and use different register write orders for ST versus other CPCAP vendors. Alarm programming writes `DAYA/TODA2/TODA1` and enables the alarm IRQ on success.

## Dependencies
The driver depends on the platform bus, parent CPCAP MFD regmap, `cpcap_get_vendor()`, RTC core, threaded IRQs, wakeup initialization, and CPCAP register definitions.

## Integration Points
It binds OF compatible `motorola,cpcap-rtc` as a CPCAP child platform device. The parent MFD supplies register access and two IRQ resources. RTC alarms are reported with `RTC_AF`; 1 Hz updates report `RTC_UF` if enabled.

## Risks
TOD/day rollover handling is necessary for coherent reads; changing read order can create one-day errors near midnight. Set-time ordering differs by vendor and may silently break on one chip family if unified. The update IRQ is requested and disabled mainly to suppress unwanted wakeups, so enable-state bookkeeping must stay consistent with explicit IRQ masking.

## Test/Build Signals
Build requires CPCAP MFD headers, regmap, platform, IRQ, and RTC support. Runtime checks should cover coherent reads near day rollover, set-time on both vendor paths, alarm IRQ delivery, disabled 1 Hz interrupt behavior, and wakeup capability registration.
