# Research: sources/linux/drivers/gpu/drm/amd/include/v9_structs.h

## Purpose

`v9_structs.h` defines AMD GPU v9 hardware-facing queue and graphics metadata layouts. It is a declaration-only header used as an ABI map between driver memory and the command processor, SDMA engine, graphics pipeline, and context save/restore machinery. The file contains no functions; its value is the exact ordering of `uint32_t` fields in each struct.

The header covers SDMA MQDs, compute MQDs, a small allocation wrapper for compute MQDs plus driver-managed sideband words, and graphics context metadata for CE/DE indirect-buffer state.

## Important APIs/Data Structures

- `struct v9_sdma_mqd` describes an SDMA runlist/context queue descriptor. It includes ring buffer control/base/read/write pointer state, write-pointer polling, IB state, skip/status/doorbell/watermark fields, CSA address fields, preemption and mid-command state, many reserved words, and driver-internal `sdma_engine_id` and `sdma_queue_id` stored in slots documented as repurposed `reserved_126,127`.
- `struct v9_mqd` is the main compute queue descriptor. It contains compute dispatch dimensions, program/TBA/TMA addresses, shader resource registers, VMID/resource limits, static thread management, restart and wave restore controls, user data registers, command processor query/connect/save/restore timestamps, GDS/context-save/dynamic mask addresses, HQD queue and IB controls, EOP/context-save/AQL state, IQ timer packets, PM4 resource packets, queue doorbell IDs, and a reserved tail through `reserved_511`.
- `struct v9_mqd` uses two anonymous unions. One overlays offsets 39-42 between `compute_static_thread_mgmt_se4..se7` and newer logical-XCC/TG chunk fields. The other overlays offsets 225-226 between reserved words and `pm4_target_xcc_in_xcp`/`cp_mqd_stride_size`. This lets one layout represent related hardware revisions without changing total offsets.
- `struct v9_mqd_allocation` wraps a `struct v9_mqd` and appends driver-visible words for `wptr_poll_mem`, `rptr_report_mem`, `dynamic_cu_mask`, and `dynamic_rb_mask`.
- `struct v9_ce_ib_state` records CE indirect-buffer state. Its comments divide the 10-DWORD payload into non-chained and chained IB sections.
- `struct v9_de_ib_state` records DE indirect-buffer and preamble state. Its comments identify a 27-DWORD payload with non-chained IB state, chained IB state, preamble chain addresses, indirect draw/dispatch bases, GDS backup address, index base address, and sample control.
- `struct v9_gfx_meta_data` combines CE and DE payloads into a 4 KiB graphics metadata block. It places `v9_ce_ib_state` first with padding to a 4 KiB-aligned area, places `v9_de_ib_state` after `reserved1[54]` with a 64-byte alignment note, stores preempted PFP IB base address words, and fills the rest with `reserved2[931]`.

The only preprocessor API is the `V9_STRUCTS_H_` include guard.

## Control Flow

This file has no runtime branches, loops, or calls. Its behavioral sequence is:

1. The include guard admits the declarations once.
2. AMDGPU v9-specific code includes the header.
3. Driver code allocates or maps memory using these structs.
4. Queue initialization, context switching, preemption, and metadata save/restore code writes fields at the offsets expected by hardware or firmware.

The anonymous unions provide compile-time field-name alternatives for the same physical DWORD locations. They are not runtime variants; callers must know which interpretation applies to the hardware path they are programming.

## Dependencies

The header depends on `uint32_t` being defined before inclusion. It does not include standard or Linux integer headers itself. It has no direct include dependencies, macros, enums, or function declarations.

Its non-C dependencies are the v9 hardware/firmware layout contracts implied by the field order, comments, and total-size notes. Natural C layout for consecutive 32-bit fields is assumed.

## Integration Points

The SDMA layout integrates with SDMA queue setup, doorbell programming, preemption, context save area handling, and driver queue bookkeeping. The compute MQD integrates with command processor HQD programming, shader dispatch setup, AQL/packet queues, EOP and context-save memory, GDS save state, dynamic CU/RB mask handling, doorbell IDs, and queue timing/query reporting.

`v9_mqd_allocation` is an important integration bridge because it pairs the hardware MQD image with extra memory words the driver uses for write-pointer polling, read-pointer reporting, and dynamic masks. Code that needs a raw MQD must distinguish `struct v9_mqd` from the larger allocation wrapper.

The graphics metadata structs integrate with v9 context save/restore and preemption. The CE and DE payload comments document expected DWORD counts and alignment-sensitive placement inside the 4 KiB `v9_gfx_meta_data` block.

## Risks

- ABI/layout drift is the main risk. These structures are hardware-visible; any field reordering, type-width change, padding change, or reserved-field removal can break queue programming or context restore.
- There are no compile-time `sizeof()` or `offsetof()` assertions in this file. Comments such as "Total of 4K Bytes" and offset annotations are not enforced by the compiler.
- Anonymous unions make hardware-revision overlays convenient but can hide semantic differences. Code must not assume both union interpretations are simultaneously meaningful.
- The header may fail when included alone because it relies on an external definition of `uint32_t`.
- `v9_mqd_allocation` is larger than the hardware MQD and should not be used where a raw 512-DWORD MQD image is required.
- The SDMA `reserved_126,127` repurposing means full-struct copies or dumps include driver-internal values in positions that may otherwise look reserved.
- The graphics metadata layout has alignment-sensitive comments. Consumers must preserve allocation and placement constraints outside this header.

## Test/Build Signals

Build signals come from AMDGPU v9 translation units that include and instantiate these structs. Strong static validation would assert the expected sizes: `struct v9_sdma_mqd` should cover 128 DWORDs, `struct v9_mqd` should cover 512 DWORDs, `struct v9_ce_ib_state` should cover 10 DWORDs, `struct v9_de_ib_state` should cover 27 DWORDs, and `struct v9_gfx_meta_data` should cover 4 KiB. Targeted `offsetof()` checks for union overlays, queue doorbell IDs, HQD fields, and metadata payload boundaries would catch accidental drift.

Runtime validation is indirect: successful v9 compute queue creation, SDMA queue operation, command submission, preemption, context save/restore, suspend/resume, and graphics metadata restore paths indicate that the declared layouts still match the hardware and firmware expectations. A syntax-only standalone test needs to include a fixed-width integer header before this file.
