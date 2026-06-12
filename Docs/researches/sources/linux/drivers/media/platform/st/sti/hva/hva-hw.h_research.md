# Research: sources/linux/drivers/media/platform/st/sti/hva/hva-hw.h

## Purpose
This header declares the HVA hardware-control API and command identifiers used by encoder backends and the platform driver.

## Important APIs/data structures
It defines hardware versions `HVA_VERSION_UNKNOWN` and `HVA_VERSION_V400`, command enum `hva_hw_cmd_type` with `H264_ENC` and client/all control commands, and prototypes for probe/remove/runtime PM, task execution, and register dumping.

## Control flow
There is no executable flow. Callers initialize hardware with `hva_hw_probe`, submit commands with `hva_hw_execute_task`, and participate in runtime PM through the declared suspend/resume helpers.

## Dependencies
The header includes `hva-mem.h` and relies on `struct hva_dev`, `struct hva_ctx`, `struct hva_buffer`, `struct seq_file`, and platform/device types visible to including files.

## Integration points
`hva-h264.c` uses `H264_ENC` and `hva_hw_execute_task`; the V4L2 platform code uses the lifecycle/PM APIs; debugfs uses the register dump declaration.

## Risks
Command enum values are part of the hardware command ABI. Changing them would submit the wrong operation. The task buffer passed to `hva_hw_execute_task` must match the command-specific layout expected by hardware.

## Test/build signals
Compile/link success validates signature consistency with `hva-hw.c`. Runtime validation is successful H.264 task execution and optional debugfs register dumps.
