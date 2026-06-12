# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.h

## Purpose
This header defines common SDMA state, RAS identifiers, SDMA function callbacks, copy/fill buffer command callbacks, and public helper prototypes for AMDGPU SDMA engines.

## Important APIs/Data Structures
Important definitions include `AMDGPU_MAX_SDMA_INSTANCES`, `enum amdgpu_sdma_irq`, `struct amdgpu_sdma_csa_info`, `struct amdgpu_sdma_funcs`, `struct amdgpu_sdma_instance`, `enum amdgpu_sdma_ras_memory_id`, `struct amdgpu_sdma_ras`, `struct amdgpu_sdma`, and `struct amdgpu_buffer_funcs`. Macros `amdgpu_emit_copy_buffer` and `amdgpu_emit_fill_buffer` dispatch through memory-manager buffer funcs.

## Control Flow
The header itself declares interfaces. Runtime control is driven by SDMA IP code populating instances, rings, firmware pointers, IRQ sources, reset callbacks, and buffer command emitters. Common SDMA code uses these fields for firmware loading, RAS dispatch, debug controls, queue reset, and buffer migration/fill operations.

## Dependencies
It includes `amdgpu_ras.h` and references AMDGPU ring, device, BO, IRQ, firmware, and IV entry types. Buffer command callbacks operate on `struct amdgpu_ib`.

## Integration Points
SDMA IP blocks use this as their shared ABI. Memory management uses `amdgpu_buffer_funcs` for copy/fill IB emission. Reset recovery uses `supported_reset`, `reset_callback_list`, per-instance guilty flags, and `amdgpu_sdma_reset_engine`. RAS code uses the memory ID enum and `ras_if`.

## Risks
The instance array has a fixed maximum of 16; mask and IRQ enum values must stay aligned. The union fields for AID/XCC and instance-per-AID/XCC require caller awareness of the active topology. Function callbacks are optional in places, so reset and queue control paths must guard missing callbacks.

## Test/Build Signals
Build signals include SDMA IP implementations compiling with this structure layout. Runtime validation includes ring initialization for each instance, page queue support, copy/fill IB emission, RAS registration, IRQ handling, and per-engine reset.
