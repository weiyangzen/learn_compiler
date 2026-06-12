# Research: sources/linux/drivers/gpu/drm/radeon/radeon.h

## Purpose

`radeon.h` is the central internal contract for the Radeon DRM driver. It defines the shared device state, subsystem data structures, ring and fence abstractions, VM/GART/memory objects, power-management state, ACPI state, firmware references, ASIC callback tables, register access macros, and prototypes used across the Radeon kernel driver.

The header also documents the high-level initialization contract: common device setup happens first, ASIC-specific initialization must establish memory layout, and startup may fail after memory-controller setup without making the whole driver unusable. This makes the file the primary integration point between generic DRM/TTM/GEM infrastructure and Radeon ASIC-specific implementations.

## Important APIs/Data Structures

- Module parameters: `radeon_no_wb`, `radeon_modeset`, `radeon_vram_limit`, `radeon_gart_size`, `radeon_dpm`, `radeon_runtime_pm`, `radeon_uvd`, `radeon_vce`, `radeon_si_support`, and related externs configure driver behavior.
- Ring constants: `RADEON_NUM_RINGS`, `RADEON_RING_TYPE_GFX_INDEX`, `CAYMAN_RING_TYPE_CP1_INDEX`, `CAYMAN_RING_TYPE_CP2_INDEX`, `R600_RING_TYPE_DMA_INDEX`, `CAYMAN_RING_TYPE_DMA1_INDEX`, `R600_RING_TYPE_UVD_INDEX`, and VCE ring indices define the internal ring namespace.
- Synchronization: `struct radeon_fence_driver`, `struct radeon_fence`, `struct radeon_semaphore`, and `struct radeon_sync` model per-ring fence sequencing and cross-ring synchronization.
- Memory objects: `struct radeon_bo`, `struct radeon_bo_list`, `struct radeon_bo_va`, `struct radeon_mman`, `struct radeon_gem`, and `struct radeon_sa_manager` wrap TTM/GEM buffer management, placements, tiling, suballocation, and VM mappings.
- Address translation: `struct radeon_gart`, `struct radeon_mc`, `struct radeon_vm`, `struct radeon_vm_id`, `struct radeon_vm_manager`, and PTE flags such as `R600_PTE_VALID`, `R600_PTE_SYSTEM`, `R600_PTE_READABLE`, and `R600_PTE_WRITEABLE` define GART and GPU virtual memory state.
- Command submission: `struct radeon_ib`, `struct radeon_ring`, `struct radeon_cs_chunk`, `struct radeon_cs_parser`, `struct radeon_cs_packet`, and `radeon_packet0_check_t` define IB allocation, ring emission, and command stream parsing.
- Interrupt/display support: `struct radeon_irq`, IRQ status register unions, `struct radeon_flip_work`, HPD/vblank/pflip helper prototypes, and audio structures integrate KMS events and display audio.
- Power and media: `struct radeon_pm`, `struct radeon_dpm`, `struct radeon_power_state`, clock/voltage dependency tables, `struct radeon_uvd`, and `struct radeon_vce` track clock policy, thermal state, firmware-backed video engines, and delayed idle work.
- ASIC dispatch: `struct radeon_asic_ring` and `struct radeon_asic` are callback tables for ASIC-specific ring, VM, GART, IRQ, display, copy, surface, HPD, PM, DPM, and page-flip behavior.
- Core device: `struct radeon_device` aggregates DRM, PCI, ASIC config, BIOS, MMIO, locks, memory managers, rings, IRQs, GEM, PM, media engines, firmware, ACPI, display, audio, VM, and reset/accounting state.
- Register helpers: `RREG32`, `WREG32`, `RREG32_PLL`, `RREG32_MC`, `RREG32_PCIE`, `WREG32_P`, `RDOORBELL32`, `WDOORBELL32`, and indirect accessor prototypes define the standard register access surface.

## Control Flow

- Device bring-up follows the documented path: `radeon_device_init()` initializes common state and locks, `radeon_asic_init()` selects and initializes ASIC behavior, and ASIC startup code is expected to make memory controller setup the fatal boundary.
- Buffer lifecycle flows through GEM/TTM helpers such as `radeon_gem_object_create()`, placement helpers, GART table allocation/binding, VM BO add/update/remove calls, and fence-based synchronization.
- Command submission uses parser setup (`radeon_cs_parser_init()`), chunk and relocation tracking in `struct radeon_cs_parser`, IB allocation (`radeon_ib_get()`), ring scheduling (`radeon_ib_schedule()`), ASIC ring callbacks, and fence emission.
- Ring emission is protected by ring lock/allocation helpers. `radeon_ring_write()` appends dwords, updates the write pointer with `ptr_mask`, and decrements both expected and free dword counters.
- Interrupt setup and handling route through KMS IRQ helpers and the `radeon_irq_set()`/`radeon_irq_process()` ASIC callbacks, with per-ring software IRQ reference counts and display event tracking in `struct radeon_irq`.
- Power management maintains both legacy profile/dynpm state and DPM state. ACPI, display configuration changes, UVD/VCE activity, thermal work, vblank timing, and sysfs controls feed into the `radeon_pm` and `radeon_dpm` structures.
- Suspend/resume/reset paths coordinate global device flags (`shutdown`, `needs_reset`, `in_reset`, `accel_working`), firmware references, writeback, rings, IRQs, memory managers, display state, and ASIC callbacks.

