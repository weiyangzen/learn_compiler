# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c

## Purpose

This file supplies KFD-to-KGD callbacks for GC 9.4.3 hardware. It adapts GFX9-style compute and debugger behavior to the GC 9.4.3 register layout, with special handling for SDMA MQDs, PASID/VMID mappings, HQD load, trap masks, address watches, and doorbell extraction.

## Important APIs/Data Structures

- `get_sdma_mqd()` and `get_mqd()` cast opaque MQD memory to `struct v9_sdma_mqd` and `struct v9_mqd`.
- `get_sdma_rlc_reg_offset()` computes per-instance SDMA RLC register offsets.
- `kgd_gfx_v9_4_3_hqd_sdma_load/dump/is_occupied/destroy()` implement SDMA queue lifecycle for GC 9.4.3.
- `kgd_gfx_v9_4_3_set_pasid_vmid_mapping()` writes PASID-to-VMID state for the hardware layout.
- `kgd_gfx_v9_4_3_hqd_load()` loads compute queue MQD state into HQD registers.
- `kgd_gfx_v9_4_3_disable_debug_trap()`, `validate_trap_override_request()`, trap mask map helpers, and `set_wave_launch_trap_override()` implement debugger controls.
- `kgd_gfx_v9_4_3_set_address_watch()` and `clear_address_watch()` program debugger watchpoints.
- `gc_9_4_3_kfd2kgd` combines local overrides with shared GFX9 and Aldebaran helpers.

## Control Flow

- SDMA queue load and compute HQD load parse MQD fields, select register instances, program base/read/write/doorbell/control fields, and activate queues.
- Destroy paths request dequeue or reset and poll for inactive status with timeout handling.
- PASID mapping writes the PASID into VMID-related registers used by address translation and fault attribution.
- Debugger flow validates requested trap overrides, maps software trap masks to hardware bits, writes debug registers, and restores previous mask information for callers.
- The callback table delegates unchanged operations such as SH memory programming, interrupts, HIQ loading, occupancy, trap handler settings, wait counts, and reset to shared GFX9/Aldebaran helpers.

## Dependencies

- Depends on `amdgpu_amdkfd.h`, GFX9 helper declarations, Aldebaran debug declarations, `v9_structs.h`, SOC15 register access, and generated GC/SDMA register offset and mask headers.
- Uses the shared KFD callback contract through `struct kfd2kgd_calls`.
- Uses `read_user_wptr()` from the common header in queue load paths that need a user write pointer.

## Integration Points

- `gc_9_4_3_kfd2kgd` is the selected callback table for GC 9.4.3 KFD devices.
- Shared GFX9 functions remain integration points for functionality not overridden here.
- The file bridges KFD queue/debug APIs to GC 9.4.3-specific register fields while preserving the common MQD-driven workflow.

## Risks

- Register offsets and instance selection are generation-specific; using plain GFX9 offsets where GC 9.4.3 differs would corrupt queue programming.
- Trap mask mapping is explicit software-to-hardware translation and can easily drift from debugger ABI expectations.
- SDMA doorbell and queue base comparisons determine occupancy/destruction correctness; incorrect extraction can leave stale queues active.
- Mixed reuse of Aldebaran and GFX9 helpers requires callback-table review whenever shared helper semantics change.

## Test/Build Signals

- Build signal: compilation catches missing generated register names and callback signature mismatches.
- Runtime signal: compute and SDMA queue creation/destruction, PASID fault attribution, debugger trap override, and address watchpoints are the main coverage points.
- Diagnostic signal: HQD/SDMA dumps should show MQD-derived register state for active queues.
