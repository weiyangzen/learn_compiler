# Research: sources/linux/drivers/rtc/rtc-fm3130.c

## Purpose
This file implements an I2C RTC driver for the Ramtron FM3130. It supports calendar time, alarm registers, alarm enable control, and probe-time cleanup of calibration/read/write/oscillator/low-battery state.

## Important APIs and Data Structures
- `struct fm3130` caches register addresses, register bytes, four prepared I2C messages, client pointer, RTC pointer, and validity flags.
- `fm3130_rtc_mode()` toggles normal/read/write modes in the control register.
- `fm3130_rtc_ops` exposes time, alarm, and alarm IRQ enable methods.
- `fm3130_probe()` performs initial bulk reads, status cleanup, sanity checks, and RTC registration.

## Control Flow
Probe verifies I2C and SMBus write-byte support, allocates state, prepares I2C messages for time and alarm reads, reads all initial time/alarm data, disables calibration and stale read/write modes, starts the oscillator if needed, clears low-battery and power-on-reset flags, configures alarm write-protect control, validates alarm/time registers, and registers the RTC even if data is invalid. Reads enter read mode, transfer clock registers, leave normal mode, and decode BCD fields. Set-time enters write mode, writes each clock register with SMBus byte writes, exits normal mode, and marks data valid. Alarm operations read/write five alarm registers and use control bits `AEN` and `CAL` to enable or disable alarm behavior.

## Dependencies
The driver depends on I2C combined transfers, SMBus byte data writes, RTC core, BCD helpers, and module infrastructure. It does not request an IRQ, even though alarm enable control is implemented.

## Integration Points
It binds as I2C driver `rtc-fm3130` with ID `fm3130`. User space gets RTC time and alarm programming; alarm delivery depends on board-level behavior because there is no interrupt handler in this driver.

## Risks
`read_time()` and `read_alarm()` return `-EIO` until probe deems cached register contents sane or until user space writes new values. Alarm sanity checking appears to inspect RTC registers rather than the alarm register range for some fields, so validation may be imperfect. Year handling assumes 20YY. There is no locking around the shared register cache and no IRQ delivery path.

## Test/Build Signals
Build with FM3130 RTC support and an adapter supporting `I2C_FUNC_I2C | I2C_FUNC_SMBUS_WRITE_BYTE_DATA`. Runtime checks should cover probe status warnings, recovery from invalid time via set-time, alarm register writes with wildcard `0x80`, and control-bit transitions for read/write/normal modes.
