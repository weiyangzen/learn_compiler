# Research: sources/linux/sound/soc/intel/atom/sst/sst.c

## Purpose
This file implements shared SST driver core initialization, interrupt handling, firmware state management, runtime/system PM, context save/restore, workqueue setup, and driver operation selection for Merrifield/Baytrail/Cherryview-like Atom SST devices.

## Important APIs/Data Structures
- `mrfld_ops` binds interrupt, reset/start, IPC post/reply, stream allocation, and post-download operations.
- `sst_driver_ops()` selects operation tables and timestamp offset based on device ID.
- `sst_context_init()` initializes locks/lists/workqueue, IRQs, firmware request, sysfs firmware version, QoS, and platform registration.
- `sst_context_cleanup()` reverses registration, PM, sysfs, workqueue, firmware memory, and memcpy resources.
- `intel_sst_interrupt_mrfld()` and `intel_sst_irq_thread_mrfld()` handle IPC done/busy interrupts and dispatch replies/messages.
- `intel_sst_suspend()`, `intel_sst_resume()`, and `intel_sst_runtime_suspend()` implement PM transitions.

## Control Flow
Bus-specific probe code allocates `intel_sst_drv`, fills resources/platform data, then calls `sst_context_init()`. Initialization selects ops, creates queues, initializes stream slots, requests a threaded IRQ, starts async firmware loading, creates sysfs, and registers the DSP with the platform layer. IPC interrupts copy large mailbox payloads into queued `ipc_post` structures, then the threaded handler calls either process-message or process-reply callbacks. PM suspend validates no stream is running, optionally frees/restores streams, saves IRAM/DRAM/SRAM/DDR images, resets the DSP, and resume writes memory back, starts firmware, and reallocates streams.

## Dependencies
It depends on the private SST header, the Atom platform header, Linux IRQ/workqueue/firmware/PM APIs, ACPI detection, and lower helpers from `sst_ipc.c`, `sst_loader.c`, `sst_stream.c`, `sst_pvt.c`, and `sst_drv_interface.c`.

## Integration Points
`sst_acpi.c` and `sst_pci.c` call `sst_context_init()`, `sst_context_cleanup()`, and `sst_configure_runtime_pm()`. `sst_drv_interface.c` registers the DSP endpoint via `sst_register()`. Firmware replies are processed in `sst_ipc.c`, and firmware loading is completed by `sst_loader.c`.

## Risks
The PCI probe sequence in the listed PCI file calls `sst_context_init()` before resource mapping, making ordering highly sensitive to bus path assumptions. Interrupt handlers allocate with GFP_ATOMIC and may drop malformed/oversized messages. PM save/restore allocates large buffers and can fail mid-suspend. `sst_load_fw()` state transitions and timeout paths must stay consistent with interrupt wakeups or the DSP may be left reset.

## Test/Build Signals
Runtime signals include successful IRQ registration, firmware async request, sysfs `firmware_version`, DSP registration with the platform layer, IPC reply processing, and suspend/resume without active-stream aborts. Build signals come from the core object in the Atom SST Makefile.
