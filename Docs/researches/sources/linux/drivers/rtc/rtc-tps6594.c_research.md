# Research: sources/linux/drivers/rtc/rtc-tps6594.c

## Purpose
This file implements the RTC class driver for the TPS6594 PMIC. It exposes wall-clock time, alarm, wakeup, and oscillator compensation through the Linux RTC framework while using the parent MFD device's regmap for register access.

## Important APIs/Data Structures
- `struct tps6594_rtc` stores the registered `rtc_device` and the alarm IRQ number.
- `tps6594_rtc_ops` wires the driver into RTC core callbacks: `read_time`, `set_time`, `read_alarm`, `set_alarm`, `alarm_irq_enable`, `read_offset`, and `set_offset`.
- Time and alarm registers are BCD encoded; `NUM_TIME_REGS` includes weekday, while `NUM_TIME_ALARM_REGS` omits it.
- Offset support maps RTC ppb offsets to a signed 16-bit compensation register using `TICKS_PER_HOUR`, `PPB_MULT`, `MIN_OFFSET`, and `MAX_OFFSET`.

## Control Flow
Probe allocates the private state and RTC device, enables the crystal oscillator, verifies the RTC is running or starts it briefly, registers the threaded alarm IRQ, enables wakeup, sets a 2000-2099 range, and registers the RTC. Time reads first verify `TPS6594_BIT_RUN`, pulse `GET_TIME` to latch coherent shadow registers, bulk-read BCD fields, and convert to `rtc_time`. Time writes stop the RTC, bulk-write BCD values, then restart it. Alarm programming disables alarm IRQs before writing alarm registers and re-enables them only if requested. Suspend enables IRQ wake; resume checks startup interrupt state, clears a pending alarm bit, reports an RTC alarm event, and disables IRQ wake.

## Dependencies
The driver depends on the TPS6594 MFD definitions in `linux/mfd/tps6594.h`, regmap helpers, platform-device binding, threaded IRQ support, BCD conversion, and the RTC class core.

## Integration Points
It is registered as the `"tps6594-rtc"` platform driver and relies on the parent MFD drvdata for `struct tps6594`. The alarm IRQ is looked up by the MFD IRQ name `TPS6594_IRQ_NAME_ALARM`. RTC offset sysfs visibility is enabled indirectly because the ops table provides `set_offset`.

## Risks
Time range is limited to 2000-2099 by two-digit year handling. The STOP_RTC bit naming is easy to misread because set and clear are used as start/stop operations per hardware semantics. Offset conversion must preserve rounding and sign inversion; mistakes would silently skew RTC calibration. Interrupt handling reports an alarm after reading status but does not decode multiple RTC status causes.

## Test/Build Signals
Build coverage comes from compiling this platform driver with the TPS6594 MFD headers available. Runtime signals include successful `devm_rtc_register_device`, alarm IRQ delivery via `rtc_update_irq(... RTC_AF)`, valid offset read/write behavior through RTC sysfs, and suspend/resume wakealarm behavior.
