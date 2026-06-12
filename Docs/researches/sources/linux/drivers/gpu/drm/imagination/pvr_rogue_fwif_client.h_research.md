# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_client.h

## Purpose
This header defines the client command payloads that are submitted through Rogue client CCB streams for geometry, fragment, compute, and transfer work. It captures the firmware-visible register programming blocks and command flags used by data-master workloads.

## Important APIs/Data Structures
- Parameter management constants: `ROGUE_PM_PAGE_SIZE` and `ROGUE_PM_MAX_FREELIST_SIZE`.
- Command flags: `ROGUE_GEOM_FLAGS_*`, `ROGUE_FRAG_FLAGS_*`, `ROGUE_COMPUTE_FLAG_*`, and `ROGUE_TRANSFER_FLAGS_*`.
- Geometry command ABI: `struct rogue_fwif_geom_regs`, `struct rogue_fwif_dummy_rgnhdr_init_geom_regs`, and `struct rogue_fwif_cmd_geom`.
- Fragment command ABI: `struct rogue_fwif_frag_regs` and `struct rogue_fwif_cmd_frag`.
- Compute command ABI: `struct rogue_fwif_compute_regs` and `struct rogue_fwif_cmd_compute`.
- Transfer command ABI: `struct rogue_fwif_transfer_regs` and `struct rogue_fwif_cmd_transfer`.

## Control Flow
This header has no executable flow. Its structures describe how a prepared workload is packed:
1. Shared fields, such as frame or HWRT references, are placed first where required by `pvr_rogue_fwif_shared.h`.
2. Data-master-specific register blocks follow.
3. Flags and optional feature/BRN fields control firmware behavior for first/last geometry kicks, partial render fences, depth/stencil/scratch buffers, overlap prevention, user-mode compute queues, multicore execution count, and transfer setup.

## Dependencies
The file includes Linux bits, kernel, size, and type headers, and depends on `pvr_rogue_fwif_shared.h` for common command and synchronization structures. It includes `pvr_rogue_fwif_client_check.h` at the end for layout verification.

## Integration Points
These structures are the typed representation of client CCB payloads consumed by firmware data masters. They integrate with stream parsing rules from `pvr_rogue_fwif_stream.h`, common CCB headers from `pvr_rogue_fwif.h`, and shared geometry/fragment address patching from `pvr_rogue_fwif_shared.h`. Kernel code must patch firmware addresses in the shared geometry/fragment block rather than letting userspace control them directly.

## Risks
- Field layout is firmware ABI; accidental padding or reordering breaks command parsing.
- Many fields are only valid for particular features or BRNs. Populating feature-specific fields on unsupported hardware, or failing to populate them on affected hardware, can corrupt workloads.
- The geometry/fragment shared block must stay first where documented so the kernel can safely patch addresses without understanding all single-BVNC command details.
- The fragment register block is large and mixed-width; alignment before 64-bit fields is critical.

## Test/Build Signals
- `pvr_rogue_fwif_client_check.h` asserts offsets and sizes for all command structures.
- Build coverage catches static layout drift.
- Runtime validation should include geometry, fragment, compute, and transfer submissions, including feature-gated cases such as draw indirect, BRN workaround extension fields, ZLS, multicore execute counts, and user-mode compute queues.
