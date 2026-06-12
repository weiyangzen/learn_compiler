# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_hw.c

## Purpose
This file manages Cedrus hardware resources: engine mode selection, output format registers, interrupt handling, watchdog recovery, runtime PM, clocks, reset, SRAM, reserved memory, IRQ request, MMIO mapping, and variant capability setup.

## Important APIs/Data Structures
Public functions are `cedrus_engine_enable()`, `cedrus_engine_disable()`, `cedrus_dst_format_set()`, `cedrus_hw_suspend()`, `cedrus_hw_resume()`, `cedrus_hw_probe()`, `cedrus_hw_remove()`, and `cedrus_watchdog()`. It consumes `struct cedrus_dev`, `struct cedrus_ctx`, and `struct cedrus_variant`.

## Control Flow
Probe reads match data, stores capabilities, requests IRQ, initializes reserved memory and SRAM, gets clocks/reset/MMIO, sets module clock rate, and enables runtime PM. Resume resets hardware and enables AHB/MOD/RAM clocks; suspend disables them and asserts reset. IRQ cancels the watchdog, asks the current codec for status, disables/clears codec interrupts, and finishes the mem2mem job. The watchdog resets hardware and completes the job with error.

## Dependencies
It depends on platform/OF APIs, reserved-memory APIs, DMA mapping, interrupts, clocks, resets, regmap headers, Sunxi SRAM helpers, V4L2 mem2mem, and Cedrus register definitions.

## Integration Points
`cedrus.c` calls probe/remove and registers runtime PM ops. `cedrus_video.c` starts/stops runtime PM around OUTPUT streaming. `cedrus_dec.c` schedules the watchdog before codec trigger. Codec setup calls engine and output-format helpers.

## Risks
The engine mode comment notes DDR assumptions for 32-bit memory. Watchdog recovery resets the whole engine, which can affect concurrent context assumptions. IRQ handling depends on current mem2mem private context still existing. Runtime PM fallback resumes hardware if runtime PM is disabled.

## Test/Build Signals
Probe logs and `/dev/video*` registration indicate hardware setup. Runtime signals include IRQ-driven job completion, no watchdog timeout logs, correct clock/reset sequencing under streamon/streamoff, and successful suspend/resume.
