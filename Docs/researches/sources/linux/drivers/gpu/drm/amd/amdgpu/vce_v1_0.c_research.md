# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v1_0.c

## Purpose
This file implements AMDGPU VCE 1.0 video encode support. It manages two VCE rings, VCE1 firmware signature loading and validation, low-32-bit VCPU BO placement through GART mapping, hardware start/stop, interrupt handling, clock/power transitions, and IP block registration.

## Important APIs and Data Structures
- `vce_v1_0_ip_block` exports VCE version 1.0.
- `vce_v1_0_ip_funcs` wires lifecycle, idle/wait, clockgating, and powergating callbacks.
- `vce_v1_0_ring_funcs` uses common VCE parser, IB, fence, ring test, IB test, and begin/end-use helpers for two rings.
- `struct vce_v1_0_fw_signature` describes firmware signature records containing chip IDs, keyselect, nonce, and signature values.
- `adev->vce.gart_node`, `adev->vce.gpu_addr`, and `adev->vce.vcpu_bo` are used to satisfy the VCE1 low-address requirement.

## Control Flow
`early_init` calls common VCE early init, sets `adev->vce.num_rings = 2`, and installs ring/IRQ functions. `sw_init` registers legacy IRQ source 167, initializes common VCE memory sized for firmware/stack/data, resumes the VCE BO, loads the matching firmware signature for Tahiti/Verde/Pitcairn, ensures the VCPU BO is mapped below 4 GiB through GART, and initializes two rings named `vce0` and `vce1`.

`vce_v1_0_load_fw_signature` finds the firmware signature entry for the current ASIC, copies nonce/signature and firmware payload into the VCPU BO, and stores `adev->vce.keyselect`. `vce_v1_0_mc_resume` programs LMI/cache registers and calls `vce_v1_0_wait_for_fw_validation`, which writes the keyselect and polls validation status bits. `vce_v1_0_start` programs ring buffers, enables VCPU clock, toggles ECPU/FME reset, waits for firmware loaded status, and clears status. `stop` waits for LMI and idle status, stalls UMC, disables VCPU clock, asserts reset, and clears status.

IRQ processing enables/disables `VCE_SYS_INT_TRAP_INTERRUPT_EN` and dispatches `entry->src_data[0]` 0 or 1 to the matching VCE ring fence. Suspend disables DPM/clocks or applies gate states, finalizes hardware, and suspends common VCE state. Resume reloads signature/address mapping and reruns hardware init.

## Dependencies
Dependencies include AMDGPU core, common VCE helpers, GART/GTT manager APIs, Southern Islands registers (`sid.h`), VCE 1.0 and OSS 1.0 registers, firmware common headers, DPM/ASIC clock helpers, ring/fence helpers, and memory mapping helpers such as `amdgpu_gart_map_vram_range`.

## Integration Points
The exported IP block is consumed by ASIC initialization. Common VCE code owns shared firmware BO allocation, parser/test helpers, suspend/resume, and ring begin/end power management. The GART manager provides the low-address workaround. The IRQ subsystem routes legacy source 167 to `adev->vce.irq`.

## Risks
- VCE1 firmware validation is signature/keyselect dependent and explicitly should not be repeated after keyselect is set.
- Only a small set of ASIC types are accepted for signature lookup; unsupported ASICs fail `sw_init`.
- The low-32-bit VCPU BO mapping can fail if GART placement cannot satisfy the address limit.
- Idle detection notes SRBM VCE busy can be misleading, so shutdown warnings need careful interpretation.
- Ring interrupt dispatch trusts `src_data[0]` to be 0 or 1.

## Test and Build Signals
Success is indicated by VCE ring tests passing and `"VCE initialized successfully."`. Failure signals include missing firmware signature/chip ID, validation timeout/failure/busy timeout, low-address mapping `-EINVAL`, firmware loaded timeout, and unhandled interrupts. Build signals include availability of GART manager APIs and VCE 1.0 register definitions.
