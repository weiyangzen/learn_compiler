# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_reg.h

## Purpose
`intel_guc_reg.h` defines GuC-related MMIO register offsets, bit masks, doorbell layout, and interrupt bits used across GuC firmware loading, communication, power management, and diagnostics.

## Important APIs/Data Structures
Key register definitions include `GUC_STATUS`, `GUC_HEADER_INFO`, `SOFT_SCRATCH()`, `UOS_RSA_SCRATCH()`, DMA transfer registers, `GUC_WOPCM_SIZE`, GT PM config registers, TLB invalidation registers, `GUC_SHIM_CONTROL`, `GUC_SHIM_CONTROL2`, GuC host interrupt registers, semaphore interrupt routing, doorbell registers, and GuC interrupt enable/vector bits. `struct guc_doorbell_info` defines the HW-monitored doorbell cacheline format.

## Control Flow
This header has no control flow. Consumers read/write these registers during firmware upload, GuC/HuC authentication, CT/MMIO communication, interrupts, TLB invalidation, and power-management setup.

## Dependencies
It includes compiler/types headers and `i915_reg_defs.h` for `_MMIO()` and register typing.

## Integration Points
`intel_guc_fw.c` uses load, RSA, DMA, shim, and status registers. GuC interrupt and submission paths use interrupt and doorbell definitions. Other UC components use WOPCM, scratch, and TLB invalidation definitions.

## Risks
Wrong offsets or masks can cause firmware boot failure, missed interrupts, invalid DMA transfers, or broken doorbells. Many definitions are platform-sensitive, so callers must apply correct generation checks before writing.

## Test/Build Signals
Build coverage verifies register macros used by implementation files. Runtime signals include GuC firmware load status, interrupt delivery, doorbell operation, and TLB invalidation behavior.
