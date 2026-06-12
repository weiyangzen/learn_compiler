# Research: sources/linux/drivers/rtc/rtc-renesas-rtca3.c

## Purpose
This platform driver supports the Renesas RZ/G3S RTCA-3 on-chip RTC. It provides BCD calendar time, alarm handling, automatic time error adjustment through RTC offset APIs, runtime PM/reset handling, and wake behavior with hardware-specific alarm setup sequencing.

## Important APIs/data structures
`struct rtca3_priv` stores MMIO base, RTC device, reset control, completion for alarm setup, atomic alarm setup step, spinlock, adjustment calibration values, and wakeup IRQ. `rtca3_ops` supplies time, alarm, alarm IRQ enable, and offset operations. `enum rtca3_alrm_set_step` models the multi-step alarm setup that waits for periodic IRQs.

## Control flow
Probe maps MMIO, enables runtime PM, deasserts reset, registers a cleanup action, gets the always-on counter clock, initializes locks/completion, performs initial setup, requests alarm/period/carry IRQs, enables wakeup, allocates the RTC, sets range, and registers it. Initial setup derives ppb-per-cycle values from the 32 kHz clock, configures 24-hour calendar mode, resets and starts the RTC if needed, enables automatic adjustment, waits required hardware intervals, and programs periodic IRQ rate to 1/64 second. Time reads clear carry, read counters, retry on carry up to five times, and decode BCD. Time sets stop the RTC, write counters, perform dummy reads, and restart. Alarm set disables AIE, writes alarm registers with enable bits, performs dummy reads, enables periodic IRQ, waits for two 1/64-second periodic interrupts via completion, then enables AIE as requested.

## Dependencies
The driver depends on platform devices, MMIO, RTC core, BCD and bitfield helpers, clocks, resets, runtime PM, completions, atomic operations, spinlocks, polling helpers, interrupts, and OF matching.

## Integration points
OF compatible is `renesas,rz-rtca3`. Named IRQs `alarm`, `period`, and `carry` must exist. The counter clock must remain always-on. Wakeup uses the alarm IRQ. The RTC offset API maps to hardware RADJ/AADJP adjustment modes.

## Risks
Alarm setup is timing-sensitive and can fail or leave PIE enabled if completion does not arrive; failure cleanup explicitly disables PIE. The cleanup path log says "de-assert reset" while asserting reset, a message mismatch worth noting. The resume path has a deep-sleep alarm expiry heuristic that may synthesize an RTC alarm event. Time reads assume carries occur once per second because carry IRQ handling is not implemented. Offset programming must clear RADJ before changing ADJP.

## Test/build signals
Build signals require PM runtime, reset, clock, IRQ, RTC, and OF support. Runtime signals include initial setup polling success, named IRQ request success, read/write time with carry retry, alarm setup completion via periodic IRQs, offset read/write round trips, suspend rejection during alarm setup, wake IRQ enable/disable, and deep-sleep alarm cleanup behavior.
