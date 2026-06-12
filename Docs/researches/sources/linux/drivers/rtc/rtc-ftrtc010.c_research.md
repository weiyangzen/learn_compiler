# Research: sources/linux/drivers/rtc/rtc-ftrtc010.c

## Purpose
This file implements the Faraday FTRTC010/Gemini SoC RTC driver. It compensates for hardware that cannot be read or written directly as absolute time by maintaining an offset in the `RECORD` register.

## Important APIs and Data Structures
- `struct ftrtc010_rtc` stores MMIO base, IRQ number, and optional `PCLK`/`EXTCLK` handles.
- `ftrtc010_rtc_ops` provides `.read_time` and `.set_time`.
- Register offsets identify second/minute/hour/day counters, alarm registers, record offset, and control register.
- `ftrtc010_rtc_interrupt()` is a placeholder that only returns `IRQ_HANDLED`.

## Control Flow
Probe allocates state, enables optional PCLK and EXTCLK, gets an IRQ, maps MMIO, allocates an RTC, reads current hardware counters, computes `range_min` from the current raw counter value and `range_max` as `U32_MAX + range_min`, requests the IRQ, and registers the RTC. `read_time()` reads raw day/hour/min/sec plus `RECORD`, computes `offset + elapsed_counter_seconds`, and converts to `rtc_time`. `set_time()` computes a new offset by subtracting current raw counter seconds from requested epoch seconds, writes it to `RECORD`, and writes `0x01` to control.

## Dependencies
The driver depends on platform resources, MMIO, RTC core, clock framework, OF matching, and IRQ infrastructure. It does not implement alarm operations despite alarm registers.

## Integration Points
It binds as `rtc-ftrtc010` and supports `cortina,gemini-rtc` and `faraday,ftrtc010`. Board firmware should provide clocks named `PCLK` and `EXTCLK` when required by hardware.

## Risks
The IRQ handler does not inspect or clear interrupt status, so requesting an IRQ may mask unimplemented alarm behavior. Optional clock get failures are logged but not fatal; clock cleanup checks `IS_ERR()` before disable. The raw counter arithmetic uses 32-bit register values and offset math, so wraparound behavior depends on the computed RTC range.

## Test/Build Signals
Build with FTRTC010 support on a platform exposing MMIO and IRQ resources. Runtime checks should verify optional clock enable/disable, offset-based set/read round trips, computed range bounds, and no interrupt storm from the placeholder handler.
