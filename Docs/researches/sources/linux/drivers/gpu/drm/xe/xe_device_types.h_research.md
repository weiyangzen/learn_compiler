# Research: sources/linux/drivers/gpu/drm/xe/xe_device_types.h

## Purpose
`xe_device_types.h` defines the top-level state containers for the Xe DRM device and per-open file context. It is the central structural contract shared by probe, memory management, submission, PM, virtualization, display glue, telemetry, and debug subsystems.

## Important APIs/data structures
The main structures are `struct xe_device` and `struct xe_file`. `enum xe_wedged_mode` defines wedging policy. `struct xe_device` embeds `struct drm_device`, `struct ttm_device`, device info flags, workaround state, IRQ/MSI-X state, memory managers, SR-IOV state, USM/page-fault state, pinned BO lists, workqueues, tiles, PAT configuration, D3cold policy, PM coordination, HECI/GSC/NVM/late-bind/OA/PXP handles, wedged-state data, BO async-free state, PMU, RAS state, I2C, validation, and optional test/display fields. `struct xe_file` tracks per-file VM and exec-queue xarrays, run ticks, client accounting, process identity, and refcount.

## Control flow
The file is declarative, but its layout drives control flow elsewhere: tile/GT loops rely on `info.tile_count` and `info.max_gt_per_tile`; user submission and fdinfo rely on `xe_file.exec_queue` and `run_ticks`; D3cold sysfs uses `xe->d3cold`; RAS registration uses `xe->ras`; GGTT and memory paths depend on `xe->tiles`, `xe->ttm`, and `xe->mem`.

## Dependencies
It includes Linux PCI, DRM device/file, TTM device, and many Xe type headers for coredump, RAS, HECI, late bind, OA, page faults, platform, PMU, page tables, SR-IOV, stepping, survivability, tiles, and validation.

## Integration points
Almost every file in this work item consumes fields defined here either directly or through `xe_device.h`. It is the shared ABI inside the driver, not a UAPI.

## Risks
This structure has high blast radius: field lifetime, locking, and initialization ordering must match all users. Embedded workqueues, xarrays, lists, and locks require consistent initialization and teardown. The display compatibility tail is explicitly transitional and should not become a general dumping ground.

## Test/build signals
Compile failures quickly expose layout or include regressions. Runtime signals include probe success, PM suspend/resume, submission, fdinfo, sysfs, SR-IOV, and RAS behavior because these subsystems all dereference `struct xe_device` or `struct xe_file`.
