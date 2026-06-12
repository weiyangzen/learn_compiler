# Research: sources/linux/drivers/gpu/drm/amd/include/v12_structs.h

## Purpose

`v12_structs.h` defines fixed 32-bit word layouts for AMD GPU queue metadata used by gfx, SDMA, compute, and MES queue handling on v12/v12.1 hardware generations. The file is a declaration-only ABI description: it contains no executable functions, only packed-by-construction C structs composed of `uint32_t` fields and large reserved ranges that preserve exact hardware DWORD offsets.

The header is meant to be included by driver code that allocates, initializes, saves, restores, or inspects MQD-style queue state. Offset comments beside nearly every field document the expected DWORD index and hexadecimal register-layout position, making the file a hardware contract rather than a normal in-memory data model.

## Important APIs/Data Structures

- `struct v12_gfx_mqd` is a 512-DWORD graphics MQD layout. It begins with shadow and firmware work-area addresses, query/checksum fields, task-shader control fields, gfx HQD ring and doorbell state, control-buffer/draw-ring fields, DFWX fields, large reserved ranges, and final `fence_address_lo/hi` fields at offsets 510 and 511.
- `struct v12_sdma_mqd` describes an SDMA queue descriptor. It includes ring buffer control/base/read/write pointers, IB state, doorbell and CSA addresses, scheduling/preemption/mid-command fields, MQD base/control fields, and repurposes the final reserved words 126 and 127 as `sdma_engine_id` and `sdma_queue_id` for driver-internal identity.
- `struct v12_compute_mqd` is a 512-DWORD compute queue descriptor. It covers dispatch dimensions, program addresses, scratch addresses, shader resource controls, static thread management, user accumulators, user data slots, CP query/save/restore timestamps, HQD packet queue and IB state, EOP/context-save state, PM4 resource packets, doorbell IDs, DFWX fields, fence fields, and `gws_0_val` through `gws_63_val`.
- `struct v12_1_compute_mqd` is a larger v12.1 compute MQD variant extending to 1024 DWORDs. Compared with `v12_compute_mqd`, it moves/renames several early compute fields, adds v12.1 scheduling concepts such as logical XCC, TG chunk sizing, prescaled dimensions, `tg_counter_id`, 32 user data slots, `compute_relaunch2`, HQD graphics/DDID/dequeue/AQL/KD fields, `xcc_sync_counter`, and queue-connect DFWX addresses.
- `struct v12_1_mes_mqd` is a 1024-DWORD MES-facing compute-style MQD. It resembles `v12_1_compute_mqd` but includes `compute_start_total_lo/hi` at offsets 44 and 45 and keeps MES-oriented queue-management fields, extended user data slots, HQD/AQL/KD state, XCC synchronization, DFWX client/queue-connect addresses, and a large reserved tail.

All exported names are struct tags rather than functions or macros. The only include guard is `V12_STRUCTS_H_`.

## Control Flow

There is no runtime control flow in this file. The effective control flow is structural:

1. The include guard prevents duplicate definitions.
2. Driver code includes the header.
3. Driver code treats instances of these structs as hardware-visible or firmware-visible memory layouts.
4. Initialization and save/restore code elsewhere writes selected fields by name while reserved fields preserve the positions of later hardware words.

The order of fields is the central behavior. Reordering a member, changing a type width, or removing a reserved field changes the binary layout consumed by command processor, SDMA, firmware, MES, or queue-management code.

## Dependencies

The header depends on a prior definition of `uint32_t`; it does not include `<stdint.h>` or Linux fixed-width type headers itself. It also depends implicitly on C compiler struct layout rules for consecutive `uint32_t` members: every field is 4 bytes and naturally aligned, so the declared order maps directly to DWORD offsets.

The file does not include other project headers and does not reference external macros, functions, or enums. Hardware and firmware dependencies are encoded through field names and offset comments, not through C-level includes.

## Integration Points

The primary integration points are AMDGPU queue setup, context save/restore, scheduler, SDMA, gfx, compute, and MES code that needs generation-specific MQD layouts. Callers are expected to select the correct struct for the ASIC/IP version, allocate memory with the size/alignment required by the surrounding driver, zero or initialize reserved regions as appropriate, then program hardware or firmware-visible addresses and controls.

Key integration-sensitive regions include ring base/read/write pointers, doorbell controls, VMID and priority fields, queue active/mapped state, context-save and EOP pointers, DFWX fields, GWS values, and the v12.1 XCC/DDID/AQL/KD fields. The `sdma_engine_id` and `sdma_queue_id` words are explicitly driver-internal despite occupying reserved hardware-layout slots, so code sharing raw MQD images must account for those software-owned values.

One notable integration signal is the final comment `#endif /* V11_STRUCTS_H_ */`, which does not match the `V12_STRUCTS_H_` guard. This is harmless to preprocessing but can confuse review and generated documentation.

## Risks

- Layout drift is the dominant risk. These structs encode hardware ABI offsets; field insertion, deletion, type changes, compiler packing changes, or accidental reordering can silently corrupt queue programming.
- The file is declaration-only and has no compile-time size or offset assertions. Offset comments are useful for humans but do not enforce that `offsetof()` and `sizeof()` match the intended hardware contracts.
- The header assumes `uint32_t` is already available from an includer. Including it in isolation may fail in translation units that have not already pulled in fixed-width integer definitions.
- v12 and v12.1 structs are similar but not interchangeable. Shared field names at different offsets, expanded user-data regions, and v12.1-only fields such as `xcc_sync_counter`, DDID state, KD state, and queue-connect addresses create migration risk if code casts or copies between generations.
- Large reserved ranges are easy to treat as inert, but some reserved words are repurposed for software state or future hardware fields. Bulk zeroing, dumping, or comparing full structs should be deliberate.
- The mismatched closing include-guard comment can mislead maintainers into thinking the file was copied from v11 without complete review.

## Test/Build Signals

Useful validation signals are compile coverage from AMDGPU translation units that include this header and build paths for v12/v12.1 gfx, SDMA, compute, and MES support. Stronger tests would add static assertions for `sizeof(struct v12_gfx_mqd) == 512 * sizeof(uint32_t)`, `sizeof(struct v12_compute_mqd) == 512 * sizeof(uint32_t)`, and `sizeof(struct v12_1_compute_mqd)`/`sizeof(struct v12_1_mes_mqd) == 1024 * sizeof(uint32_t)`, plus targeted `offsetof()` checks for fields called out by hardware tables.

Because the file has no executable code, runtime signals come indirectly from queue bring-up, suspend/resume, preemption, context-save/restore, MES scheduling, SDMA queue operation, doorbell writes, and command submission tests on matching AMD hardware. A standalone syntax check must include a fixed-width integer definition before this header.
