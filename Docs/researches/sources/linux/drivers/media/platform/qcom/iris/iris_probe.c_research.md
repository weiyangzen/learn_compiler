# Research: sources/linux/drivers/media/platform/qcom/iris/iris_probe.c

## Purpose
This file is the platform-driver entry point. It allocates and initializes `iris_core`, maps registers, requests IRQs, binds SoC platform data, initializes resources and V4L2 devices, and installs runtime/system PM operations.

## Important APIs/data structures
Key functions are `iris_probe()`, `iris_remove()`, `iris_register_video_device()`, `iris_init_resources()`, `iris_pm_suspend()`, `iris_pm_resume()`, and `iris_sys_error_handler()`. The OF match table maps compatible strings to `qcs8300_data`, `sc7280_data`, `sm8250_data`, `sm8550_data`, `sm8650_data`, and `sm8750_data`.

## Control flow
Probe allocates core state, maps MMIO, gets IRQ, requests threaded HFI IRQ handlers, disables IRQ until core init, initializes V4L2/vb2/HFI ops, initializes clocks/ICCs/power domains/resets, initializes session caps, registers decoder and encoder devices, sets DMA constraints, and enables runtime PM autosuspend. Remove reverses core and V4L2 registration.

## Dependencies
It depends on Linux platform, reset, OPP, PM-domain, PM-runtime, interconnect, V4L2, and HFI/V4L2 Iris modules.

## Integration points
`iris_vidc.c` supplies file/ioctl/vb2 ops. Platform data supplies HFI command/response operations and resource tables. `iris_core_init/deinit()` and HFI PM hooks handle firmware lifecycle.

## Risks
Probe error paths must unregister only devices already registered. Device-tree resource names must match platform tables. `iris_add_session()` silently avoids adding sessions beyond max count, so later queue setup detects unsupported sessions.

## Test/build signals
Build signals include OF table references and PM ops. Runtime signals are successful probe/remove, decoder and encoder `/dev/video*` registration, runtime autosuspend, suspend/resume, IRQ handling, and system-error recovery workqueue behavior.
