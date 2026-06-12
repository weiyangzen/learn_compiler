# Research: sources/linux/drivers/rtc/rtc-pcap.c

## Purpose
This driver supports the Motorola EZX PCAP RTC. It exposes seconds/day based time and alarm registers through the RTC framework and reports 1 Hz update plus alarm interrupts.

## Important APIs/Data Structures
- `struct pcap_rtc` stores the parent `pcap_chip` and RTC device.
- `pcap_rtc_ops` provides read/set time, read/set alarm, and alarm IRQ enable.
- `pcap_rtc_irq()` maps PCAP IRQ sources to `RTC_UF` or `RTC_AF`.
- Parent MFD helpers `ezx_pcap_read()`, `ezx_pcap_write()`, and `pcap_to_irq()` provide hardware access.

## Control Flow
Probe allocates state, obtains the parent PCAP chip, allocates the RTC, sets ops and range, maps the 1 Hz and time-of-day alarm IRQs, requests both IRQs, and registers the RTC. Time and alarm reads combine a seconds-since-midnight register with a day counter register and convert to `rtc_time`. Writes split `rtc_tm_to_time64()` seconds into time-of-day and day fields. Alarm IRQ enable simply enables or disables the parent PCAP alarm IRQ line.

## Dependencies
The driver depends on the Motorola EZX PCAP MFD, platform device creation, RTC core APIs, and PCAP IRQ translation.

## Integration Points
The driver binds as platform driver `pcap-rtc`. The RTC range is based on a 14-bit day counter. Update IRQs are requested and reported, but only alarm IRQ enable is exposed through RTC class ops.

## Risks
Parent register access return values are ignored, so bus or MFD failures are not propagated. Alarm reads do not populate `enabled` or `pending`. `pcap_rtc_irq_enable()` directly calls `enable_irq()`/`disable_irq()` and can be unbalanced if upper layers call it redundantly. There is no explicit wakeup configuration.

## Test/Build Signals
Build with EZX PCAP MFD, platform, and RTC support. Runtime checks should include day/time split conversion, alarm register programming, both IRQ sources reporting correct RTC flags, and behavior when alarm IRQ is disabled and re-enabled repeatedly.
