# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fault/base.c

## Purpose
This file implements the generic NVKM fault subdevice: buffer allocation, event setup, lifecycle dispatch, interrupt forwarding, and user object constructor registration.

## Important APIs/Data Structures
The exported API is `nvkm_fault_new_`. Internal functions include `nvkm_fault_oneinit_buffer`, `nvkm_fault_oneinit`, `nvkm_fault_init`, `nvkm_fault_fini`, `nvkm_fault_intr`, and `nvkm_fault_dtor`. It uses `struct nvkm_fault`, `struct nvkm_fault_buffer`, and `struct nvkm_fault_func`.

## Control Flow
Oneinit allocates each generation-requested fault buffer, asks hardware-specific code for entry count/registers, allocates instance memory, pins it, initializes an event source, and calls optional generation oneinit. Init/fini call generation hooks. Event notify init/fini enables or disables buffer interrupts. Destructor removes notifiers, finalizes events, unreferences memory, and frees buffers.

## Dependencies
Depends on core memory allocation/pinning, NVKM events, generation-specific fault function tables, and the NVKM subdev framework.

## Integration Points
GP100, GP10B, and GV100 constructors call `nvkm_fault_new_`. User-facing fault buffer objects are exposed via `fault->user.ctor = nvkm_ufault_new` and the base class from the generation table.

## Risks
If buffer pinning returns `~0ULL`, init fails. Partial failure in `nvkm_fault_oneinit_buffer` after allocation relies on later cleanup paths. Generation buffer callbacks must supply valid entry counts and get/put registers before memory allocation.

## Test/Build Signals
Build requires private fault declarations and user constructor linkage. Runtime signals include buffer count logs, successful memory allocation/pinning, event notification, and interrupt routing to generation handlers.
