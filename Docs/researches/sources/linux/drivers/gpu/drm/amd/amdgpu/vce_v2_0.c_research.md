# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v2_0.c

## Purpose
This file implements AMDGPU VCE 2.0 encode support. It manages two rings, firmware memory/cache programming, hardware start/stop, interrupt-to-fence dispatch, soft reset, and generation-specific clock/power gating.

## Important APIs and Data Structures
- `vce_v2_0_ip_block` exports the VCE 2.0 descriptor.
- `vce_v2_0_ip_funcs` provides lifecycle, idle/wait, soft reset, clockgating, and powergating callbacks.
- `vce_v2_0_ring_funcs` uses common VCE parser/IB/fence/test helpers for two rings.
- Firmware memory constants define 256 KiB firmware, 64 KiB stack, and per-handle data region.
- Clock gating helpers include `vce_v2_0_init_cg`, `vce_v2_0_disable_cg`, `vce_v2_0_set_sw_cg`, `vce_v2_0_set_dyn_cg`, and `vce_v2_0_enable_mgcg`.

## Control Flow
`early_init` runs common VCE early setup, selects two rings, and installs ring/IRQ functions. `sw_init` registers legacy IRQ source 167, allocates/resumes VCE firmware memory through common helpers, and initializes `vce0` and `vce1` rings with priorities from `amdgpu_vce_get_ring_prio`. `hw_init` sets VCE clocks, enables dynamic MGCG, tests both rings, and logs success.

`vce_v2_0_start` marks VCE busy, initializes/overrides clock gating, programs LMI/cache windows and the 40-bit VCPU cache BAR, writes both ring buffers, enables the VCPU clock, toggles ECPU reset, waits for firmware loaded status, and clears the busy flag. `stop` checks LMI and IP idle, stalls UMC, waits for LMI stall status, disables VCPU clock, asserts reset, and clears status. `soft_reset` toggles SRBM VCE reset then restarts the block.

Interrupt state writes the trap enable bit in `mmVCE_SYS_INT_EN`. Interrupt processing uses `entry->src_data[0]` to select ring 0 or ring 1 and processes its fences. Clockgating state selects software clock gating when entering gate state and dynamic gating for init-time enablement. Powergating stop/start delegates actual power gating to DPM/SMC as noted in comments.

## Dependencies
Dependencies include AMDGPU core, common VCE helpers, CIK register definitions, VCE 2.0 registers, SMU 7.0.1, OSS 2.0, DPM/ASIC clock helpers, ring/fence helpers, and MMIO field macros.

## Integration Points
ASIC initialization references `vce_v2_0_ip_block`. Common VCE code supplies firmware allocation, parser/test helpers, suspend/resume, and ring begin/end use. The IRQ subsystem routes source 167 to `adev->vce.irq`. PM code coordinates DPM-controlled power gating.

## Risks
- `hw_fini` only cancels idle work and does not call `vce_v2_0_stop`; shutdown relies on other paths such as suspend/powergating.
- `stop` logs and returns success when LMI or idle checks fail, which can hide incomplete shutdown.
- Clockgating has both software and dynamic modes with many hard-coded masks.
- Actual power gating is outside this block, so start/stop must stay compatible with SMC/DPM state.
- Interrupt dispatch assumes only two valid ring indices in `src_data[0]`.

## Test and Build Signals
Success is `"VCE initialized successfully."` after both ring tests pass. Failure signals include firmware loaded timeout, ring test failure, soft-reset/start failure, and unhandled interrupt logs. Build signals require VCE 2.0/SMU/OSS register headers and common VCE helpers.
