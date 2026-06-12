# Research: sources/linux/drivers/rtc/rtc-imxdi.c

## Purpose
This file implements the Freescale/NXP i.MX DryIce RTC driver. DryIce is a secure/tamper-monitoring low-power block with a 47-bit 32 kHz counter; this driver exposes seconds-level RTC time and alarms while managing DryIce security state, synchronized writes, and tamper reporting.

## Important APIs and Data Structures
- `struct imxdi_dev` stores platform device, RTC, MMIO base, clock, cached DSR, interrupt lock, write wait queue, write mutex, and deferred alarm work.
- `dryice_rtc_ops` provides time, alarm, and alarm IRQ operations.
- State handlers `di_handle_valid_state()`, `di_handle_invalid_state()`, `di_handle_failure_state()`, and `di_handle_invalid_and_failure_state()` recover or reject DryIce states.
- `di_write_wait()` serializes low-power-domain writes and waits for write-complete or write-error interrupts.
- `dryice_irq()` handles security violation, write completion/error, and alarm interrupts.

## Control Flow
Probe maps MMIO, gets normal and optional security IRQs, initializes locks/waitqueue/work, allocates RTC, enables the clock, masks interrupts, calls `di_handle_state()` to recover or validate DryIce, requests IRQs, enables wake support, assigns RTC ops/range, and registers the RTC. Reads return the seconds register `DTCMR`. Set-time checks lock/security state, zeroes fractional `DTCLR`, writes seconds to `DTCMR`, and ensures `DCR_TCE` is set using synchronized writes. Alarm set writes `DCAMR` and toggles `DIER_CAIE`. Alarm IRQ handling masks CAIE in hard IRQ context and schedules work; work clears `DSR_CAF` using `di_write_wait()` and reports `RTC_AF | RTC_IRQF`.

## Dependencies
The driver depends on platform MMIO/IRQ resources, clock framework, PM wake IRQ helpers, RTC core, workqueues, wait queues, spinlocks, mutexes, delays, and OF matching for `fsl,imx25-rtc`.

## Integration Points
It binds as platform driver `imxdi_rtc`. The normal IRQ supports write-complete and alarm processing; the optional second IRQ reports security violations. User space sees RTC time/alarm while kernel logs tamper state and may require main or battery power cycling for locked failure modes.

## Risks
DryIce state transitions are security-sensitive; clearing or masking tamper sources incorrectly can hide real events. Reading DSR has side effects by clearing WCF, so the driver carefully serializes some paths. `di_write_wait()` has a one-millisecond timeout and may continue after warning, depending on flags. Some failure states are unrecoverable in software and probe fails. Alarm time is seconds-only; fractional alarm register is not used.

## Test/Build Signals
Build with i.MX DryIce support and an `fsl,imx25-rtc` node. Runtime checks should cover valid, non-valid, and failure-state boot scenarios, synchronized write completion, write-error handling, alarm IRQ to workqueue delivery, wake IRQ registration, and clock disable on probe/remove failure paths.
