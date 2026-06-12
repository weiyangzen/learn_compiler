# Research: sources/linux/drivers/gpu/drm/amd/include/cik_structs.h

## Purpose

`cik_structs.h` defines packed-by-convention hardware context layouts for AMD CIK-era queue management. It describes the compute MQD layout and the SDMA RLC register save/restore layout as C structs made entirely of 32-bit register-sized fields.

These structs let driver code initialize, save, restore, or inspect queue state using named fields instead of anonymous dword indexes.

## Important APIs/Data Structures

- `struct cik_mqd` models a CIK compute Memory Queue Descriptor. It includes compute dispatch dimensions, program/TBA/TMA addresses, resource registers, VMID, static thread management, user data registers, compute invocation counters, HQD queue state, PQ/IB pointers and controls, atomic preop registers, MQD timestamps, IQ timer packet dwords, and doorbell IDs.
- `struct cik_sdma_rlc_registers` models SDMA RLC state for a queue/ring. It includes ring buffer control/base/read/write pointers, write-pointer polling address, read-pointer report address, indirect-buffer control/base/read pointer, context status, doorbell, virtual address, APE1 control, many reserved dwords, and driver-internal `sdma_engine_id`/`sdma_queue_id` fields using the final reserved slots.
- Both structs use fixed `uint32_t` fields, matching hardware dword register save areas.

## Control Flow

The header has no functions. The implied driver flow is:

1. Allocate or map a memory area for a CIK compute MQD or SDMA RLC state block.
2. Populate fields from scheduler/ring/queue configuration and hardware register values.
3. Program hardware with the memory address or copy fields to/from hardware registers during queue setup, suspend, resume, reset, or preemption flows.
4. Use reserved field positions to preserve hardware-required dword offsets; for SDMA, reserved slots 126 and 127 are repurposed for driver-internal engine and queue IDs.

## Dependencies

- The header assumes `uint32_t` is already defined by the includer; it does not include a fixed-width integer header itself.
- It depends on CIK hardware documentation for exact register order and field interpretation.
- Consumers depend on the field order and total size matching firmware/hardware expectations.

## Integration Points

- AMDGPU command processor and compute scheduler code can use `struct cik_mqd` when creating or restoring CIK compute queues.
- SDMA queue management can use `struct cik_sdma_rlc_registers` for RLC context save/restore or queue identification.
- Doorbell, VMID, ring buffer, IB, and HQD fields integrate with memory management, scheduler, and interrupt/doorbell setup code.

## Risks

- Field order is ABI-critical. Reordering, removing reserved fields, or changing field types would shift hardware dword offsets and break queue state.
- The structs do not self-validate sizes or offsets. Consumers should use compile-time assertions elsewhere if these layouts are hardware-visible.
- Reserved fields are numerous; writing undefined values into hardware-reserved positions can cause subtle queue or reset failures.
- `sdma_engine_id` and `sdma_queue_id` intentionally reuse reserved hardware slots for driver metadata. Any future hardware interpretation of those slots would require careful migration.
- Since no include provides `uint32_t`, include-order mistakes can produce build failures in translation units that include this file directly.

## Test/Build Signals

- Kernel compile coverage verifies `uint32_t` availability and catches syntax/layout usage issues.
- Compile-time `sizeof` and `offsetof` checks in consuming code would be the best signal that these structures still match CIK hardware layouts.
- Runtime validation comes from successful compute queue creation, dispatch, preemption/reset recovery, SDMA ring operation, suspend/resume, and GPU reset on CIK hardware.
- Debug dumps comparing struct fields against hardware register snapshots can catch offset drift or incorrect initialization.
