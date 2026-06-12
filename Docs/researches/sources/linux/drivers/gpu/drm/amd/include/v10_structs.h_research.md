# Research: sources/linux/drivers/gpu/drm/amd/include/v10_structs.h

## Purpose

`v10_structs.h` defines AMD GPU generation v10 queue and context-save memory layouts. The file is a register/firmware ABI map: it names dword offsets for graphics MQDs, SDMA MQDs, compute MQDs, indirect-buffer state, and graphics metadata so driver code can allocate, initialize, save, restore, and inspect GPU queue state with the layout expected by hardware and firmware.

## Important APIs/data structures

- Include guard: `V10_STRUCTS_H_`.
- `struct v10_gfx_mqd`:
  - 512 dwords of graphics MQD state.
  - Contains many reserved slots plus important graphics queue fields such as `disable_queue`, MQD base address, HQD active/VMID/priority/quantum/base/read/write pointer fields, doorbell control, HQD status/control, primitive counters, SQ thread trace fields, shader resource fields, occlusion counters, streamout buffer filled sizes, DMA limits, and IB base fields.
- `struct v10_sdma_mqd`:
  - SDMA queue state including ring-buffer control/base/read/write pointers, write-pointer polling, IB control/base/size, skip/context/doorbell/status/watermark/preempt/mid-command fields, reserved padding, and driver-internal `sdma_engine_id` and `sdma_queue_id`.
- `struct v10_compute_mqd`:
  - Compute dispatch, program, VMID, resource limit, static thread-management, restart/relaunch, wave restore, user data, invocation counters, MQD query/connect/save/restore timestamps, GDS/context-save addresses, HQD persistent state and queue controls, EOP, context-save, AQL, IQ timer packet, set-resources packet, queue doorbell IDs, and reserved tail up to 512 dwords.
- `struct v10_ce_ib_state`:
  - Constant-engine indirect-buffer completion, offset, and chained-IB address/size state; documented as 10 dwords.
- `struct v10_de_ib_state`:
  - Draw-engine IB completion, offsets, chained IBs, preamble ranges, indirect draw/dispatch bases, GDS backup, index base, and sample control; documented as 27 dwords.
- `struct v10_gfx_meta_data`:
  - 4 KiB metadata block containing `v10_ce_ib_state`, reserved padding, `v10_de_ib_state`, preempted PFP IB base address, and a large reserved tail.

The field comments in the large MQD structs identify exact dword offsets and hex offsets, which are part of the intended hardware layout.

## Control flow

There is no executable control flow. The operational flow implied by the layouts is:

1. AMDGPU allocates queue/MQD memory with the alignment and size required by the target engine.
2. Driver initialization code writes selected fields such as base addresses, VMIDs, priorities, doorbells, queue controls, and context-save addresses.
3. Hardware or firmware consumes and updates the MQD while queues execute.
4. Preemption, context save/restore, debugging, or hang recovery code reads back timestamp, pointer, status, counter, IB, and metadata fields.
5. Reserved dwords preserve hardware-specified offsets and future expansion space.

## Dependencies

- Uses `uint32_t`; including translation units must provide fixed-width integer definitions through kernel headers or prior includes.
- Depends on AMD v10 graphics, compute, and SDMA hardware documentation for the exact meaning of each dword.
- No local includes or helper macros are present.
- No explicit packing directive is in this file; the all-`uint32_t` field composition naturally keeps the layout in 4-byte units, but consumers still rely on standard C struct layout for sequential dword fields.

## Integration points

- Graphics queue setup and context switching through `v10_gfx_mqd`.
- SDMA queue setup and scheduler bookkeeping through `v10_sdma_mqd`.
- Compute queue setup, AQL/HQD programming, and dispatch state save/restore through `v10_compute_mqd`.
- Preemption metadata and indirect-buffer resume handling through `v10_ce_ib_state`, `v10_de_ib_state`, and `v10_gfx_meta_data`.
- Debugging/profiling paths that inspect counters, SQ thread trace state, query timestamps, queue pointers, and hardware execution status.

## Risks

- This is a layout contract. Adding, deleting, reordering, or changing any field width can shift all subsequent offsets and break hardware/firmware interaction.
- Large reserved regions are intentional padding; treating them as removable dead fields would corrupt offsets.
- The file does not include static size or offset assertions. Offset comments document intent, but the compiler is not checking them here.
- Similar names across GFX, SDMA, and compute MQDs can lead to writing a field for the wrong engine layout.
- Driver-internal fields such as `sdma_engine_id` and `sdma_queue_id` sit inside otherwise hardware-shaped structs; callers must know which dwords are safe for software use.
- The metadata block has explicit alignment expectations in comments, including 4 KiB and 64-byte alignment constraints.

## Test/build signals

- Build signal: AMDGPU users of these structs compile with `uint32_t` available and no duplicate type definitions.
- ABI validation signal: `sizeof` and `offsetof` checks, if present in consumers or added later, should match the documented dword offsets and 512-dword/4 KiB expectations.
- Runtime signals:
  - v10 graphics, compute, and SDMA queues initialize, execute, preempt, and recover without pointer/status corruption.
  - Debug counters, thread trace data, and query timestamps read plausible values.
  - Context save/restore and indirect-buffer resume paths restore expected state.
- Failure signals:
  - GPU hangs, failed queue mapping, incorrect doorbell behavior, broken preemption, or corrupted context metadata after layout edits suggest struct offset mismatch.
