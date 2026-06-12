# Research: sources/linux/drivers/hid/hid-roccat-kovaplus.c

## Purpose
This driver supports the ROCCAT Kova[+] mouse. It exposes profile settings/buttons, info/control, actual profile/CPI/sensitivity state, tracks cached profile data, and forwards translated button reports to ROCCAT userspace.

## Important APIs/Data Structures
`struct kovaplus_device` stores five profile settings/button blocks, active profile, active CPI, active X/Y sensitivity, lock, and char-device state. `kovaplus_send_control()` selects profile settings or buttons. `kovaplus_convert_event_cpi()` normalizes firmware CPI event encodings. `struct kovaplus_roccat_report` is the userspace event payload.

## Control Flow
Initialization reads all five profile settings and button maps with short sleeps between transfers, then reads the actual profile and derives active CPI/sensitivity. Sysfs access is exact-size and protected by `kovaplus_lock`. The profile setter writes the actual-profile feature report, updates derived state, and emits a profile event. Raw report 3 updates cached state for profile, CPI, and sensitivity changes, then translates most button event types to a ROCCAT report while suppressing `PROFILE_2`.

## Dependencies
The driver depends on HID, USB, common2 helpers, ROCCAT char-device APIs, and `hid-roccat-kovaplus.h`.

## Integration Points
Only the mouse-protocol interface gets special state and char-device registration. Generic HID continues normal mouse handling. Per-profile read-only sysfs files select a profile page before reading.

## Risks
The initialization delay is device-specific and noted as required to avoid freezing, so timing changes are risky. Cached profile settings are used to derive active state and can become stale if writes happen outside this driver. CPI conversion handles special values 4 and 7 only.

## Test/Build Signals
Build validates sysfs macros and struct use. Runtime validation should check all five profile reads, active-profile writes, CPI/sensitivity updates from hardware events, and char-device event translation.
