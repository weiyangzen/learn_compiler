# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_virt.c

## Purpose
`amdgpu_virt.c` implements AMDGPU virtualization support for SR-IOV and passthrough. It detects VF mode, sets virtualization ops, manages full-GPU access handshakes, exchanges PF2VF/VF2PF data, initializes dynamic critical regions, handles indirect register access, integrates RAS telemetry/CPER/bad-page flows, and updates virtualized media limits.

## Important APIs/Data Structures
- Full access/reset APIs: `amdgpu_virt_request_full_gpu`, `amdgpu_virt_release_full_gpu`, `amdgpu_virt_reset_gpu`, `amdgpu_virt_ready_to_reset`, and `amdgpu_virt_wait_reset`.
- Data exchange APIs: `amdgpu_virt_init_data_exchange`, `amdgpu_virt_exchange_data`, `amdgpu_virt_fini_data_exchange`, plus internal PF2VF read and VF2PF write helpers.
- Dynamic critical region APIs: `amdgpu_virt_init_critical_region` validates the init-data header and reserves VRAM; `amdgpu_virt_get_dynamic_data_info` copies dynamic table contents.
- Register access APIs: `amdgpu_virt_get_rlcg_reg_access_flag`, `amdgpu_virt_rlcg_reg_rw`, `amdgpu_sriov_wreg`, and `amdgpu_sriov_rreg`.
- RAS APIs: `amdgpu_virt_get_ras_capability`, `amdgpu_virt_req_ras_err_count`, `amdgpu_virt_req_ras_cper_dump`, `amdgpu_virt_ras_telemetry_post_reset`, `amdgpu_virt_request_bad_pages`, `amdgpu_virt_check_vf_critical_region`, and `amdgpu_virt_send_remote_ras_cmd`.
- Initialization helpers detect ASIC SR-IOV state, assign VI/SOC15/NV ops, initialize rate limits and locks, and set default virtual display/power settings.

## Control Flow
Initialization reads an IOV function identifier register, marks VF/IOV/passthrough caps, selects virtualization ops by ASIC family, optionally requests init data from the host, and initializes RAS controls. Critical-region initialization validates the dynamic header signature/checksum and records table offsets for IP discovery, VBIOS, RAS telemetry, data exchange, and bad pages. Data exchange maps PF2VF/VF2PF structures from reserved firmware/driver VRAM or BIOS, validates checksums, reads feature flags and media limits, writes driver/firmware usage data back to VF2PF, and schedules periodic updates. Register accesses choose direct, KIQ, or RLCG/VFI indirect paths depending on runtime state and host-advertised flags.

## Dependencies
This file depends on DRM driver types, hypervisor detection, Xen checks, AMDGPU core, RAS, reset, DPM, VI/SOC15/NV virtualization ops, SR-IOV message structures, BO/VRAM managers, PSP/firmware state, CPER ring handling, delayed work, ratelimit state, spinlocks, mutexes, and hardware register macros.

## Integration Points
`adev->virt` is the central integration point. The file drives host mailbox operations through `amdgpu_virt_ops`, reserves critical VRAM via TTM, updates codec capability arrays used by userspace-visible media info, routes RAS poison and telemetry to common RAS code, controls debugfs access mode, influences firmware autoload decisions, and wraps SR-IOV register reads/writes used by other IP blocks.

## Risks
PF2VF/VF2PF data is firmware/host ABI-sensitive; bad size, version, checksum, or table offsets can corrupt feature detection. The delayed VF2PF worker can trigger reset scheduling after repeated failures, so retry thresholds and runtime-state checks matter. Indirect register access must serialize through `rlcg_reg_lock` and handle timeout/error bits correctly. Dynamic critical-region validation must prevent out-of-bounds VRAM reads. RAS telemetry is ratelimited to avoid host self-DOS, which means stale cached counts are possible during reset or rate limiting.

## Test/Build Signals
Build signals include SR-IOV message structure compatibility, ops signatures, RAS APIs, register macros, and firmware ucode IDs. Runtime signals include VF capability detection, host init-data logs, valid PF2VF checksum handling, scheduled VF2PF updates, correct virtual media caps, successful RLCG/VFI register access, reset pre/post hooks, RAS count/CPER retrieval, bad-page reservation, and dynamic critical-region syslogs.
