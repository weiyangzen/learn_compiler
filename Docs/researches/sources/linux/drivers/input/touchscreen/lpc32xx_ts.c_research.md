# Research: sources/linux/drivers/input/touchscreen/lpc32xx_ts.c

## Purpose

This file drives the LPC32xx built-in touchscreen controller. It configures the controller registers, clocks the ADC during active use, drains FIFO samples in the IRQ handler, and reports single-touch X/Y plus `BTN_TOUCH`.

## Important APIs/Data Structures

- `struct lpc32xx_tsc` holds the input device, MMIO base, IRQ, and controller clock.
- Register definitions cover status, selection, control, FIFO, timing, min/max, and auxiliary ADC registers.
- `lpc32xx_setup_tsc()` enables the clock and programs FIFO depth, sample sizes, coordinate limits, timings, and auto mode.
- `lpc32xx_ts_interrupt()` reads up to four FIFO samples and reports either averaged coordinates or pen release.
- PM callbacks stop/start the controller or enable IRQ wake depending on wakeup policy.

## Control Flow

Probe maps the MMIO resource, gets the clock and IRQ, allocates an input device, sets X/Y ranges to the 10-bit ADC range, requests the IRQ, registers input, and enables device wakeup. Input open calls setup, which enables the clock and starts automatic capture. Input close disables auto mode and unprepares the clock. The IRQ handler discards samples on FIFO overrun, otherwise reads four samples, uses the second and third samples for averaged coordinates if the last sample still indicates pen down, or reports release.

## Dependencies

The driver depends on platform resources, MMIO access, clocks, IRQs, input core, optional OF matching for `nxp,lpc3220-tsc`, and PM support. It uses raw register access through `__raw_readl()` and `__raw_writel()`.

## Integration Points

It binds as platform driver `ts-lpc32xx` / alias `lpc32xx_ts`. Device tree must provide the controller MMIO resource, IRQ, and clock. Userspace receives a host-bus single-touch input device.

## Risks

The interrupt path assumes enough FIFO data exists to inspect `rv[3]`; under unusual short reads, validity depends on the `idx == 4` guard. Clock state is tied to input open count, so suspend/resume must not stop an unopened device. FIFO overrun drops all pending samples. Fixed sample timings may need board-level validation for noisy panels.

## Test/Build Signals

Build requires clock, OF, platform, and input support. Runtime tests should verify open enables the clock, close disables it, FIFO overrun recovery clears samples, pen-down reports averaged coordinates, pen-up reports `BTN_TOUCH` release, and wakeup-enabled suspend uses IRQ wake instead of powering down the controller.
