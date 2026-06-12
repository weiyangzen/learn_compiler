# Research: sources/linux/drivers/gpu/drm/imagination/pvr_device.c

## Purpose
This file performs PowerVR device initialization, GPU identity/firmware setup, IRQ handling, feature-derived device behavior, and runtime device query helpers. It is the core hardware-facing setup/teardown path beneath the DRM platform driver.

## Important APIs/data structures
Public APIs include `pvr_device_init()`, `pvr_device_fini()`, `pvr_device_reset()`, `pvr_gpuid_decode_string()` for KUnit, `pvr_device_has_uapi_quirk()`, `pvr_device_has_uapi_enhancement()`, and `pvr_device_has_feature()`. Important internal helpers map registers, get clocks, process active queues, handle firmware/safety IRQs, build/request firmware names, decode GPU IDs from registers or module parameter, check support level, set DMA info, and initialize firmware/GPU state.

## Control flow
Initialization obtains platform data, initializes clocks and platform power ops, runtime-resumes the device, maps registers, loads and validates GPU/firmware information, selects firmware processor type, creates stream masks and DMA settings, creates kernel VM context when needed, initializes firmware, requests IRQs, then releases the runtime PM ref. IRQ handling wakes a threaded handler for firmware or safety events; the threaded handler clears firmware IRQs, processes FWCCB, wakes KCCB waiters, processes active queues, and handles safety events. Teardown frees IRQ and firmware/GPU state in reverse.

## Dependencies
The file depends on platform devices, OF match data, clocks, DMA masks, firmware loader, runtime PM, IRQ APIs, reset/power helpers, firmware interfaces, VM, stream creation, queue processing, DRM logging, register definitions, KUnit visibility, and module parameters.

## Integration points
`pvr_drv.c` calls device init/fini from platform probe/remove. Firmware, queue, CCB, VM, and UAPI query paths all rely on initialized fields in `struct pvr_device`.

## Risks
GPU support gating is controlled by module parameters and must not accidentally enable unsupported hardware. Firmware filenames are derived from decoded BVNC and major version. IRQ processing assumes firmware definitions are initialized and must handle device-lost/reset states carefully. Feature-derived behavior depends on firmware-provided bitmasks.

## Test/build signals
Signals include successful probe with firmware load, correct rejection of unsupported GPU IDs, working IRQ-driven queue completion, KUnit coverage for GPU ID parsing, and clean remove without IRQ or VM leaks.
