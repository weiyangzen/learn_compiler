# Research: sources/linux/drivers/rtc/rtc-mxc_v2.c

## Purpose
This driver supports the i.MX53 low-power secure RTC block. It provides seconds-based time, alarm, wake IRQ, and initialization-state handling.

## Important APIs/Data Structures
- `struct mxc_rtc_data` stores the RTC device, MMIO base, clock, spinlock, and IRQ.
- SRTC register and bit macros cover LP counter, alarm, control, status, and glitch detector registers.
- `mxc_rtc_lock()` and `mxc_rtc_unlock()` combine register spinlock protection with clock enable/disable.
- `mxc_rtc_ops` provides time and alarm operations.

## Control Flow
Probe maps MMIO, gets the clock, initializes locking, obtains IRQ, configures wake IRQ, enables the clock, initializes the glitch detector, clears LP status, exits init and non-valid states by polling status flags, allocates the RTC, disables the clock, requests the IRQ, and registers. Time reads enable the clock and read the secure counter MSB register as seconds. Time writes lock, write seconds, and synchronize writes across the LP domain. Alarm setup writes the alarm register, clears pending alarm status, synchronizes, toggles alarm/wakeup bits, and synchronizes again. The IRQ handler enables the clock under lock, reads status/control, reports alarm if enabled, disables further alarm/wake bits, clears status, synchronizes, and disables the clock.

## Dependencies
The driver depends on platform MMIO, a clock, one IRQ, compatible `fsl,imx53-rtc`, PM wakeirq support, and RTC core APIs.

## Integration Points
Wakeup is configured through `device_init_wakeup()` and `dev_pm_set_wake_irq()`. The RTC range is `U32_MAX`, matching a 32-bit seconds register.

## Risks
Low-power-domain synchronization can fail only by logging `dev_err_once()` inside `mxc_rtc_sync_lp_locked()`; most callers continue after a stuck counter. `mxc_rtc_read_time()` reads only `SRTC_LPSCMR`; the file names it MSB, so hardware semantics should confirm it is the intended seconds source. Clock enable failures in IRQ context return `IRQ_NONE`.

## Test/Build Signals
Build with platform, clock, PM wakeirq, and RTC support. Runtime validation should cover init-state polling, clock gating, time set/read, alarm IRQ one-shot behavior, wake from suspend, and remove-time clock unprepare.
