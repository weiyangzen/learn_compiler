# Research: sources/linux/drivers/ptp/ptp_fc3.h

## Purpose
`ptp_fc3.h` defines the private state and constants for the Renesas/IDT FemtoClock3 Wireless PTP driver.

## Important APIs/Data Structures
- `FW_FILENAME` names the default firmware image `idtfc3.bin`.
- `MAX_FFO_PPB` bounds frequency offset control and `TDC_GET_PERIOD` defines the auxiliary TDC sampling cadence.
- `struct idtfc3` embeds `ptp_clock_info`, registered `ptp_clock`, device/MFD/regmap pointers, shared lock, hardware parameter block, sync/subcounter conversion state, TDC offset sign/APLL frequency/time reference frequency/FOD, low-pass filter mode, software timecounter values, update periods/timeouts, and TOD write overhead.

## Control Flow
The header has no executable control flow. `ptp_fc3.c` initializes `struct idtfc3` during probe, uses it in all PHC callbacks, and tears it down on platform removal.

## Dependencies
It depends on Linux ktime, PTP clock, and regmap headers. The `struct idtfc3_hw_param` member is supplied by the relevant MFD/register definitions included by the C file or transitive headers.

## Integration Points
This is private to `ptp_fc3.c` and the `ptp_fc3.o` module built by `PTP_1588_CLOCK_FC3W`.

## Risks
The state structure mixes hardware calibration data and live timecounter state under a shared lock; any new user must respect locking. Constants must remain aligned with hardware firmware expectations.

## Test/Build Signals
Build signals include successful type resolution for `struct idtfc3_hw_param` and PTP/regmap types. Runtime confidence comes indirectly from `ptp_fc3.c` probe and PHC operation tests.
