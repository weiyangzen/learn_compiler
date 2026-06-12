# Research: sources/linux/drivers/rtc/rtc-hym8563.c

## Purpose
This file implements an I2C RTC driver for the Haoyu HYM8563. It supports time, minute-resolution alarms, optional wake IRQs, and optional registration of the chip's clock-output pin as a common-clock provider.

## Important APIs and Data Structures
- `struct hym8563` stores the I2C client, RTC device, and optional `clk_hw`.
- `hym8563_rtc_ops` exposes time, alarm, and alarm IRQ operations.
- `hym8563_clkout_ops` implements prepare/unprepare/rate selection for 32768, 1024, 32, and 1 Hz outputs when common clock is enabled.
- `hym8563_init_device()` clears STOP, disables interrupts, and clears pending alarm/timer flags.

## Control Flow
Probe allocates state and RTC, initializes the chip, optionally requests a threaded low-level IRQ, marks wakeup-capable when appropriate, checks the VL flag, sets alarm-minute feature and clears update-interrupt feature, optionally registers clkout, and registers the RTC. Time read block-reads seven BCD registers and rejects invalid VL state. Time set validates 2000-2099, stops the RTC, writes the seven fields, and restarts it. Alarm set disables AIE, writes minute/hour/day/week fields with per-field disable bits, then re-enables according to the requested state. The IRQ handler clears `HYM8563_CTL2_AF` under RTC lock.

## Dependencies
The driver depends on I2C/SMBus block access, BCD helpers, RTC core, IRQ and PM sleep helpers, OF matching, device properties, and optional common-clock APIs.

## Integration Points
It binds to `haoyu,hym8563` or I2C ID `hym8563`. Firmware can provide `wakeup-source` and `clock-output-names`. User space sees an RTC with minute-resolution alarm metadata and optionally a registered clock provider.

## Risks
The alarm IRQ handler clears the alarm flag but does not call `rtc_update_irq()`, so alarm notification semantics depend on RTC core polling or are incomplete. The century bit is intentionally ignored, limiting range to 2000-2099. Clock-output registration return is ignored in probe. Without IRQ, alarm registers are still operable but wake/event behavior is limited.

## Test/Build Signals
Build with HYM8563 RTC support and optionally `CONFIG_COMMON_CLK`. Runtime checks should include VL invalid-time rejection, stop/write/start time set sequence, minute-granularity alarm fields, IRQ flag clearing, suspend/resume wake IRQ behavior, and optional clkout rate programming.
