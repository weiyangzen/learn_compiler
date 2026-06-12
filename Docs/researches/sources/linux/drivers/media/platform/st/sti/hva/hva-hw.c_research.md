# Research: sources/linux/drivers/media/platform/st/sti/hva/hva-hw.c

## Purpose
This file manages the HVA hardware block: MMIO register definitions, IRQ handling, platform resource acquisition, clock/runtime PM setup, hardware reset/configuration, task submission, and optional register dumping.

## Important APIs/data structures
Exported APIs include `hva_hw_probe`, `hva_hw_remove`, `hva_hw_runtime_suspend`, `hva_hw_runtime_resume`, `hva_hw_execute_task`, and `hva_hw_dump_regs`. Internal IRQ handlers process normal completion and error interrupts. Hardware error enums map FIFO status codes and memory-interface errors to context `hw_err` state.

## Control flow
Probe maps registers, gets clocks/IRQs, initializes completions, configures runtime PM, resets/configures hardware, and records IP version. Normal IRQ top halves latch status and acknowledge interrupts; threaded handlers decode context IDs and mark per-context hardware error state before completing the wait. `hva_hw_execute_task` writes a command/task into the FIFO, waits for interrupt completion, checks timeout/error state, and returns status to the encoder backend. Runtime suspend/resume gate clocks.

## Dependencies
The file depends on Linux platform resources, IRQs, clocks, runtime PM, MMIO accessors, and HVA structures from `hva.h`/`hva-hw.h`.

## Integration points
`hva-h264.c` submits H.264 tasks through `hva_hw_execute_task`. The V4L2/platform layer calls probe/remove and PM hooks. Debugfs can call `hva_hw_dump_regs`.

## Risks
Context ID extraction from hardware status must match how tasks are submitted. Completion timeouts and error IRQs must not leave callers blocked. Clock/reset sequencing is hardware-sensitive. Register writes must preserve required memory-interface and clock-gating configuration.

## Test/build signals
Runtime signals include successful IP version read, IRQ registration, no timeout from `hva_hw_execute_task`, correct error reporting for HVA status codes, and clean runtime suspend/resume. Build signals come from linking into `st-hva`.
