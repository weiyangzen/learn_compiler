# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v3_0.c

## Purpose
This file implements AMDGPU VCE 3.x encode support for multiple exported minor versions. It supports harvested VCE instances, two physical hardware instances, up to three rings, physical or VM ring modes, staged soft reset, clockgating state reporting, and per-instance register selection through `GRBM_GFX_INDEX`.

## Important APIs and Data Structures
- `vce_v3_0_ip_block`, `vce_v3_1_ip_block`, and `vce_v3_4_ip_block` export VCE 3.0, 3.1, and 3.4 descriptors sharing `vce_v3_0_ip_funcs`.
- `vce_v3_0_ip_funcs` includes lifecycle, idle/wait, staged soft-reset, clock/power, and clockgating-state callbacks.
- `vce_v3_0_ring_phys_funcs` uses common VCE physical IB emission; `vce_v3_0_ring_vm_funcs` adds VM IB emission, VM flush, pipeline sync, and CS patching through `amdgpu_vce_ring_parse_cs_vm`.
- `vce_v3_0_get_harvest_config()` derives disabled VCE instances from ASIC-specific fuse paths.
- `GET_VCE_INSTANCE(i)` and `adev->grbm_idx_mutex` protect instance-specific register access.

## Control Flow
`early_init` reads harvest configuration, disables the block if both VCE instances are harvested, runs common VCE early init, sets a default of three rings, and installs ring/IRQ functions. `sw_init` registers the VISLANDS VCE trap interrupt, allocates VCE firmware memory sized for two instance data regions, downgrades to two rings when firmware is older than `FW_52_8_3`, resumes VCE memory, and initializes each ring.

`vce_v3_0_start` locks `grbm_idx_mutex`, iterates the two possible VCE hardware instances, skips harvested ones, selects the instance with `mmGRBM_GFX_INDEX`, programs ring buffers when appropriate, programs memory-controller windows through `vce_v3_0_mc_resume`, marks the job busy bit, enables the VCPU clock with Stoney-specific handling, releases ECPU reset, waits for firmware loaded status, and clears busy. `stop` selects each active instance, disables the VCPU clock, asserts ECPU reset, and clears status.

Ring pointer access also selects the active hardware instance before reading or writing ring registers, then restores the default GRBM index. VM ring emission writes `VCE_CMD_IB_VM`, VMID, GPU address, and length. VM flush emits PTB update, TLB flush, and end commands. Soft reset checks VCE_STATUS busy bits on both instances, records SRBM reset bits, suspends before reset, toggles SRBM reset, then resumes afterward. IRQ processing acknowledges trap status and processes fences for ring indices 0, 1, or 2.

## Dependencies
The file depends on AMDGPU core/common VCE headers, VI-era register definitions, VCE 3.0 registers, OSS 3.0, GFX 8.0, SMU 7.1.2, VISLANDS interrupt source IDs, SMC fuse/status reads, ring/fence helpers, DPM/ASIC clock helpers, and GRBM instance selection.

## Integration Points
AMDGPU ASIC initialization can choose any exported VCE 3.x descriptor. Common VCE code supplies firmware handling, parser/test helpers, suspend/resume, and ring begin/end use. Interrupt source `VISLANDS30_IV_SRCID_VCE_TRAP` is registered with `adev->vce.irq`. PM and reset frameworks call the staged soft-reset and clock/power callbacks.

## Risks
- Instance selection through `mmGRBM_GFX_INDEX` must always be protected and restored; mistakes can misdirect later register access.
- Harvest configuration varies by ASIC and fuse source; wrong detection can touch absent VCE hardware or disable usable hardware.
- Firmware versions below 52.8.3 disable the third ring, so code must respect runtime `adev->vce.num_rings`.
- Soft-reset busy detection intentionally uses VCE_STATUS bits instead of SRBM busy, and it resets both VCE bits when either instance reports busy.
- Clockgating uses hard-coded masks and per-instance loops; changes risk regressions on harvested configurations.
- VM and physical ring function tables differ in emitted frame sizes and parser behavior.

## Test and Build Signals
Success logs include `"VCE enabled in VM mode"` or `"VCE enabled in physical mode"` and `"VCE initialized successfully."`. Failure signals include full harvest `-ENOENT`, firmware loaded timeouts, ring test failures, idle wait timeouts, soft-reset logs for `SRBM_SOFT_RESET`, and unhandled interrupt source data. Build signals require VCE 3.0, OSS 3.0, GFX 8.0, and SMU register headers plus compatible common VCE APIs.
