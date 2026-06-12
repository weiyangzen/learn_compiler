# Research: sources/linux/drivers/ptp/ptp_netc.c

## Purpose

This file implements the NXP NETC V4 PCI timer as a PTP hardware clock. It supports PHC get/set/adjust operations, PPS, periodic outputs through FIPER channels, external timestamp inputs, MSI-X interrupts, and optional reference clock selection from device-tree clocks.

## Important APIs/Data Structures

- `struct netc_timer` is the driver-private state: PCI device, mapped registers, spinlock, PTP clock, clock configuration, interrupt state, revision data, alarm allocation, PPS channel, and three `struct netc_pp` periodic pulse slots.
- `struct netc_pp` records whether a FIPER channel is PPS or PEROUT, its alarm ID, period, start time, and enabled state.
- `netc_timer_ptp_caps` declares the PHC operations, two alarms, one PPS source, three periodic outputs, two external timestamp inputs, loopback support, and strict rising/falling edge flags.
- Register helpers wrap 64-bit counter, offset, alarm, current-time, and FIPER programming.

## Control Flow

- PCI probe resets and enables the device, requests BAR memory, maps registers, reads the NETC IP revision, parses reference clock data, initializes MSI-X, initializes timer registers, and registers the PTP clock.
- Timer initialization enables the timer clock domain, programs prescaler and fixed-point period compensation, disables FIPER channels, initializes the hardware counter to real time, and writes `TMR_ADD`.
- `gettimex64()` reads system pre/post timestamps around `NETC_TMR_CUR_TIME`; `settime64()` disables FIPERs, clears offset, writes the counter, then restores FIPERs.
- `adjfine()` computes a new fixed-point period and updates integral/fractional period fields; if the integral period changes, FIPER channels are temporarily disabled.
- `adjtime()` changes `TMR_OFF` rather than `TMR_CNT` to avoid counter write latency.
- `enable()` dispatches PPS, PEROUT, and EXTTS requests to dedicated helpers, allocating FIPER and alarm resources as needed.
- The ISR clears masked timer events, resets one-shot alarm registers, emits PPS events, and drains ETTS FIFOs into PTP external timestamp events.
- Remove disables event masks and timer control, unregisters the PTP clock, frees MSI-X, unmaps registers, and disables PCI resources.

## Dependencies

- PCI core, MSI-X allocation, DMA mask setup, and BAR mapping.
- NXP NETC register access helpers from `linux/fsl/netc_global.h`.
- PTP core APIs including `ptp_clock_event()`, `ptp_read_system_prets()`, and `ptp_read_system_postts()`.
- Optional clocks from device tree via `devm_clk_get_optional_enabled()`.
- Kernel fixed-point helpers, bitfield helpers, spinlocks, and interrupt APIs.

## Integration Points

- Userspace PHC tools interact with `/dev/ptpN` for time, frequency, PPS, PEROUT, and EXTTS operations.
- The platform can provide clock sources named `ccm` or `ext`; absent clocks default to NETC system clock at 333333333 Hz.
- The timer exposes three FIPER channels; PPS can claim a channel dynamically, and PEROUT requests use the requested channel index.
- External timestamp configuration maps PTP edge flags to `TMR_ETEP(index)` and interrupt masks.

## Risks

- Alarm and FIPER allocation is shared between PPS and PEROUT; conflicting requests can return `-EBUSY`.
- Revision `NETC_REV_4_1` reduces usable alarm count to one, which can constrain concurrent periodic features.
- PEROUT period validation depends on current integral period and generated clock period; invalid periods are rejected.
- The EXTTS FIFO is drained in a loop until no valid bit remains, but all-zero timestamp values are discarded as invalid.
- The fixed-point period programming must disable FIPERs when the integral period changes to avoid malformed output pulses.

## Test/Build Signals

- Build signal: requires PCI, PTP clock core, NETC global access helpers, and clock framework support.
- Probe signal: PCI device `0x1131:0xee02` should map BAR 0, allocate one MSI-X vector, and register `NETC Timer PTP clock`.
- Runtime signal: PHC get/set/adj operations should work, `PTP_CLK_REQ_PPS` should emit PPS events, and three PEROUT channels should program FIPER outputs.
- EXTTS signal: enabling rising or falling edge on index 0 or 1 should produce `PTP_CLOCK_EXTTS` events from ETTS registers.
- Failure signal: logs about unavailable FIPERs or ALARMs indicate resource contention between PPS and PEROUT users.
