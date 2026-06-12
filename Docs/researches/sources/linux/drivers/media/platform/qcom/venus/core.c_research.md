# Research: sources/linux/drivers/media/platform/qcom/venus/core.c

## Purpose
`core.c` is the Venus platform driver. It probes hardware resources, boots firmware, initializes HFI, creates V4L2 child devices, manages runtime PM, handles system-error recovery, and declares SoC resource tables.

## Important APIs/Data Structures
Important functions include `venus_probe()`, `venus_remove()`, `venus_core_shutdown()`, `venus_runtime_suspend()`, `venus_runtime_resume()`, `venus_close_common()`, and the system-error work handler. Resource tables instantiate `struct venus_resources` with clocks, resets, bandwidth tables, firmware names, DMA masks, HFI/VPU versions, and compatible strings.

## Control Flow
Probe maps registers, gets interconnects/IRQ/platform data, initializes PM ops and HFI, registers V4L2, enables runtime PM, initializes and boots firmware, resumes and initializes HFI, checks firmware version, creates dynamic child nodes, populates children, enumerates codecs for legacy HFI, drops the runtime PM reference, and creates debugfs. System-error flow disables IRQs, deinitializes HFI, shuts down firmware, optionally dumps firmware memory, reinitializes queues, reboots firmware, resumes/reinitializes HFI, and wakes waiters.

## Dependencies
The file depends on platform bus, OF, PM runtime, interconnect, devcoredump, V4L2, mem2mem, HFI, firmware, PM helper, and Venus register-offset definitions.

## Integration Points
It integrates with firmware boot/shutdown, HFI command/message layers, PM helper operations, debugfs, dynamic OF child creation, and decoder/encoder child platform devices.

## Risks
Probe has many ordered teardown paths; missing cleanup can leak firmware mappings or V4L2/HFI state. Recovery races with open instances and runtime PM. SoC resource table mistakes can break clocks, power domains, firmware path, or DMA aperture.

## Test/Build Signals
Build signals include platform-driver and symbol link success. Runtime signals include successful probe, V4L2 device creation, firmware version validation, debugfs creation, suspend/resume, child device population, and recovery logs after watchdog/system-error injection.
