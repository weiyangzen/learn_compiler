# Research: sources/linux/drivers/media/platform/qcom/iris/iris_core.c

## Purpose
`iris_core.c` implements core hardware/firmware lifecycle management for the Iris device. It initializes queues, powers the VPU, loads and boots firmware, sends HFI system initialization, waits for firmware readiness, and tears everything down.

## Important APIs/data structures
Exports are `iris_core_init()` and `iris_core_deinit()`. Internally it uses `iris_wait_for_system_response()`, `struct iris_core`, `core->state`, `core->core_init_done`, platform `hw_response_timeout`, HFI queue setup, firmware load/unload, and VPU power/boot/mode helpers.

## Control flow
`iris_core_init()` locks the core, returns early if already initialized, rejects error state, marks the core init, allocates HFI queues, powers on the VPU, loads firmware, boots firmware, switches to hardware mode, sends HFI core init commands, unlocks, and waits for the system init completion. Failure unwinds in reverse order and resets state to deinit. `iris_core_deinit()` resumes runtime PM, locks, unloads firmware, powers off, deinitializes queues, marks deinit, unlocks, and drops PM.

## Dependencies
It depends on runtime PM, `iris_firmware.h`, `iris_vpu_common.h`, `iris_hfi_queue.h`, `iris_hfi_common.h`, and state enums from `iris_state.h`.

## Integration points
Probe/open paths use core init before sessions can be opened. Interrupt response handling completes `core_init_done`. Runtime PM paths share VPU and HFI machinery initialized here.

## Risks
State changes happen under `core->lock`, but the wait for firmware response happens after unlock; response handling must therefore be initialized before waiting. Error unwind ordering is important to avoid powered firmware without queues or allocated queues after power failures.

## Test/build signals
Signals include successful first open, repeated open without duplicate initialization, clean close/unload, timeout behavior when firmware does not respond, and no queue/DMA leaks after init failure injection.
