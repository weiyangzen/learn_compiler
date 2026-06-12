# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.c

## Purpose

This file implements the AMDGPU VPE 6.1 hardware interface. It installs VPE function pointers, loads firmware or delegates firmware loading to PSP, programs VPE queues/rings, handles VPE trap interrupts, configures DPM and collaborate mode, and abstracts register offsets across VPE instances and minor IP revisions.

## Important APIs/Data Structures

- `vpe_v6_1_set_funcs()` is the exported setup function. It assigns `vpe->funcs` and `vpe->trap_irq.funcs`.
- `vpe_v6_1_funcs` provides the VPE operation table: register-offset lookup, register mapping, IRQ init, microcode init/load, ring init/start/stop/fini.
- `vpe_v6_1_trap_irq_funcs` connects AMDGPU IRQ state setting and interrupt processing to VPE trap events.
- `vpe_v6_1_load_microcode()` handles PSP-assisted SRAM update or direct two-thread microcode loading from the VPE firmware header.
- `vpe_v6_1_ring_start()` programs queue ring buffer size, pointers, writeback address, base address, doorbells, NBIO doorbell range, and IB enable bits for every VPE instance.
- `vpe_v_6_1_ring_stop()` requests queue reset and waits for reset completion, using alternate register offsets for IP version 6.1.1.
- Version-specific register aliases such as `regVPEC_CNTL_6_1_1`, `regVPEC_QUEUE_RESET_REQ_6_1_1`, and `regVPEC_PUB_DUMMY2_6_1_1` handle layout differences.

## Control Flow

- Initialization calls `vpe_v6_1_set_funcs()`, then generic VPE code can call into `vpe_v6_1_irq_init()`, `amdgpu_vpe_init_microcode()`, `vpe_v6_1_load_microcode()`, and ring setup through the function table.
- Firmware loading first disables `UMSCH_INT_ENABLE`, enables collaborate mode if configured, and attempts DPM configuration. If firmware loading is PSP-based, it prepares a command buffer update for `regVPEC_F32_CNTL` and calls `amdgpu_vpe_psp_update_sram()`.
- Direct firmware loading reads command-thread and control-thread offsets/sizes from `vpe_firmware_header_v1_0`, halts VPE, writes thread 0 and thread 1 microcode through `regVPEC_UCODE_ADDR/DATA` for each instance, then unhalts VPE.
- Ring start initializes queue 0 registers for all instances, enables doorbells and read-pointer writeback, enables the ring buffer and IB processing, then runs `amdgpu_ring_test_helper()`.
- Trap IRQ processing logs the trap and, for VPE client interrupts, calls `amdgpu_fence_process()` on the VPE ring so completed fences wake waiters.

## Dependencies

- AMDGPU core ring, IRQ, firmware, PSP, and VPE helpers from `amdgpu.h`, `amdgpu_ucode.h`, and `amdgpu_vpe.h`.
- VPE 6.1 register offset/mask headers and VPE interrupt source IDs.
- SOC/IP helper macros such as `amdgpu_ip_version()`, `IP_VERSION()`, `SOC15_WAIT_ON_RREG`, `RREG32`, `WREG32`, and `REG_SET_FIELD`.
- Firmware blobs declared with `MODULE_FIRMWARE`: `amdgpu/vpe_6_1_0.bin`, `amdgpu/vpe_6_1_1.bin`, and `amdgpu/vpe_6_1_3.bin`.

## Integration Points

- The file is plugged into `struct amdgpu_vpe`, letting common VPE code call generation-specific callbacks.
- Doorbell programming integrates with `adev->nbio.funcs->vpe_doorbell_range()` and the common ring doorbell index.
- Fence completion integrates VPE trap interrupts with AMDGPU scheduler/fence infrastructure.
- PSP firmware loading mode uses `adev->vpe.cmdbuf_cpu_addr` and `amdgpu_vpe_psp_update_sram()`.
- DPM integration is through `amdgpu_vpe_configure_dpm()` and the VPE register fields populated by `vpe_v6_1_set_regs()`.

## Risks

- Minor IP version register differences are handled by explicit conditionals. Missing a 6.1.1-special register path can write the wrong register.
- Firmware offsets and sizes are trusted from the firmware header; incompatible firmware can break direct microcode loading.
- Multi-instance collaborate mode assumes instance 0 as master and instance 1 as slave. Incorrect instance counts or topology assumptions can misconfigure collaboration.
- Ring pointer programming uses hardware-specific ordering around `MINOR_PTR_UPDATE`; changing that sequence can corrupt queue state.
- Trap processing currently only handles VPE client interrupts. Unexpected client IDs are ignored after debug logging.

## Test/Build Signals

- Build signal: the file must compile with VPE 6.1 register headers and firmware declarations available.
- Firmware signal: probe should request the appropriate VPE firmware blob or use PSP SRAM update successfully.
- Runtime signal: `amdgpu_ring_test_helper()` passing after `vpe_v6_1_ring_start()` is the primary local sanity check.
- Interrupt signal: VPE trap interrupts should result in `amdgpu_fence_process()` and fence completion on submitted VPE work.
