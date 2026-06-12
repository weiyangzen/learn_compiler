# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vega20_reg_init.c

## Purpose

`vega20_reg_init.c` initializes Vega20 register base pointers and doorbell index assignments inside `struct amdgpu_device`. It maps AMDGPU hardware IP identifiers to the base-address tables generated for Vega20 and fills the device-wide doorbell layout used by graphics, compute, SDMA, interrupt handler, media, and non-CP clients.

## Important APIs/Data Structures

Public functions:

- `int vega20_reg_base_init(struct amdgpu_device *adev)`: initializes `adev->reg_offset[HWIP][instance]` entries for each supported hardware IP instance and returns `0`.
- `void vega20_doorbell_index_init(struct amdgpu_device *adev)`: assigns Vega20 doorbell constants into `adev->doorbell_index`.

Important device fields:

- `adev->reg_offset`: a hardware-IP and instance indexed table of register base offsets.
- `adev->doorbell_index`: a structured set of doorbell assignments for KIQ, MEC rings, user queues, GFX, SDMA engines, IH, UVD/VCE, VCN, non-CP ranges, maximum assignment, and SDMA range.

Important generated/static data and constants:

- Base tables from `vega20_ip_offset.h`, such as `GC_BASE`, `HDP_BASE`, `MMHUB_BASE`, `ATHUB_BASE`, `NBIO_BASE`, `MP0_BASE`, `MP1_BASE`, `UVD_BASE`, `VCE_BASE`, `DF_BASE`, `DCE_BASE`, `OSSSYS_BASE`, `SDMA0_BASE`, `SDMA1_BASE`, `SMUIO_BASE`, `THM_BASE`, `CLK_BASE`, `UMC_BASE`, and `RSMU_BASE`.
- Doorbell constants such as `AMDGPU_VEGA20_DOORBELL_KIQ`, `AMDGPU_VEGA20_DOORBELL_MEC_RING0`, `AMDGPU_VEGA20_DOORBELL_sDMA_ENGINE0`, `AMDGPU_VEGA20_DOORBELL_IH`, `AMDGPU_VEGA20_DOORBELL64_VCN0_1`, and range constants.

## Control Flow

`vega20_reg_base_init()`:

1. Iterates `i` from `0` to `MAX_INSTANCE - 1`.
2. For each instance, assigns `adev->reg_offset[<HWIP>][i]` to the corresponding generated base table instance.
3. Maps `NBIF_HWIP` to the `NBIO_BASE` instance table.
4. Returns `0` unconditionally.

`vega20_doorbell_index_init()`:

1. Writes fixed Vega20 doorbell indices into scalar fields such as `kiq`, `gfx_ring0`, `ih`, `first_non_cp`, and `last_non_cp`.
2. Populates MEC ring doorbells from ring0 through ring7.
3. Populates SDMA engine doorbells from engine0 through engine7.
4. Populates grouped 64-bit UVD/VCE and VCN doorbell pairs.
5. Sets `max_assignment` to `AMDGPU_VEGA20_DOORBELL_MAX_ASSIGNMENT << 1`.
6. Sets `sdma_doorbell_range` to `20`.

There are no error branches in either function.

## Dependencies

Direct includes:

- `amdgpu.h` for `struct amdgpu_device`, hardware IP identifiers, and doorbell index structures.
- `soc15.h` and `soc15_common.h` for SOC15-era register/IP infrastructure.
- `vega20_ip_offset.h` for generated Vega20 register base and doorbell constants.

The file depends on all hardware IP enum values and generated base tables having compatible `instance[i]` arrays up to `MAX_INSTANCE`.

## Integration Points

This file is part of Vega20 ASIC initialization. Register base setup must run before code uses SOC15 register access macros that index `adev->reg_offset`. Doorbell index setup must run before IP blocks assign per-ring doorbell indices; for example, `vega20_ih.c` uses `adev->doorbell_index.ih`, and SDMA/GFX/KIQ/MEC code uses the corresponding fields populated here.

The NBIF-to-NBIO mapping is an integration compatibility detail: consumers using `NBIF_HWIP` are routed to the same base data as `NBIO_HWIP`.

## Risks

- A wrong base table assignment routes register reads/writes to the wrong MMIO offsets and can break an entire IP block.
- The loop assumes every referenced generated base table has at least `MAX_INSTANCE` entries.
- Doorbell constants are hardware ABI values. Incorrect assignments can send queue notifications, IH read-pointer updates, or media ring signals to the wrong doorbell slot.
- `max_assignment` is shifted left by one, matching a 32-bit indexing convention over 64-bit ranges; changing this without understanding the doorbell addressing convention would affect range checks.
- `sdma_doorbell_range` is a literal `20`, so any hardware layout change must be reflected manually.

## Test/Build Signals

- Build signal: this file should compile only when all Vega20 base tables, HWIP enum values, and doorbell constants are available from the included headers.
- Initialization signal: after `vega20_reg_base_init()`, SOC15 register macros should resolve valid offsets for GC, MMHUB, NBIO/NBIF, OSSSYS, SDMA0/1, SMUIO, UMC, and the other initialized blocks.
- Runtime signal: IP blocks should be able to program registers and ring doorbells without MMIO faults, queue stalls, missed interrupts, or incorrect engine selection.
- Regression signal: failures often appear as early device bring-up errors, ring initialization failures, invalid doorbell behavior, interrupt handler misconfiguration, or SDMA/GFX queue timeouts.
