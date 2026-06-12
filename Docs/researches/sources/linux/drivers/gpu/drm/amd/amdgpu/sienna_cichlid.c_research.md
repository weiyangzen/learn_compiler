# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sienna_cichlid.c

## Purpose
`sienna_cichlid.c` implements a reset-control handler for Sienna Cichlid-class GPUs using AMDGPU mode2 reset. It coordinates GFX/SDMA suspend, optional GFXHUB save/halt, DPM reset, IP restore, RAS/IRQ resume, and post-reset IB tests.

## Important APIs/data structures
- Exports `sienna_cichlid_reset_init(struct amdgpu_device *adev)` and `sienna_cichlid_reset_fini`.
- Defines one `amdgpu_reset_handler`, `sienna_cichlid_mode2_handler`, for `AMD_RESET_METHOD_MODE2`.
- Allocates and installs `struct amdgpu_reset_control` at `adev->reset_cntl`.
- Uses `sienna_cichlid_rst_handlers` as the reset handler table.

## Control flow
Reset selection returns an explicitly requested handler or mode2 when `amdgpu_reset_method` is mode2. Prepare un-gates PG/CG, saves and halts GFXHUB for non-SRIOV VF, and suspends GFX and SDMA IP blocks in reverse order. Perform clears PCI bus mastering and calls `amdgpu_dpm_mode2_reset`. Restore starts PSP RLC autoload, restores and re-enables GFXHUB GART, resumes IH first, resumes GFX/SDMA, runs late init, gates PG/CG, registers the GPU instance, resumes RAS and IRQ reset helpers, restores default init level, and runs IB ring tests.

## Dependencies
The file depends on AMDGPU reset, DPM, job/ring, RAS, PSP, XGMI, KFD, PCI, and GFXHUB interfaces. It relies on `amdgpu_ip_block_suspend/resume`, `psp_rlc_autoload_start`, and `amdgpu_ib_ring_tests`.

## Integration points
The reset control plugs into AMDGPU reset orchestration through `adev->reset_cntl`. GFXHUB callbacks and PSP autoload bridge firmware/hardware restoration. RAS and IRQ resume helpers reconnect error handling and interrupt state after reset.

## Risks
Only mode2 is registered, so other reset methods fall through unless handled elsewhere. Restore ordering is critical: IH is resumed before GFX/SDMA to receive interrupts. SRIOV VF paths skip hardware-context preparation. Failures are collapsed to `-EAGAIN` at restore, which can hide the exact failing stage from callers unless logs are inspected.

## Test/build signals
Build requires the reset-control and PSP/GFXHUB APIs. Runtime signals include mode2 reset logs, successful RLC autoload, GART re-enable, resumed IP blocks, successful late init, RAS/IRQ resume, and passing `amdgpu_ib_ring_tests`.
