# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_virt_ras_cmd.c

## Purpose

This file implements the SR-IOV virtual RAS command path for AMDGPU VFs. It packages rascore command contexts into shared memory, sends them to the PF or remote RAS service through virtualization callbacks, retrieves command results and records, and manages VF-side unified RAS state across init and reset.

## Important APIs/Data Structures

- Public entry points include `amdgpu_virt_ras_sw_init()`, `amdgpu_virt_ras_sw_fini()`, `amdgpu_virt_ras_hw_init()`, `amdgpu_virt_ras_hw_fini()`, `amdgpu_virt_ras_handle_cmd()`, reset hooks, remote-uniras state helpers, address validity, and retired-address conversion.
- `struct amdgpu_virt_ras_cmd` stores shared-memory command resources and remote status.
- `struct amdgpu_virt_shared_mem`, `struct remote_batch_trace_mgr`, and `struct vram_blocks_ecc` support shared command buffers, batch trace retrieval, and ECC caching.
- `amdgpu_virt_ras_cmd_maps[]` maps selected common RAS command IDs to VF-specific handlers.

## Control Flow

- Software init allocates and attaches the virtual RAS command context to `amdgpu_ras_mgr`.
- Hardware init allocates or maps shared memory, negotiates remote unified RAS, and prepares command transport; hardware fini releases those resources.
- `amdgpu_virt_ras_handle_cmd()` looks up VF-supported command handlers and returns unknown-command status when not mapped.
- Remote command helpers copy command input into shared memory, invoke virtualization callbacks, wait for completion/status, and copy response data back into `ras_cmd_ctx`.
- CPER and batch trace helpers first query snapshots/overview data, then retrieve records in bounded chunks.

## Dependencies

- Depends on AMDGPU SR-IOV virtualization operations, rascore command envelopes and payload structs, manager context, GPU memory/shared-memory helpers, and kernel allocation/copy utilities.
- Uses rascore command IDs for CPER, batch trace, ECC, auto-update, address check, and retired-address conversion.
- Requires PF/remote side support for the shared command protocol.

## Integration Points

- `amdgpu_ras_submit_cmd()` routes all VF command submissions here.
- `amdgpu_ras_mgr_sw_init()`, `hw_init()`, `pre_reset()`, and `post_reset()` call the virtual RAS lifecycle hooks on SR-IOV VFs.
- Remote unified RAS status integrates with `amdgpu_uniras_enabled()` through `amdgpu_virt_ras_remote_uniras_enabled()`.

## Risks

- Shared-memory command layout and sizes must match the remote PF/service implementation.
- Snapshot/record retrieval must handle records changing between overview and fetch.
- VF code has a distinct command map; unsupported common commands may return unknown even when PF hardware supports them.
- Reset hooks must preserve or reestablish remote command state without racing in-flight commands.

## Test/Build Signals

- Build signal: compiles with virtualization callbacks and rascore command payload definitions.
- Runtime signal: on SR-IOV VFs, RAS commands return remote data for CPER, batch traces, ECC status, and address conversion.
- Failure signal: unknown command responses, invalid shared-memory pointers, or lost remote-uniras state after reset indicate VF/PF protocol or lifecycle issues.
