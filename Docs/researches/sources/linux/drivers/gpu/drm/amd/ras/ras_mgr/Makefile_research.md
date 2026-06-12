# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/Makefile

## Purpose

This makefile defines the AMDGPU-specific RAS manager object list. It adds manager-layer files that adapt generic rascore services to AMDGPU devices, interrupts, EEPROM I2C, MP1/NBIO hardware hooks, command dispatch, virtualization, and event processing.

## Important APIs/Data Structures

- `RAS_MGR_FILES` lists `amdgpu_ras_sys.o`, `amdgpu_ras_mgr.o`, `amdgpu_ras_eeprom_i2c.o`, `amdgpu_ras_mp1_v13_0.o`, `amdgpu_ras_cmd.o`, `amdgpu_virt_ras_cmd.o`, `amdgpu_ras_process.o`, and `amdgpu_ras_nbio_v7_9.o`.
- `RAS_MGR` prefixes each object with `$(AMD_GPU_RAS_PATH)/ras_mgr/`.
- `AMD_GPU_RAS_FILES += $(RAS_MGR)` exports these objects to the parent AMDGPU build.

## Control Flow

- Kbuild includes this file through `drivers/gpu/drm/amd/ras/Makefile`.
- Variable expansion converts local object names to repository-relative object paths and appends them to the global AMDGPU RAS object list.

## Dependencies

- Requires `AMD_GPU_RAS_PATH` to be defined by the parent make context.
- Each listed object depends on manager headers and rascore headers made available by the parent RAS makefile include paths.
- The object list assumes rascore objects will also be linked, because manager files call many `ras_core_*`, `ras_cmd_*`, `ras_aca_*`, and `ras_umc_*` interfaces.

## Integration Points

- Integrates AMDGPU device-specific RAS support with rascore by compiling the manager adapter layer.
- The file is paired with `rascore/Makefile`; both append to `AMD_GPU_RAS_FILES`.
- Adding a new AMDGPU RAS manager implementation source requires adding its object here.

## Risks

- Missing an object from this list can cause unresolved symbols only when the feature path is enabled.
- Adding objects here without corresponding headers or parent include paths can break the entire AMDGPU build.
- Object ordering is mostly link-order-neutral, but duplicate global symbols across manager/core layers would fail at link time.

## Test/Build Signals

- Build signal: each manager source in the list compiles and links into the AMDGPU module or built-in driver.
- Failure signal: unresolved symbols for `amdgpu_ras_*_sys_func`, `amdgpu_ras_mgr_*`, or virtualization command helpers indicate a stale object list.
