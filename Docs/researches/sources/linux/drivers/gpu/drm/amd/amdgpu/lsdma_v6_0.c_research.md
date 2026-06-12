# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/lsdma_v6_0.c

## Purpose
This file implements the LSDMA v6.0 low-speed DMA helper callbacks used by AMDGPU for PIO memory copy, PIO constant fill, and LSDMA memory power-gating control.

## Important APIs/data structures
The exported object is `lsdma_v6_0_funcs`, a `const struct amdgpu_lsdma_funcs` with `.copy_mem`, `.fill_mem`, and `.update_memory_power_gating`. The implementation uses LSDMA PIO registers such as source/destination address low/high, `regLSDMA_PIO_CONTROL`, `regLSDMA_PIO_COMMAND`, `regLSDMA_PIO_STATUS`, `regLSDMA_PIO_CONSTFILL_DATA`, and `regLSDMA_MEM_POWER_CTRL`.

## Control flow
`lsdma_v6_0_copy_mem` writes source and destination addresses, clears PIO control, programs `BYTE_COUNT`, source/destination locations, increment modes, overlap behavior, and `CONSTANT_FILL = 0`, then waits for PIO idle and FIFO-empty status. `lsdma_v6_0_fill_mem` writes fill data and destination address, sets similar command fields with `CONSTANT_FILL = 1`, and waits for completion. `lsdma_v6_0_update_memory_power_gating` clears `MEM_POWER_CTRL_EN` first and then writes the requested enable state.

## Dependencies
Dependencies include AMDGPU device/register accessors, `amdgpu_lsdma_wait_for`, the v6.0 LSDMA offset and mask headers, and standard lower/upper 32-bit address helpers.

## Integration points
The function table is selected by higher-level LSDMA code through `amdgpu_lsdma_funcs`. All operations are synchronous from the caller perspective because each command waits on `PIO_IDLE` and `PIO_FIFO_EMPTY`.

## Risks
The `size` argument is `uint64_t` but is written into a register field named `BYTE_COUNT`; callers must respect hardware field width. No alignment or address-domain validation is performed locally. Power-gating update toggles the enable bit without checking idle state in this file, so call sites must sequence it safely.

## Test/build signals
Build signals are successful inclusion of LSDMA 6.0 generated headers. Runtime signals are absence of `"LSDMA PIO failed"` errors and successful completion from `amdgpu_lsdma_wait_for` after copy/fill operations.
