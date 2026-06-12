# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_1.c

## Purpose
This file implements the AMDGPU JPEG IP block for JPEG v5.0.1. It registers the block with the AMDGPU IP framework, initializes up to `AMDGPU_MAX_JPEG_INSTANCES` instances with `AMDGPU_MAX_JPEG_RINGS` decode rings, wires interrupt handling, manages power transitions, provides per-ring reset support, and attaches JPEG RAS/ACA poison reporting.

## Important APIs/data structures
The primary exported object is `jpeg_v5_0_1_ip_block`, whose `amd_ip_funcs` table drives early init, software init/fini, hardware init/fini, suspend/resume, idle polling, clockgating, powergating, and IP-state dumps. The ring-facing API is `jpeg_v5_0_1_dec_ring_vm_funcs`, an `amdgpu_ring_funcs` table that reuses JPEG v4.0.3 emit helpers for IBs, fences, VM flushes, NOPs, and register waits while providing v5.0.1-specific pointer and reset hooks. RAS is represented through `amdgpu_jpeg_ras`, `amdgpu_ras_block_hw_ops`, `aca_info`, and `aca_bank_ops`.

## Control flow
`early_init` validates instance count, sets the ring count, and installs ring, IRQ, and RAS callbacks. `sw_init` registers decode and poison interrupt IDs, performs common JPEG software init/resume, initializes each decode ring with VM hub, doorbell index, name, pitch register mapping, and `amdgpu_ring_init`, then sets reset masks and register dump support. `hw_init` has a VF path through `jpeg_v5_0_1_start_sriov`; otherwise it checks RRMT capability, programs NBIO doorbell ranges and per-ring `regVCN_JPEG_DB_CTRL`, then runs ring tests. Power ungate calls `jpeg_v5_0_1_start`, which initializes each JPEG instance and JRBC ring registers. Power gate calls `jpeg_v5_0_1_stop`, which resets JMI and reenables anti-hang behavior.

## Dependencies
The implementation depends on the AMDGPU core, JPEG helpers, PM hooks, SOC15 register macros, VCN 5.0 register definitions, v4.0.3 JPEG packet emit helpers, VCN IRQ source IDs, MMSCH v5.0 structures for SR-IOV, and RAS/ACA infrastructure.

## Integration points
It integrates with `adev->jpeg` ring arrays and reset masks, `amdgpu_irq_add_id`, `amdgpu_jpeg_*` common init/resume/suspend/sysfs/regdump helpers, NBIO doorbell range setup, the MES/MMHUB VM hub numbering through `AMDGPU_MMHUB0`, fence processing on JPEG decode interrupts, and the VCN engine reset mutex for per-ring reset. The SR-IOV path builds an MMSCH init table in `adev->virt.mm_table` and exchanges mailbox messages with VCN MMSCH registers.

## Risks
`jpeg_v5_0_1_is_idle` initializes `ret` to `false` and only ANDs into it, so it appears unable to return true; the same pattern affects `wait_for_idle` aggregation with an initial zero return value. Multi-ring offset math is version-specific and easy to break for pipes around the `AMDGPU_MAX_JPEG_RINGS_4_0_3` boundary. SR-IOV table indexing and mailbox timeout handling are sensitive to firmware contract changes. Ring reset must coordinate with VCN because VCN reset also resets JPEG.

## Test/build signals
Build signals include successful compilation against VCN 5.0 register headers, `mmsch_v5_0.h`, and ACA/RAS symbols. Runtime signals include successful `amdgpu_ring_test_helper` for every JPEG decode ring, valid interrupt-to-ring fence processing for source IDs `JPEG_DECODE` through `JPEG9_DECODE`, successful sysfs reset mask creation, and RAS poison IRQ/ACA binding when JPEG RAS is supported.
