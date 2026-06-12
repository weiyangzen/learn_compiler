# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v5_0.c

## Purpose
This file implements UVD 5.0 video decode support for AMDGPU. It manages one decode ring, UVD firmware memory mapping, hardware boot/stop sequencing, interrupt-to-fence handling, and more complete clock/power gating state reporting than earlier UVD versions.

## Important APIs and Data Structures
- `uvd_v5_0_ip_block` exports the IP block descriptor for `AMD_IP_BLOCK_TYPE_UVD`, version 5.0.
- `uvd_v5_0_ip_funcs` provides lifecycle callbacks and `get_clockgating_state`.
- `uvd_v5_0_ring_funcs` defines a single UVD ring with 64-bit IB base programming through `mmUVD_LMI_RBC_IB_64BIT_BAR_LOW/HIGH`.
- `uvd_v5_0_irq_funcs` handles UVD trap interrupts and fence processing.
- Clock gating helpers manipulate `mmUVD_CGC_GATE`, `mmUVD_SUVD_CGC_GATE`, `mmUVD_CGC_CTRL`, and `mmUVD_SUVD_CGC_CTRL`.

## Control Flow
`early_init` selects one UVD instance and installs callbacks. `sw_init` registers `VISLANDS30_IV_SRCID_UVD_SYSTEM_MESSAGE`, calls common UVD setup, initializes the `"uvd"` ring, and resumes UVD buffers. `hw_init` sets UVD clocks, ungates clocking, enables MGCG, runs a ring test, and emits semaphore timeout setup packets. `hw_fini`, suspend, and resume follow the common AMDGPU IP pattern with idle-work cancellation and common UVD suspend/resume.

`uvd_v5_0_start` disables dynamic power gating, programs the 64-bit VCPU cache BAR, resets UVD subblocks, configures LMI/MPC, enables the VCPU clock, boots the VCPU, polls for readiness, enables master interrupts, and programs RBC ring control/base/wptr registers. `uvd_v5_0_stop` idles RBC, stalls UMC, resets VCPU, disables its clock, unstalls UMC, and clears status.

Ring submission uses `uvd_v5_0_ring_emit_ib` to program 64-bit IB addresses and size. Fences and ring tests follow the earlier UVD pattern. Clockgating transitions wait for idle before enabling gate masks, then program software clock-gating mode. Powergating state stops or restarts the block, while comments note actual power gating is handled by DPM/SMC code.

## Dependencies
Dependencies include AMDGPU core and common UVD helpers, VI-era register headers (`vid.h`, `vi.h`), UVD 5.0 offsets/masks, OSS 2.0, BIF 5.0, SMU 7.1.2, VISLANDS interrupt source IDs, ring/fence helpers, DPM/ASIC clock helpers, and SMC power status reads.

## Integration Points
The exported IP block is used by ASIC initialization. The common UVD layer supplies firmware buffer management, UVD CS parsing, IB test helpers, and begin/end-use hooks. The IRQ system maps the VISLANDS UVD system message source to the block IRQ. PM code coordinates actual DPM/powergate operations.

## Risks
- Interrupt enable/disable callback is a TODO stub despite direct register interrupt enabling in startup.
- Clockgating state reads refuse to report when UVD is powergated, so callers must tolerate missing flags.
- Stop/start sequencing assumes status bits and UMC stalls respond within fixed delays.
- The disabled `uvd_v5_0_set_hw_clock_gating` block shows unresolved hardware-gating behavior.
- Actual power gating is split with SMC/DPM, so refactors must preserve that boundary.

## Test and Build Signals
Positive runtime signals are successful ring initialization, ring test completion, and `"UVD initialized successfully."`. Negative signals include timeout from ring/context writes, `"UVD not responding"` reset retries, ring allocation failures, and clockgating `-EBUSY`. Build signals include matching VISLANDS interrupt IDs and UVD 5.0 register definitions.
