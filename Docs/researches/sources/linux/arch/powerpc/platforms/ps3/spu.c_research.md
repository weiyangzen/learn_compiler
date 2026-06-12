# Research: sources/linux/arch/powerpc/platforms/ps3/spu.c

## Purpose
This file adapts the generic Cell/SPU infrastructure to the PS3 hypervisor model. It enumerates reserved SPU resources, constructs logical SPEs through LV1, maps their problem/local-store/shadow areas, sets up interrupts, and installs PS3-specific SPU management and privileged-register operations.

## Important APIs/data structures
`struct spu_pdata` stores per-SPU hypervisor state: LV1 SPE ID, resource ID, mapped addresses, shadow mapping, and cached privileged register values. `struct spe_shadow` models the read-only shadow page exported by the hypervisor. The key published hook is `ps3_spu_set_platform()`, which assigns `spu_management_ops` and `spu_priv1_ops`. Important helpers include `construct_spu()`, `enable_spu()`, `ps3_create_spu()`, `ps3_destroy_spu()`, and `ps3_enumerate_spus()`.

## Control flow
Platform setup calls `ps3_spu_set_platform()`, after which generic SPU code uses these callbacks. Enumeration reads resource IDs from the PS3 repository and creates logical SPUs only for exclusive resources. Creation allocates `spu_pdata`, constructs the logical SPE through LV1, enables it, maps all MMIO windows, allocates class 0-2 interrupts, and spins until the shadow state reaches `SPE_EX_STATE_EXECUTED`. Destruction reverses that flow: disable the SPE, destroy interrupts, unmap regions, destruct the logical SPE, and free platform data. Runtime privileged-register operations either read shadow state or issue LV1 writes while keeping a software cache for fields the hypervisor restricts.

## Dependencies
The file depends on generic SPU core types from `<asm/spu.h>`, privileged register layout from `<asm/spu_priv1.h>`, LV1 SPE calls, PS3 repository readers, and SPUFS integration via `../cell/spufs/spufs.h`.

## Integration points
`setup.c` invokes `ps3_spu_set_platform()`. SPU core code later drives enumeration and lifecycle through the installed ops table. Repository metadata from `repository.c` determines how many reserved resources can be exposed.

## Risks
Creation contains a busy-wait loop for the executed state with no timeout, so a hypervisor stall can hang boot. Several destroy paths use `BUG_ON()` after LV1 calls, which turns recoverable platform failures into kernel crashes. A number of affinity/resource-allocation operations are stubs, so behavior is intentionally incomplete compared with other Cell platforms.

## Test/build signals
Successful builds export `ps3_get_spe_id()` and install PS3 SPU ops during machine setup. Runtime success is visible through SPU enumeration, mapped local store/problem areas, delivered class interrupts, and working SPU contexts under SPUFS. Debug builds can also dump mapped areas and LV1 failures.
