# Research: sources/linux/drivers/gpu/drm/amd/include/v11_structs.h

## Purpose

`v11_structs.h` defines AMD GPU generation v11 queue-state memory layouts for graphics, SDMA, and compute engines. Like the v10 header, it is an ABI map rather than algorithmic code: it preserves exact dword offsets used by hardware, firmware, and AMDGPU queue-management code.

## Important APIs/data structures

- Include guard: `V11_STRUCTS_H_`.
- `struct v11_gfx_mqd`:
  - 512 dwords of graphics MQD state.
  - Starts with v11-specific shadow, GDS backup, firmware work-area, shadow initialization, and IB VMID fields.
  - Includes checksum/query fields, control-buffer address, `disable_queue`, MQD base address, graphics HQD active/VMID/priority/quantum/base/read/write pointer/doorbell/control/status fields, primitive counters, SQ thread trace fields, shader resource fields, occlusion counters, streamout filled sizes, DMA limits, IB base fields, and final `fence_address_lo/hi`.
- `struct v11_sdma_mqd`:
  - SDMA ring and IB state including ring control/base/read/write pointers, read-pointer report address, doorbell/log/offset, CSA address, scheduler control, preemption fields, write-pointer polling address, AQL control, mid-command data, debug fields, reserved padding, and driver-internal `sdma_engine_id` and `sdma_queue_id`.
- `struct v11_compute_mqd`:
  - Compute dispatch/program/resource layout for v11, including dispatch packet address, dispatch scratch base, request control, user accumulators, program resource 3, DDID/checksum/static thread management extensions, dispatch interleave, user data, invocation counters, MQD query/connect/save/restore timestamps, GDS/context-save state, HQD persistent state, queue controls, EOP/context-save/AQL fields, IQ timer packet, set-resources packet, queue doorbell IDs, control-buffer/draw-ring fields, final fence address, and GWS values.

Compared with the v10 counterpart, v11 introduces and moves several fields: graphics shadow/control/fence fields, SDMA scheduler/preempt/debug differences, and compute dispatch packet/scratch/checksum/GWS/control-buffer fields.

## Control flow

There is no runtime control flow in the header. The implied flow is the hardware queue lifecycle:

1. AMDGPU selects the v11 layout for compatible ASICs.
2. Driver code writes queue initialization fields, including queue bases, VMIDs, priorities, doorbells, context-save locations, control buffers, and engine-specific dispatch/ring state.
3. Hardware and firmware read and update the MQD as work executes.
4. Save/restore, preemption, health diagnostics, and debug code inspect query timestamps, pointers, status registers, counters, fence addresses, and GWS/control-buffer state.

## Dependencies

- Uses `uint32_t`; callers must include it in a kernel/AMDGPU context where fixed-width integer types are already defined.
- Depends on AMD v11 hardware and firmware documentation for exact register semantics.
- No local includes and no packing directives are present. Since all fields are 32-bit words, normal C struct layout should preserve one-dword increments, but the ABI still depends on unchanged field order.

## Integration points

- v11 graphics queue setup, queue disable/enable, doorbell programming, query/fence reporting, and thread-trace/counter diagnostics.
- v11 SDMA ring setup, IB execution, scheduler/preempt state, and software identification of engine/queue IDs.
- v11 compute queue setup, dispatch packet and scratch handling, AQL/HQD programming, context save/restore, GWS state, control-buffer/draw-ring coordination, and queue completion fencing.
- AMDGPU version-dispatch code that chooses `v11_*_mqd` instead of older generation layouts.

## Risks

- Struct offsets are hardware ABI. Any field reorder, deletion of reserved dwords, or type-width change can break queue execution or context switching.
- The header relies on comments for offset documentation and does not include file-local `static_assert` or `offsetof` checks.
- Some SDMA reserved field comments show inconsistent offset numbering around `reserved_71` through `reserved_78`; code should trust actual field order and validated hardware docs rather than comments alone.
- The large similarity to `v10_structs.h` makes copy/paste mistakes likely when updating one generation but not the other.
- Driver-internal fields embedded in hardware-like structures require careful handling during serialization, dumps, and firmware-visible memory initialization.
- Newer v11 fields such as control-buffer, draw-ring, fence, checksum, and GWS state increase the risk of partial initialization bugs.

## Test/build signals

- Build signal: v11 AMDGPU code compiles with these struct names and `uint32_t` available.
- ABI validation signal: `sizeof`/`offsetof` tests should match documented 512-dword layouts and named offsets.
- Runtime signals:
  - v11 graphics, compute, and SDMA queues initialize and run workloads correctly.
  - Preemption, save/restore, queue fencing, and reset recovery operate without corrupting queue state.
  - Debug/query fields such as timestamps, wave counts, read/write pointers, counters, and fence addresses report coherent values.
- Failure signals:
  - Queue hangs, invalid doorbell behavior, corrupted GWS/control-buffer state, bad fence completion, or broken debug dumps indicate likely layout mismatch or incomplete initialization.
