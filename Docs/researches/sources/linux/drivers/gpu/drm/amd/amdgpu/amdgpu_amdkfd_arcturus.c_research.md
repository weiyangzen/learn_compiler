# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c

## Purpose

This file implements Arcturus-specific KFD-to-KGD behavior, focused on multi-engine SDMA queue management plus a few compute-scheduler and debugger differences. It builds a complete `arcturus_kfd2kgd` callback table by reusing the shared GFX9 compute helpers and supplying Arcturus SDMA/debug overrides.

## Important APIs/Data Structures

- `get_sdma_mqd()` casts KFD MQD memory to `struct v9_sdma_mqd`.
- `get_sdma_rlc_reg_offset()` maps an SDMA engine and queue to the correct RLC register offset across SDMA0 through SDMA7.
- `kgd_arcturus_hqd_sdma_load()` programs SDMA HQD registers from an MQD, including base, read/write pointers, doorbell, minor pointer update, and activation.
- `kgd_arcturus_hqd_sdma_dump()` snapshots SDMA queue registers for diagnostics.
- `kgd_arcturus_hqd_sdma_is_occupied()` compares the active SDMA queue base against the MQD queue base.
- `kgd_arcturus_hqd_sdma_destroy()` requests SDMA queue eviction and polls for inactive status.
- `suspend_resume_compute_scheduler()` and `set_barrier_auto_waitcnt()` alter scheduler/barrier behavior around debugger trap enablement.
- `kgd_arcturus_enable_debug_trap()` and `kgd_arcturus_disable_debug_trap()` wrap GFX9-style debug control with Arcturus-specific scheduler/barrier adjustments.
- `arcturus_kfd2kgd` wires these functions into KFD.

## Control Flow

- SDMA load selects per-engine register offsets, optionally reads the user write pointer through `read_user_wptr()`, writes MQD-derived queue state into SDMA RLC registers, programs doorbell settings, and enables the queue.
- SDMA destroy writes dequeue/request state, waits with a timeout for the queue to become inactive, and reports timeout if the hardware does not drain.
- Debug trap enable suspends compute scheduling and adjusts barrier wait-count behavior before setting trap registers; disable reverses those choices depending on keep-trap behavior.
- The callback table delegates compute HQD, PASID, VM, trap handler, occupancy, and wave operations to `kgd_gfx_v9_*`, while routing SDMA operations through this file.

## Dependencies

- Includes Linux module/uaccess/firmware headers plus AMDGPU, KFD bridge, reset, SOC15, GFXHUB, MMHUB, GFX9, and generated SDMA0-SDMA7 register headers.
- Depends on `v9_structs.h` for the SDMA MQD layout.
- Depends on `amdgpu_amdkfd_gfx_v9.h` for shared compute queue and debugger helpers.

## Integration Points

- Exported SDMA functions are declared in `amdgpu_amdkfd_arcturus.h` and reused by Aldebaran.
- `arcturus_kfd2kgd` is the hardware-family callback table selected by KFD initialization for Arcturus devices.
- Register-dump callbacks integrate with KFD diagnostics and queue debugging.

## Risks

- Engine/queue to register-offset mapping spans eight SDMA engines; an offset error programs the wrong queue or engine.
- Queue destruction depends on polling hardware state with a timeout, so wedged queues can delay reset/recovery paths.
- Debug trap enablement changes scheduler and barrier behavior, making ordering important during debugger attach/detach.
- Reusing GFX9 compute callbacks assumes Arcturus register semantics remain compatible for the delegated operations.

## Test/Build Signals

- Build signal: compilation validates all SDMA register headers and GFX9 helper prototypes.
- Runtime signal: SDMA queue create/dump/destroy across engines 0-7, compute queue creation, and KFD debugger attach/detach exercise the main paths.
- Failure signal: timeout messages from SDMA destroy or mismatched dumped queue bases point to queue mapping or drain issues.
