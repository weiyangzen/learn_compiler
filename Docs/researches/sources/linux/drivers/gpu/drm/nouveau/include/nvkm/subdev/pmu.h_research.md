# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/pmu.h

## Purpose
This NVKM subdevice header declares the public interface for PMU Falcon messaging, power gating hooks, and memory-script helpers. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_pmu`, `nvkm_pmu_func`, `nvkm_subdev`, `nvkm_falcon`, `nvkm_falcon_qmgr`, `nvkm_falcon_cmdq`, `nvkm_falcon_msgq`, `completion`, `mutex`, `work_struct`, `nvkm_device`, `nvkm_memx`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_pmu_send`, `nvkm_pmu_pgob`, `nvkm_pmu_fan_controlled`, `gt215_pmu_new`, `gf100_pmu_new`, `gf119_pmu_new`, `gk104_pmu_new`, `gk110_pmu_new`, `gk208_pmu_new`, `gk20a_pmu_new`, `gm107_pmu_new`, `gm200_pmu_new`, `gm20b_pmu_new`, `gp102_pmu_new`, `gp10b_pmu_new`, `nvkm_memx_init`, `nvkm_memx_fini`, `nvkm_memx_wr32`, `nvkm_memx_wait`, `nvkm_memx_nsec`, `nvkm_memx_wait_vblank`, `nvkm_memx_train`, `nvkm_memx_train_result`, `nvkm_memx_block`.
- Macros/constants: `__NVKM_PMU_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for PMU Falcon messaging, power gating hooks, and memory-script helpers. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<core/falcon.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need PMU Falcon messaging, power gating hooks, and memory-script helpers. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when PMU Falcon messaging, power gating hooks, and memory-script helpers may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `gt215_pmu_new`, `gf100_pmu_new`, `gf119_pmu_new`, `gk104_pmu_new`, `gk110_pmu_new`, `gk208_pmu_new`, `gk20a_pmu_new`, `gm107_pmu_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
