# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_2.c

## Purpose
This file implements the AMDGPU JPEG v5.0.2 IP block. It is structurally close to v5.0.1 but omits the active RAS binding and SR-IOV MMSCH start path, forces decode rings to MMIO write-pointer mode, and retains per-queue reset plus register dump support.

## Important APIs/data structures
The exported descriptor is `jpeg_v5_0_2_ip_block`. The IP hooks are collected in `jpeg_v5_0_2_ip_funcs`, and decode rings use `jpeg_v5_0_2_dec_ring_vm_funcs`. The implementation defines a 10-entry `amdgpu_ih_srcid_jpeg` decode interrupt source table and `jpeg_reg_list_5_0_2` for JPEG register dumping. A disabled `#if 0` ACA bank parser section documents a likely future or copied RAS integration contract but is not compiled.

## Control flow
`early_init` validates JPEG instance count, sets the ring count to `AMDGPU_MAX_JPEG_RINGS`, and installs ring/IRQ functions. `sw_init` registers decode trap interrupts, runs common JPEG init and resume, then initializes each ring with `use_doorbell = false`, VM hub, doorbell index metadata, ring name, ring buffer, and pitch register mappings. `hw_init` checks RRMT, disables JPEG tile anti-hang per instance, optionally programs NBIO and VCN doorbell registers if a ring requests doorbells, then tests all rings. Powergating gates through `jpeg_v5_0_2_stop` and ungates through `jpeg_v5_0_2_start`, which programs instance and JRBC ring registers.

## Dependencies
Dependencies include AMDGPU core/JPEG helpers, PM hooks, SOC15 accessors, v4.0.3 JPEG emit helpers, VCN 5.0 offset/mask headers, IRQ source IDs, and the local v5.0.2 header for missing JRBC/JMI constants.

## Integration points
The file integrates with `adev->jpeg` ring arrays, common JPEG firmware memory management, IRQ registration and fence processing, register dump infrastructure, sysfs reset masks, and reset helper functions. It maps source IDs `VCN_5_0__SRCID__JPEG_DECODE` through `JPEG9_DECODE` to `ring_dec[0]` through `ring_dec[9]`. Per-ring reset stalls the JPEG core, waits for JMI clean status, asserts `regJPEG_CORE_RST_CTRL`, reinitializes JRBC, and completes through AMDGPU ring reset helpers.

## Risks
Doorbells are disabled in `sw_init`, but doorbell indices and conditional doorbell programming remain, so future changes must keep the mode intentional. Like v5.0.1, `is_idle` starts from `false`, which makes a true idle result suspicious. The `hw_fini` indentation contains an extra tab before the powergating block but the behavior is still an unconditional non-SR-IOV gate attempt. The disabled ACA code may drift from actual firmware error-code contracts if later reenabled.

## Test/build signals
Build signals are successful compilation against VCN 5.0 headers and the local header. Runtime signals include successful ring init for every instance/ring, `amdgpu_ring_test_helper` passing with MMIO write-pointer mode, interrupt-driven fence completion on all JPEG source IDs, register dump creation, and successful sysfs reset mask initialization.
