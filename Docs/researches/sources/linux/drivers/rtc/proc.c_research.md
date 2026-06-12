# Research: sources/linux/drivers/rtc/proc.c

## Purpose
`proc.c` implements the legacy `/proc/driver/rtc` view for the system RTC. It prints current time/date, alarm status, IRQ state, and optional driver-specific proc output for the RTC selected as hctosys.

## Important APIs And Data Structures
- `rtc_proc_add_device()` and `rtc_proc_del_device()` create and remove `driver/rtc`.
- `rtc_proc_show()` is the `seq_file` renderer.
- `is_rtc_hctosys()` selects the visible RTC using `CONFIG_RTC_HCTOSYS_DEVICE` or defaults to `rtc0`.
- `struct rtc_device`, `struct rtc_time`, and `struct rtc_wkalrm` provide the printed state.

## Control Flow
On registration, `rtc_proc_add_device()` creates a single proc file only for the hctosys RTC. Reads call `rtc_read_time()` and print `rtc_time`/`rtc_date` if successful, then call `rtc_read_alarm()` and print alarm time, alarm date, alarm IRQ, pending state, update IRQ, periodic IRQ, periodic frequency, and max user frequency. The output always reports `24hr: yes`, then calls the driver's optional `ops->proc()` hook.

## Dependencies
- RTC public APIs from `<linux/rtc.h>`.
- Procfs and seq_file infrastructure.
- Internal `rtc-core.h` declarations for proc add/remove integration.
- Optional `CONFIG_RTC_HCTOSYS_DEVICE` compile-time selection.

## Integration Points
- RTC class registration/removal calls the add/delete helpers.
- `rtc-at91sam9.c` uses the optional `.proc` callback to add update IRQ information.
- User space reads `/proc/driver/rtc` for legacy diagnostics.

## Risks
- `rtc_proc_show()` reads `rtc->ops` without taking `ops_lock`; class lifetime must ensure the proc entry cannot outlive the device.
- Only one RTC is exposed, so systems with multiple RTCs may hide the relevant device if hctosys selection is unexpected.
- Alarm output is omitted silently if `rtc_read_alarm()` fails, which can obscure unsupported alarm hardware versus transient errors.

## Test/Build Signals
- Build coverage should include both `CONFIG_RTC_HCTOSYS_DEVICE` configured and default `rtc0` selection.
- Runtime verification is a populated `/proc/driver/rtc` with expected hctosys device contents.
- Useful tests cover add/remove ordering, driver `.proc` output, and devices without alarm support.
