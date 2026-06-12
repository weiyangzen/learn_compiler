# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/lsdma_v7_0.c

## Purpose
This file provides the LSDMA v7.0 implementation of PIO copy, PIO constant fill, and memory power-gating updates for AMDGPU.

## Important APIs/data structures
The exported function table is `lsdma_v7_0_funcs`. Its callbacks mirror the v6.0 implementation but use v7.0 generated register offset and mask headers. Important register fields include `LSDMA_PIO_COMMAND.BYTE_COUNT`, source/destination locations and increments, `OVERLAP_DISABLE`, `CONSTANT_FILL`, and `LSDMA_MEM_POWER_CTRL.MEM_POWER_CTRL_EN`.

## Control flow
Copy and fill operations program PIO address registers, clear `regLSDMA_PIO_CONTROL`, prepare `regLSDMA_PIO_COMMAND`, write it to launch the operation, and wait for both idle and FIFO-empty status. The fill path also writes `regLSDMA_PIO_CONSTFILL_DATA`. Memory power gating is updated by clearing the enable bit and then applying the requested value.

## Dependencies
Dependencies are AMDGPU core accessors, `amdgpu_lsdma_wait_for`, `lsdma_7_0_0_offset.h`, `lsdma_7_0_0_sh_mask.h`, and the public v7.0 header.

## Integration points
`lsdma_v7_0_funcs` plugs into the generic AMDGPU LSDMA helper layer. Error reporting is through `dev_err(adev->dev, ...)`, so failures surface in kernel logs while return codes propagate to callers.

## Risks
The implementation is synchronous and busy-waits through the generic wait helper, so incorrect hardware state can block until timeout. Size truncation risk depends on the width of the hardware `BYTE_COUNT` field. The file does not validate source/destination ranges, overlap, alignment, or power-gating safety.

## Test/build signals
Build success confirms generated register symbols. Runtime signals include successful PIO copy/fill return values and no logged failure messages. Memory power-gating behavior should be validated with suspend/resume or power-management tests for v7.0 ASICs.
