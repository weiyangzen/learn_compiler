# Research: sources/linux/drivers/rtc/rtc-wilco-ec.c

## Purpose
This file implements a read/write RTC class driver backed by the Google Wilco Embedded Controller. It sends legacy EC mailbox commands to read or set the EC's CMOS time-of-day state.

## Important APIs/Data Structures
- `EC_COMMAND_CMOS`, `EC_CMOS_TOD_READ`, and `EC_CMOS_TOD_WRITE` identify the EC command path.
- `struct ec_rtc_read_request` and `struct ec_rtc_read_response` describe the binary read protocol.
- `struct ec_rtc_write_request` describes the BCD-encoded write protocol, including the EC's weekday convention.
- `wilco_ec_rtc_ops` exposes only `read_time` and `set_time`; there is no alarm support.

## Control Flow
Probe allocates an RTC device, attaches the ops table, restricts the range to 2000-2099, sets ownership, and registers the device. Reads build a `wilco_ec_message` of type `WILCO_EC_MSG_LEGACY`, send the static read request through `wilco_ec_mailbox()`, convert returned binary fields into `rtc_time`, validate the result with `rtc_valid_tm()`, and return `-EIO` on invalid EC data. Writes convert Linux `rtc_time` fields to BCD, compute the full year and EC weekday mapping where Saturday is zero, build the legacy mailbox request, and send it without expecting a response payload.

## Dependencies
The file depends on Wilco EC platform data (`linux/platform_data/wilco-ec.h`), the parent EC device stored as parent drvdata, RTC core, BCD conversion, platform driver registration, and time validation helpers.

## Integration Points
The platform driver name and alias are `"rtc-wilco-ec"`. The corresponding platform device is expected to be created by Chrome/Wilco EC core code. Userspace integration is standard `/dev/rtc*` and RTC sysfs time/date attributes, but wakealarm and offset are absent because the ops table does not provide them.

## Risks
The read protocol returns binary fields while writes require BCD fields, so any future refactor could easily convert one direction incorrectly. The EC weekday convention differs from Linux and matters for EC-controlled battery charging schedules. The driver trusts parent drvdata to be a valid `wilco_ec_device`. There is no synchronization beyond mailbox serialization, and no alarm support.

## Test/Build Signals
Build signals are availability of Wilco EC headers and RTC core. Runtime signals include mailbox command success, `rtc_valid_tm()` passing for read data, correct 2000-2099 range enforcement by RTC core, and successful set/read round trips on supported Wilco EC hardware.
