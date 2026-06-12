# Research: sources/linux/drivers/media/platform/qcom/iris/iris_firmware.h

## Purpose
`iris_firmware.h` declares the firmware lifecycle and remote-state API used by Iris core and runtime PM code.

## Important APIs/data structures
It forward-declares `struct iris_core` and declares `iris_fw_load()`, `iris_fw_unload()`, and `iris_set_hw_state()`.

## Control flow
The header is declarative. `iris_fw_load()` is expected to load/authenticate/reset firmware, `iris_fw_unload()` shuts it down, and `iris_set_hw_state()` tells secure firmware whether the remote processor should be resumed.

## Dependencies
Implementation dependencies are in `iris_firmware.c`; consumers include `iris_core.c` and `iris_hfi_common.c`.

## Integration points
Core initialization, deinitialization, suspend, and resume include this header to coordinate firmware with VPU power state and HFI queues.

## Risks
These calls cross secure-world boundaries through SCM in the implementation, so callers must use them in the correct power and queue lifecycle order.

## Test/build signals
Build catches prototype drift. Runtime validation should cover firmware load/unload and runtime suspend/resume paths.
