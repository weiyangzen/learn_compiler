# Research: sources/linux/drivers/ptp/ptp_idt82p33.c

## Purpose
`ptp_idt82p33.c` is the Renesas/IDT 82P33xxx PTP Hardware Clock driver. It loads firmware, configures PLL/TOD channels, registers PHCs, supports time get/set/adjust/frequency/phase operations, periodic outputs, and polled external timestamp events.

## Important APIs/Data Structures
- State comes from `struct idt82p33` and `struct idt82p33_channel` in `ptp_idt82p33.h`.
- Time conversion helpers translate the 10-byte TOD format to/from `timespec64`.
- EXTTS helpers map reference clocks to TOD triggers, arm reads, detect one-shot mode, poll channel status, and report events.
- PHC callbacks include `idt82p33_gettime()`, `idt82p33_settime()`, `idt82p33_adjtime()`, `idt82p33_adjfine()`, `idt82p33_adjwritephase()`, `idt82p33_getmaxphase()`, `idt82p33_enable()`, and `idt82p33_verify_pin()`.
- Probe/remove are `idt82p33_probe()` and `idt82p33_remove()` with a platform driver.

## Control Flow
Probe allocates driver state, obtains the parent regmap/MFD lock, initializes delayed EXTTS work, loads firmware records from `firmware` or default `idt82p33xxx.bin`, checks/configures PLL and output masks, initializes enabled channels, registers PHCs, and starts polling work for EXTTS channels. Time reads can trigger TOD snapshots and convert status bytes; set-time writes TOD registers and may calculate write overhead. Adjtime chooses immediate, internal-triggered, or delayed-work workaround paths depending on delta thresholds. Adjfine programs DPLL frequency control; phase adjustment writes phase offset within limits or uses double-DCO behavior. `enable()` dispatches PTP requests to EXTTS, PEROUT, and TOD/output controls.

## Dependencies
The driver depends on platform devices, firmware loader, regmap, Renesas/IDT MFD register definitions in `linux/mfd/idt82p33_reg.h`, delayed work, PTP clock kernel APIs, and shared parent-device locking.

## Integration Points
Kconfig symbol `PTP_1588_CLOCK_IDT82P33` and Makefile object `ptp_idt82p33.o` build this driver. It is instantiated by an MFD parent, registers one PHC per enabled PLL/TOD channel, reports EXTTS events through `ptp_clock_event()`, and exposes module parameters for firmware selection and phase snap threshold.

## Risks
Firmware loading and mask programming define which PLL/TOD channels are active; bad masks can register wrong PHCs or drive wrong outputs. Adjtime has multiple timing-sensitive paths with write-overhead measurement and workaround delayed work. EXTTS is polled and must discard stale/synthetic events correctly after arming. Phase/frequency limits are hardware-specific and must be enforced to avoid invalid DPLL writes.

## Test/Build Signals
Signals include firmware request success, mask display logs, PHC registration for expected PLLs, PTP get/set/adjfine/adjtime/adjphase behavior, PEROUT output enable/disable, EXTTS event delivery and one-shot rearming, and removal canceling work and unregistering all PHCs.
