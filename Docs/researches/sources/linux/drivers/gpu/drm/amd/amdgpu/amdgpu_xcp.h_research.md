# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_xcp.h

## Purpose
`amdgpu_xcp.h` defines the AMDGPU accelerated compute partitioning interface. It describes how a physical GPU is split into XCPs, how IP instances are assigned to each partition, and how partition-aware open, scheduler, suspend/resume, sysfs, and mode-switch code interacts with ASIC-specific implementations.

## Important APIs/Data Structures
- `MAX_XCP`, `AMDGPU_XCP_MODE_NONE`, `AMDGPU_XCP_MODE_TRANS`, `AMDGPU_XCP_NO_PARTITION`, and `XCP_INST_MASK()` define partition limits, sentinel modes, and instance masks.
- `enum AMDGPU_XCP_IP_BLOCK` covers GFXHUB, GFX, SDMA, and VCN partitioned blocks.
- `struct amdgpu_xcp_ip`, `struct amdgpu_xcp`, `struct amdgpu_xcp_cfg`, and `struct amdgpu_xcp_mgr` hold per-IP masks, per-partition DRM/scheduler state, resource descriptions, and manager-wide mode state.
- `struct amdgpu_xcp_ip_funcs` and `struct amdgpu_xcp_mgr_funcs` provide IP and ASIC callbacks for partition lifecycle and mode queries.
- Public APIs include `amdgpu_xcp_mgr_init()`, `amdgpu_xcp_init()`, partition query/switch/restore helpers, scheduler selection helpers, and sysfs init/fini.

## Control Flow
The header does not implement the manager but fixes the dispatch model: common XCP code calls `amdgpu_xcp_mgr_funcs` to query or switch partition modes and uses per-IP `amdgpu_xcp_ip_funcs` for prepare/suspend/resume actions against instance masks. Inline helpers return a default one-XCP count when no manager exists and iterate only valid entries in `xcp_mgr->xcp`.

## Dependencies
It depends on Linux PCI and xarray types plus `amdgpu_ctx.h`. The structures refer to DRM devices, DRM schedulers, AMDGPU scheduler entities, KFD-facing flags, and `struct amdgpu_device` through forward declarations or included AMDGPU types.

## Integration Points
ASIC files such as `aqua_vanjaram.c` populate `amdgpu_xcp_mgr_funcs`. GPU open, context scheduling, KFD partition switches, suspend/resume, and sysfs presentation consume the manager and per-XCP state declared here.

## Risks
- Incorrect instance masks can route reset, suspend, or scheduling operations to the wrong hardware partition.
- `MAX_XCP` is a hard array limit; ASIC modes must not overrun it.
- `amdgpu_xcp_get_num_xcp()` silently reports one partition when the manager is absent, so callers must distinguish unsupported partitioning from a real one-XCP mode when that matters.
- Function-pointer contracts rely on ASIC code validating mode and resource compatibility.

## Test/Build Signals
Build coverage comes from consumers compiling against the callback signatures and structure members. Runtime signals include successful partition-mode query/switch, correct per-XCP scheduler lists, sysfs partition visibility, and suspend/resume working for partitioned IP masks.
