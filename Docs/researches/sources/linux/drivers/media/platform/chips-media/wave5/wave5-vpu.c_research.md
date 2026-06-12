# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vpu.c

## Purpose
This file is the Wave5 platform driver. It binds compatible devices, maps registers, initializes clocks/resets/SRAM/VDI, loads firmware, registers decoder and encoder V4L2 mem2mem devices, handles interrupts or polling fallback, and implements runtime power management.

## Important APIs/Data Structures
The key local structure is `struct wave5_match_data`, which carries encoder/decoder capability flags, firmware name, and SRAM size. The main exported helper is `wave5_vpu_wait_interrupt()`, used by instance code to wait on `inst->irq_done`. Core internal APIs include `wave5_vpu_handle_irq()`, `wave5_vpu_irq()`, `wave5_vpu_irq_thread()`, `irq_thread()`, `wave5_vpu_load_firmware()`, `wave5_vpu_probe()`, and `wave5_vpu_remove()`.

## Control Flow
Probe validates match data, sets a 32-bit DMA mask, allocates and initializes `struct vpu_device`, maps the VPU register resource, deasserts resets, enables clocks, locates optional SRAM, initializes VDI state, determines the product, and prepares the instance list and locks. If a hardware IRQ is available, it registers a threaded IRQ; otherwise it starts a polling worker and a semaphore-driven IRQ thread. It then registers the parent V4L2 device, optionally registers decoder and encoder video devices, loads firmware through `wave5_vpu_init_with_bitcode()`, queries version info, enables runtime PM, and puts the VPU to sleep. Interrupt handling reads the interrupt reason and firmware result bitmaps, completes sequence waiters, queues picture-completion statuses into each instance FIFO, and lets the threaded path call `inst->ops->finish_process()`. Remove unwinds V4L2 devices, polling/IRQ resources, PM, locks, resets, clocks, VDI, and instance IDs.

## Dependencies
The file includes Linux platform, clock, firmware, interrupt, runtime PM, and reset APIs. Driver-specific dependencies come from `wave5-vpu.h`, `wave5-regdefine.h`, `wave5-vpuconfig.h`, and `wave5.h`. It delegates video-node registration to `wave5_vpu_dec_register_device()` and `wave5_vpu_enc_register_device()`, firmware initialization to `wave5-vpuapi.c`, and register access to the VDI helpers.

## Integration Points
The `ti,j721s2-wave521c` device-tree compatible maps to `ti_wave521c_data`, enabling both encode and decode and selecting `cnm/wave521c_k3_codec_fw.bin`. Common IRQ dispatch integrates with every active `vpu_instance` via `dev->instances`, `inst->irq_status`, and `inst->ops`. Runtime suspend/resume interacts with firmware sleep/wake and the polling timer.

## Risks
Polling fallback has more moving parts than IRQ mode: hrtimer, worker, semaphore, and a kthread must be cleaned up consistently. `wave5_vpu_remove()` unconditionally unregisters encoder and decoder devices even though probe registration is conditional, so correctness depends on unregister helpers tolerating absent devices or current match data always enabling both. Interrupt dispatch reads and clears shared firmware registers, so incorrect instance bit handling can lose completion signals. Firmware load failure must correctly unwind registered video devices and clocks.

## Test/Build Signals
Build signals are successful compilation of the Wave5 platform module with the referenced register/config/API headers. Runtime probe logs should show added encode/decode caps, product code, and firmware revision. Functional signals include successful firmware request, no reset/clock/VDI errors, interrupts causing `finish_process()` callbacks, and runtime PM suspend/resume without missed completions.
