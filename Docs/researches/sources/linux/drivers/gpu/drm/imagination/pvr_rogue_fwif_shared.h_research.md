# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_shared.h

## Purpose
This header defines firmware interface structures shared across userspace, kernel, and firmware command paths. It covers generic DMA/FW address pairs, synchronization objects, cleanup counters, common command fields, the kernel-patchable geometry/fragment shared command block, client CCB control, context-switch state, partial-render buffers, and context reset reasons.

## Important APIs/Data Structures
- Address and sync primitives: `struct rogue_fwif_dma_addr`, `struct rogue_fwif_ufo`, `struct rogue_fwif_sync_checkpoint`, and `ROGUE_FWIF_UFO_ADDR_IS_SYNC_CHECKPOINT`.
- Cleanup and common command metadata: `struct rogue_fwif_cleanup_ctl`, `struct rogue_fwif_cmd_common`, and `struct rogue_fwif_cmd_geom_frag_shared`.
- Client queue control: `struct rogue_fwif_cccb_ctl` with write, read, dependency, wrap, and AGP read offsets.
- Context switch state: `struct rogue_fwif_geom_registers_caswitch`, `struct rogue_fwif_cdm_registers_cswitch`, `struct rogue_fwif_static_rendercontext_state`, and `struct rogue_fwif_static_computecontext_state`.
- Partial-render buffers: `enum rogue_fwif_prbuffer_state` and `struct rogue_fwif_prbuffer`.
- Reset reporting: `enum rogue_context_reset_reason` and `struct rogue_context_reset_reason_data`.

## Control Flow
This is a data-contract header. Queue control flow is represented by offsets in `rogue_fwif_cccb_ctl`: host advances `write_offset`, firmware advances `read_offset`, and dependency handling uses `dep_offset`. Geometry/fragment commands begin with `rogue_fwif_cmd_geom_frag_shared` so the kernel can patch firmware addresses before firmware consumes the command.

## Dependencies
The file includes `<linux/compiler.h>` and `<linux/types.h>`. It uses `aligned_u64`, `bool`, `__aligned`, and fixed-width integer types. It includes `pvr_rogue_fwif_shared_check.h` at the end for layout assertions.

## Integration Points
`pvr_rogue_fwif.h`, `pvr_rogue_fwif_client.h`, and `pvr_rogue_fwif_resetframework.h` depend on these shared structures. The header is the common layer between high-level firmware contexts, client CCB command payloads, synchronization/fence handling, and cleanup/recovery reporting.

## Risks
- `rogue_fwif_cmd_geom_frag_shared` must remain at offset zero in geometry and fragment command structs for safe kernel patching.
- Queue offsets are byte offsets with wrap masks; incorrect alignment or wrap handling can desynchronize host and firmware.
- Reset reason enum values are externally meaningful diagnostics. Reordering or renumbering can misreport context reset causes.
- Some names and comments preserve legacy concepts such as UFOs and sync checkpoints; consumers must handle both correctly.

## Test/Build Signals
- `pvr_rogue_fwif_shared_check.h` asserts key structure sizes and offsets.
- Build failures catch ABI layout drift.
- Runtime CCB submission, fence dependency, context switch, partial render, and reset-notification tests exercise the shared contract.
