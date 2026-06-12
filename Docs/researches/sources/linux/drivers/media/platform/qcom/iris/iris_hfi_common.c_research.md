# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_common.c

## Purpose
`iris_hfi_common.c` provides HFI-generation-independent helpers for color metadata conversion, core HFI initialization, IRQ handling, and runtime PM suspend/resume.

## Important APIs/data structures
Exports are `iris_hfi_get_v4l2_color_primaries()`, `iris_hfi_get_v4l2_transfer_char()`, `iris_hfi_get_v4l2_matrix_coefficients()`, `iris_hfi_core_init()`, `iris_hfi_isr()`, `iris_hfi_isr_handler()`, `iris_hfi_pm_suspend()`, and `iris_hfi_pm_resume()`. It uses `struct iris_core`, `iris_hfi_command_ops`, platform timeout/state, and VPU interrupt/watchdog helpers.

## Control flow
Color helpers translate HFI primaries/transfer/matrix values into V4L2 colorspace metadata. Core init sends `sys_init`, requests image version, and enables interframe power collapse through current HFI ops. The top-half IRQ disables the IRQ and wakes the threaded handler. The threaded handler clears VPU interrupt state under `core->lock`, invokes the generation-specific response handler, and reenables IRQ unless the watchdog reports an error. Suspend prepares power collapse, tells secure firmware the remote state is off, and powers off the VPU. Resume powers on, resumes remote state, boots firmware, switches to hardware mode, and reprograms interframe power collapse.

## Dependencies
It depends on runtime PM, `iris_firmware.h`, `iris_core.h`, `iris_hfi_common.h`, and `iris_vpu_common.h`.

## Integration points
Core init uses this file after firmware boot. Probe/runtime PM hooks and IRQ setup call the exported IRQ/PM functions. Gen1/gen2 response handlers are selected through `core->hfi_response_ops`.

## Risks
IRQ reenabling depends on watchdog state; incorrect watchdog handling can leave interrupts disabled or reenable after fatal failure. Suspend may return `-EAGAIN` when power collapse preparation fails, which callers must interpret as retryable. Color conversion defaults can hide unsupported metadata.

## Test/build signals
Runtime signals include firmware init completion, image-version debug logs, interrupt-driven response handling, watchdog fatal handling, and repeated runtime suspend/resume under active and idle sessions.
