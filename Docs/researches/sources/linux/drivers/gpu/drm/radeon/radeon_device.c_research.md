# Research: sources/linux/drivers/gpu/drm/radeon/radeon_device.c

## Purpose
`radeon_device.c` owns the high-level lifetime of a Radeon KMS device. It maps PCI resources, initializes shared driver state, selects ASIC behavior, starts core hardware services, handles suspend/resume, and performs GPU reset recovery. It also contains device-wide helpers for scratch registers, doorbells, writeback memory, memory-controller aperture placement, BIOS interpreter setup, virtual-device detection, and boot/post checks.

## Important APIs and Data Structures
- `radeon_device_init()` and `radeon_device_fini()` are the main startup and teardown entry points called by the KMS load/unload path.
- `radeon_suspend_kms()`, `radeon_resume_kms()`, and `radeon_gpu_reset()` provide power-management and recovery flows used by PCI PM callbacks, runtime PM, switcheroo, and fence lockup handling.
- `struct radeon_device` is populated with flags, family, MMIO mappings, ring IDs, fence context, memory-controller limits, mutexes, wait queues, writeback state, and display/power state.
- `struct radeon_px_quirk` plus `radeon_device_handle_px_quirks()` gates dynamic GPU switching for known broken hybrid systems.
- Helpers such as `radeon_program_register_sequence()`, `radeon_scratch_get/free()`, `radeon_doorbell_get/free()`, `radeon_wb_init/fini()`, `radeon_vram_location()`, and `radeon_gtt_location()` are shared by ASIC-specific code.

## Control Flow
Device initialization sets base fields, ring indices, synchronization primitives, GEM state, module-argument-derived settings, ASIC callbacks, DMA masks, MMIO mappings, optional doorbell BARs, I/O BARs, VGA/switcheroo registration, and then calls `radeon_init()`. After hardware init it registers GEM debugfs, retries AGP as PCI/GART if acceleration failed, initializes audio component support, runs IB ring tests, applies a Turks DPM restart workaround, and optionally runs move/sync tests or benchmarks.

Suspend disables polling, powers down display connectors, unpins cursor/front buffers, evicts VRAM, waits for all rings or forces fence completion, saves BIOS scratch registers, suspends ASIC services, tears down HPD, performs a second VRAM eviction for page tables, suspends AGP, and finally saves/disables PCI state if requested. Resume reverses this: PCI power/state restore, AGP resume, ASIC resume, ring tests, PM late init, scratch restore, cursor repinning, AtomBIOS display reinitialization, HPD init, forced modeset restore, polling re-enable, and display clock recomputation.

GPU reset takes the exclusive lock, saves scratch registers, suspends hardware, backs up ring commands, invokes ASIC reset, resumes hardware, restores rings or forces fence completion, redoes power/display late init, restores modes, reruns ring tests, and leaves `needs_reset` set only when command replay requires another reset attempt.

## Dependencies
This file depends on Linux PCI, runtime PM, VGA arbitration, VGA switcheroo, EFI virtual-machine detection, and DRM core helpers. Internally it calls into the Radeon ASIC layer, GEM, BO/TTM memory management, AGP, fence, ring, PM/DPM, display HPD/modeset, AtomBIOS/COMBIOS, audio component, and test/benchmark helpers declared outside this subset.

## Integration Points
`radeon_drv.c` reaches this file through KMS load/unload and PM callbacks. Fence waits and page-flip work rely on `radeon_gpu_reset()` after `-EDEADLK`. Display code depends on the mode and BIOS state initialized here. GART/GEM depend on memory-controller sizing, writeback, dummy page, and DMA mask setup from this file. Module parameters defined in `radeon_drv.c` are normalized in `radeon_check_arguments()`.

## Risks
Initialization has many partial-failure paths; leaked MMIO, switcheroo, runtime-PM, or GEM state would be costly if an early return bypasses teardown. Suspend/resume ordering is fragile because display, fences, BO pinning, AGP, HPD, and PM state are interdependent. Reset recovery can replay ring commands only if backup and resume both succeed; otherwise it must force fence completion to prevent indefinite waits. PX quirk handling can disable runtime power management based on PCI IDs or ATPX capabilities, so regressions can produce black screens or power-state failures on laptops.

## Test and Build Signals
Build coverage should compile this file with and without `CONFIG_VGA_SWITCHEROO`, `CONFIG_PPC64`, and x86 virtualization paths. Runtime signals include successful KMS probe logs, `radeon_ib_ring_tests()` success, suspend/resume without BO pin leaks, GPU reset logs that either recover or force completion, and optional `radeon_testing` move/sync test output. Hybrid graphics systems should be checked for correct switcheroo and runtime PM behavior.
