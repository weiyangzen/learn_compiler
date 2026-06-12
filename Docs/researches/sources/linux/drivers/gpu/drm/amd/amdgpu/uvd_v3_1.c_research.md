# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v3_1.c

## Purpose
This file implements the AMDGPU UVD 3.1 video decode IP block. It supplies the `uvd_v3_1_ip_block` descriptor, hardware lifecycle callbacks, ring operations, interrupt processing, firmware validation, memory-controller setup, and clock/power transition helpers for a single UVD instance.

## Important APIs and Data Structures
- `uvd_v3_1_ip_block` is the exported `amdgpu_ip_block_version` for `AMD_IP_BLOCK_TYPE_UVD`, version 3.1.
- `uvd_v3_1_ip_funcs` wires the block into the AMDGPU IP lifecycle: early/software/hardware init and fini, suspend/resume, idle wait, soft reset, and gating hooks.
- `uvd_v3_1_ring_funcs` defines the decode ring contract: register-backed read/write pointers, UVD CS parsing, IB emission, fence/trap emission, ring testing, NOP insertion, and UVD begin/end use callbacks.
- `uvd_v3_1_irq_funcs` maps UVD trap interrupts to fence processing on `adev->uvd.inst->ring`.
- Firmware and memory layout use `AMDGPU_UVD_FIRMWARE_OFFSET`, `AMDGPU_UVD_FIRMWARE_SIZE(adev)`, `AMDGPU_UVD_HEAP_SIZE`, `AMDGPU_UVD_STACK_SIZE`, and `AMDGPU_UVD_SESSION_SIZE * adev->uvd.max_handles`.

## Control Flow
`early_init` sets `adev->uvd.num_uvd_inst = 1`, installs ring functions, and installs IRQ callbacks. `sw_init` registers legacy interrupt source 124, calls common UVD software init, initializes the single `"uvd"` ring, resumes the UVD firmware buffer, and extracts `adev->uvd.keyselect` from firmware contents. `hw_init` programs memory-controller state, enables MGCG, powers/clocks UVD through DPM or direct clock calls, validates firmware through `uvd_v3_1_fw_validate`, starts the block, runs the ring test, and configures semaphore timeout registers through ring packets.

Startup is register-sequenced in `uvd_v3_1_start`: mark UVD busy, configure dynamic clock mode, clear SRBM soft reset, enable VCPU clock, disable interrupts while programming, configure LMI/MPC/cache state, bring LMI/UMC/VCPU out of reset, poll for VCPU readiness, enable interrupts, and program RBC ring base/size/read/write pointers. Stop reverses that by forcing the RBC idle, waiting for UVD and LMI status, stalling UMC, disabling VCPU clock, resetting UVD subblocks, clearing status, and disabling dynamic clock mode.

Ring submissions write PACKET0 commands to UVD registers. IB emission programs `mmUVD_RBC_IB_BASE` and `mmUVD_RBC_IB_SIZE`; fence emission writes the context id, fence address pieces, and trap command. The ring test writes `mmUVD_CONTEXT_ID` and polls until the expected marker appears. Suspend cancels idle work, disables UVD DPM/clocks or applies gate states, finishes hardware, and suspends common UVD state. Resume restores common UVD state then reruns hardware init.

## Dependencies
The file depends on Linux firmware headers, AMDGPU core structures, common UVD helpers from `amdgpu_uvd.h`, Southern Islands register definitions (`sid.h`), UVD 3.1 register offsets/masks, OSS 1.0 registers, DPM/ASIC clock helpers, ring helpers, fence processing, and MMIO macros such as `RREG32`, `WREG32`, `WREG32_P`, `RREG32_UVD_CTX`, and `WREG32_UVD_CTX`.

## Integration Points
The exported IP block is selected by ASIC initialization code outside this file. The common UVD layer provides firmware allocation, suspend/resume, CS parsing, IB tests, and begin/end-use power management. The AMDGPU IRQ subsystem routes legacy UVD trap source 124 to `uvd_v3_1_process_interrupt`. The ring scheduler uses `uvd_v3_1_ring_funcs` for command submission and fence completion.

## Risks
- Firmware validation is sensitive to `adev->uvd.keyselect`; incorrect firmware parsing or repeated validation can prevent hardware startup.
- Register sequencing and delays around VCPU reset/readiness are brittle; missed waits can surface as ring test failures or timeouts.
- The ring only supports non-64-bit user fences and writes only limited upper address bits in fence emission.
- `set_interrupt_state`, clockgating, and powergating callbacks are stubs, so actual gating behavior is split across start/stop, suspend, DPM, and common UVD helpers.
- Big-endian swapping is compile-time conditional and should be preserved when touching LMI/MP programming.

## Test and Build Signals
Runtime success is signaled by firmware validation returning zero, `amdgpu_ring_test_helper()` passing, semaphore register programming committing, and `"UVD initialized successfully."` in logs. Failure signals include `-ETIMEDOUT`, `-EINVAL`, `"UVD Firmware validate fail"`, `"UVD not responding"`, and `"UVD ring test failed"`. Build coverage requires the referenced UVD/OSS/SI register headers and common AMDGPU UVD helpers to remain in sync with the callback signatures.
