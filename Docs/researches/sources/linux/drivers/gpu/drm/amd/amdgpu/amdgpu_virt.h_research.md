# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_virt.h

## Purpose
`amdgpu_virt.h` declares AMDGPU virtualization state, SR-IOV capability flags, PF/VF shared-message layouts, indirect register access flags, RAS telemetry state, critical-region metadata, convenience macros, and the virtualization public API.

## Important APIs/Data Structures
- Capability flags identify SR-IOV-ready VBIOS, IOV enablement, VF mode, passthrough, runtime state, and VF MMIO protection.
- RLCG/VFI constants define indirect register access commands and error/status bits.
- `struct amdgpu_mm_table`, `struct amdgpu_vf_error_buffer`, and `struct amdgpu_virt_fw_reserve` hold virtualization memory, VF error, and PF2VF/VF2PF pointers.
- `struct amdgpu_virt_ops` abstracts host/PF operations: full GPU request/release, init data, reset, mailbox transmit, RAS poison, RAS telemetry, bad pages, critical-region checks, and remote RAS commands.
- Legacy and v2 GIM/SR-IOV PF2VF/VF2PF structs describe shared VRAM exchange payloads.
- `struct amdgpu_virt` stores caps, IRQs, work items, ops, VF errors, shared-region pointers, feature flags, dynamic critical-region table, VF2PF scheduling, media bandwidth limits, RLCG lock, RAS caps/telemetry/cache, and XGMI migration state.
- Macros such as `amdgpu_sriov_vf`, `amdgpu_sriov_runtime`, `amdgpu_sriov_reg_indirect_gc`, and `amdgpu_sriov_ras_telemetry_en` provide common state predicates.
- Public prototypes cover init, full access, data exchange, critical region, debugfs access, codec updates, register access, firmware-load filtering, reset hooks, RAS, bad pages, and remote RAS.

## Control Flow
The header models virtualization as a capability bitset plus an ops table. Callers inspect macros to choose VF/runtime/full-access behavior, then call `amdgpu_virt.c` APIs for handshakes, register access, data exchange, and RAS. Shared-message structs provide the ABI that the implementation reads from reserved VRAM or BIOS.

## Dependencies
It includes `amdgv_sriovmsg.h` and uses AMDGPU device, BO, IRQ, work, mutex, spinlock, RAS, CPER, DRM, and video codec types declared in the wider driver. It also uses the generic capability helper from `amdgpu_utils.h` to declare `amdgpu_virt_caps`.

## Integration Points
The `struct amdgpu_virt` member is embedded in `struct amdgpu_device`. Macros and APIs are used across IP blocks to decide whether to skip direct MMIO, use indirect register access, update media caps, query RAS state, or coordinate reset with the host. VF error reporting in `amdgpu_vf_error.c` stores into this struct.

## Risks
Macros directly inspect bitfields and can be misused before PF2VF data is initialized. Shared ABI structs must remain aligned and version-compatible with host firmware/GIM. `struct amdgpu_virt` aggregates many subsystems, so initialization order matters for work items, locks, ops, critical-region offsets, and RAS telemetry pointers.

## Test/Build Signals
Build signals include consumers of macros and API prototypes across AMDGPU. Runtime validation includes SR-IOV VF detection, full-access transitions, indirect register access, data exchange updates, virtual display setup, codec-limit propagation, RAS telemetry availability, CPER dump retrieval, and clean cancellation of VF2PF work during reset/fini.
