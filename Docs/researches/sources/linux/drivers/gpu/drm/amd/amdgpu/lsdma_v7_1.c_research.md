# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/lsdma_v7_1.c

## Purpose
This file implements LSDMA v7.1 PIO copy and fill callbacks. Compared with v6.0/v7.0, the command register programming uses the v7.1 field names `COUNT`, `RAW_WAIT`, and `CONSTANT_FILL`, and it does not expose a memory power-gating callback.

## Important APIs/data structures
The exported object is `lsdma_v7_1_funcs` with `.copy_mem` and `.fill_mem`. Important registers are PIO source/destination address low/high, `regLSDMA_PIO_CONTROL`, `regLSDMA_PIO_COMMAND`, `regLSDMA_PIO_STATUS`, and `regLSDMA_PIO_CONSTFILL_DATA`.

## Control flow
`lsdma_v7_1_copy_mem` writes source/destination addresses, clears control, sets `COUNT` to the requested size, clears `RAW_WAIT`, clears `CONSTANT_FILL`, and waits for PIO idle/FIFO-empty. `lsdma_v7_1_fill_mem` writes the constant data and destination address, sets `COUNT`, clears `RAW_WAIT`, sets `CONSTANT_FILL`, and waits for completion.

## Dependencies
Dependencies include AMDGPU register access, `amdgpu_lsdma_wait_for`, the v7.1 generated LSDMA headers, and the public v7.1 header.

## Integration points
The function table integrates with the generic AMDGPU LSDMA dispatch layer. The lack of `.update_memory_power_gating` means callers must handle that feature absence or rely on common/default behavior elsewhere.

## Risks
The command field changed from `BYTE_COUNT` to `COUNT`, so cross-version copy/paste would be hazardous. The local code performs no validation of size, address, overlap, or alignment. Callers expecting a memory power-gating callback must tolerate a NULL function pointer.

## Test/build signals
Build success depends on v7.1 register field definitions. Runtime signals are successful completion from `amdgpu_lsdma_wait_for` and no copy/fill error logs.
