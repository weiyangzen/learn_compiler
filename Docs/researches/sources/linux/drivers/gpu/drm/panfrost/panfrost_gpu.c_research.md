# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_gpu.c

## Purpose
This file implements GPU block initialization, interrupt handling, soft/hard reset, model feature probing, hardware issue/quirk programming, power on/off of GPU core blocks, cycle/timestamp counters, and latest flush-id retrieval.

## Important APIs/Data Structures
Important data includes `struct panfrost_model`, the `gpu_models` table, model feature/issue masks, and `pfdev->features`. Key functions include `panfrost_gpu_soft_reset()`, `panfrost_gpu_init_features()`, `panfrost_gpu_power_on()`, `panfrost_gpu_power_off()`, `panfrost_gpu_init()`, `panfrost_gpu_suspend_irq()`, `panfrost_cycle_counter_get/put/read()`, `panfrost_timestamp_read()`, and `panfrost_gpu_get_latest_flush_id()`.

## Control Flow
GPU init performs a soft reset, reads hardware registers to fill feature fields, matches the GPU model table to populate static feature/issue bitmaps, configures DMA masks from MMU features, requests the GPU IRQ, and powers on L2/shader/tiler blocks. The IRQ handler reports GPU faults, handles performance-counter sample and clean-cache completions, clears interrupts, and masks errors. Power-on applies shader/tiler/job-manager quirks, computes the supported core mask, and waits for L2, shader, and tiler readiness. Reset starts with soft reset and falls back to hard reset on timeout.

## Dependencies
The file depends on Linux MMIO, polling, interrupts, DMA mask helpers, runtime PM, bitfield/bitmap helpers, Panfrost registers, features, issues, device, GPU, and perfcnt headers.

## Integration Points
`panfrost_device_init()` calls GPU init before MMU and job manager setup. Device reset calls soft reset and then power on. Job submission reads latest flush ID when supported. DRM parameter ioctls expose probed feature fields. Perfcnt code receives IRQ completions. Amlogic platform compatible data provides a vendor quirk callback implemented here.

## Risks
Incorrect model matching can reject a GPU or apply wrong feature/issue masks. Power sequencing waits have fixed timeouts and log errors but do not always abort. Only the first L2 core group is used on multi-core-group GPUs, reducing available hardware. Cycle counter refcount must stay balanced across jobs, profiling, timestamp queries, and resets. IRQ handling masks GPU error interrupts after fault reporting.

## Test/Build Signals
Build signals include successful compilation with register definitions and all referenced feature/issue macros. Runtime signals include probe logs showing model, features, issues, present masks, successful IRQ request, stable power-on/off without timeout logs, correct timestamp/cycle reads, and fault logs with decoded exception names.
