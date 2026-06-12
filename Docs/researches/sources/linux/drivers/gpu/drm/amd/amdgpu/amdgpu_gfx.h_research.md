# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.h

## Purpose
`amdgpu_gfx.h` defines the common graphics IP contract used by AMDGPU graphics implementations. It collects constants, partition modes, queue and firmware state, graphics configuration records, RAS metadata, function-pointer interfaces, and prototypes for the common helpers implemented in `amdgpu_gfx.c`.

## Important APIs/Data Structures
- Constants define graphics modes, maximum GC instances, maximum graphics/compute queues, queue priority bounds, and profile idle timeout.
- Partition enums describe compute partition modes (`SPX`, `DPX`, `TPX`, `QPX`, `CPX`) and memory allocation policy for partitions.
- `struct amdgpu_mec`, `struct amdgpu_mec_bitmap`, `struct amdgpu_me`, and `struct amdgpu_kiq` model compute engines, graphics engines, queue bitmaps, KIQ rings, EOP buffers, and MQD backups.
- `struct kiq_pm4_funcs` is the ASIC-supplied packet interface for KIQ queue mapping, unmapping, status, TLB invalidation, and queue reset packets.
- `struct amdgpu_gfx_config`, `struct amdgpu_rb_config`, `struct gb_addr_config`, and `struct amdgpu_cu_info` capture hardware topology and shader/CU/RB layout.
- `struct amdgpu_gfx` is the central per-device GFX state: firmware pointers and versions, rings, interrupts, RLC/IMU/PFP/ME/CE/MEC state, GFXOFF state, RAS, partition state, cleaner shader state, isolation state, and workload profile state.

## Control Flow
The header itself has no runtime flow, but it shapes initialization and dispatch. ASIC code fills function tables and state fields, common code uses the prototypes to allocate rings/MQDs, manage queue ownership, issue KIQ register operations, expose sysfs/debugfs controls, and coordinate RAS and isolation behavior. Inline helpers convert bit widths to masks and translate partition enum values to sysfs strings.

## Dependencies
It includes `clearstate_defs.h`, `amdgpu_ring.h`, `amdgpu_rlc.h`, `amdgpu_imu.h`, `soc15.h`, `amdgpu_ras.h`, `amdgpu_ring_mux.h`, and `amdgpu_xcp.h`. The declarations depend on AMDGPU device, ring, IRQ, firmware, RAS, reset, workqueue, mutex, and delayed-work types supplied by the broader driver and kernel.

## Integration Points
This header is consumed by graphics generation files and by common modules such as GMC, IB scheduling, MES, KFD integration, RAS, and sysfs/debugfs setup. The function pointers in `amdgpu_gfx_funcs` are the main boundary between common policy and ASIC-specific register behavior.

## Risks
Array dimensions and queue limits must match hardware assumptions in the C code. `AMDGPU_MAX_COMPUTE_RINGS * AMDGPU_MAX_GC_INSTANCES` indexing relies on consistent XCC/ring layout. Function-pointer macros do not null-check `adev->gfx.funcs`, so initialization order matters. Changes to partition enum values affect sysfs string mapping and XCP mode handling.

## Test/Build Signals
Successful builds require all included headers to provide referenced types and constants. Runtime validation comes from ring initialization, MQD allocation, sysfs partition output, debugfs scheduler masks, RAS registration, and KIQ/KCQ/KGQ map tests using the structures and prototypes declared here.