## Dependencies

- Linux kernel APIs: PCI, AGP, atomics, wait queues, krefs, interval trees, hash tables, DMA fences, optional MMU notifiers, workqueues, firmware, power management, and device model types.
- DRM/TTM APIs: `drm_device`, `drm_file`, GEM objects, `drm_exec`, `drm_suballoc_manager`, TTM buffer objects, placements, `dma_resv`, KMS mode objects, vblank events, and audio component support.
- Local Radeon headers: `radeon_family.h`, `radeon_mode.h`, `radeon_reg.h`, `clearstate_defs.h`, and finally `radeon_object.h`.
- Local implementation files supply the prototypes declared here: GEM, TTM, fence, ring, VM, IRQ, PM/DPM, ACPI, UVD, VCE, audio, KMS, BIOS, and ASIC-family source files.
- ASIC-specific callback tables must be populated correctly before the many `radeon_*` dispatch macros are used.

## Integration Points

- `radeon_device` is the shared object passed through almost every subsystem. Its embedded `drm_device` is exposed through `rdev_to_drm()`, and its `pdev` anchors PCI/ACPI interactions.
- The IOCTL layer integrates through prototypes such as `radeon_gem_create_ioctl()`, `radeon_gem_va_ioctl()`, `radeon_cs_ioctl()`, tiling ioctls, and `radeon_info_ioctl()`.
- TTM/GEM integration centers on `struct radeon_bo`, `gem_to_radeon_bo()`, `radeon_gem_object_funcs`, placement helpers, and userptr/MMU notifier hooks.
- Command submission integrates parser state, VM state, reservation objects, relocations, rings, fences, semaphores, and ASIC ring callbacks.
- Display integration uses KMS vblank functions, page-flip callbacks, HPD callbacks, backlight callbacks, bandwidth updates, HDMI/DP audio callbacks, and display-mode structures from `radeon_mode.h`.
- ACPI support is wired through `struct radeon_atif`, `struct radeon_atcs`, `struct notifier_block acpi_nb`, and the conditional `radeon_acpi_*` prototypes/stubs.
- Register definitions in files like `r600d.h` become actionable through this header's register access macros and indirect accessor prototypes.

## Risks

- This is a high-coupling header. Small structure or macro changes can affect many compilation units and multiple hardware generations.
- Callback dispatch macros do not check for NULL callbacks. Missing or wrong ASIC table initialization can crash or call generation-inappropriate logic.
- Locking is distributed across many fields: ring locks, VM mutexes/spinlocks, MMIO index locks, PM locks, exclusive locks, and subsystem-specific locks must be respected by implementation files.
- `radeon_ring_write()` only logs when too many dwords are written; it still writes to the ring, so callers must correctly reserve and count command dwords.
- VM, fence, and BO lifetime rules are intertwined with TTM reservations and DMA fences. Incorrect ownership or reservation ordering can cause hangs, stale mappings, or memory corruption.
- Conditional features such as AGP, ACPI, MMU notifiers, UVD, VCE, and runtime power management require callers to tolerate stubs or disabled capabilities.

## Test/Build Signals

- Build signal: the Radeon driver must compile across configurations with and without `CONFIG_AGP`, `CONFIG_ACPI`, and `CONFIG_MMU_NOTIFIER`; the inline stubs in this header are part of that coverage.
- Initialization signal: successful `radeon_device_init()`, ASIC init, modeset init, IRQ init, GEM/TTM init, writeback init, and ring tests validate the main structure contracts.
- Runtime signal: GEM create/map/tiling/VA ioctls, command submission, fence waits, VM updates, page flips, vblank/HPD interrupts, power profile/DPM transitions, UVD/VCE sessions, and suspend/resume exercise the major declarations.
- Debug signal: fence and GEM debugfs initialization, ring lockup tests, benchmarking/test helpers, and GPU reset counters provide evidence for synchronization and recovery behavior.
- Failure signal: compile errors from incomplete types, NULL callback crashes, ring overrun messages, fence timeouts, VM faults, bad BO placement, ACPI notifier errors, or reset loops point to contract violations involving this header.
