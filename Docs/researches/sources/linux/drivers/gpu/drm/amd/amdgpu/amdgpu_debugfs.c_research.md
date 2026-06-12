# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_debugfs.c

## Purpose

This file creates AMDGPU debugfs interfaces for register access, wave/GPR inspection, sensor reads, GFXOFF control/status, IB tests, forced memory eviction, benchmarking, VM/page-table information, user queue MQD information, IB preemption testing, firmware/debug subsystem hooks, and device blobs. It is a diagnostic and bring-up surface, compiled only when `CONFIG_DEBUG_FS` is enabled.

## Important APIs and Data Structures

- `amdgpu_debugfs_init()` creates device-level debugfs nodes and delegates to many subsystem debugfs initializers.
- `amdgpu_debugfs_regs_init()` creates register and diagnostic binary files such as `amdgpu_regs`, `amdgpu_regs2`, `amdgpu_gprwave`, `amdgpu_regs_pcie`, `amdgpu_sensors`, `amdgpu_wave`, and GFXOFF files.
- `amdgpu_debugfs_process_reg_op()` implements the original MMIO register read/write file with encoded seek bits for GRBM/SRBM banking and power-gating lock.
- `amdgpu_debugfs_regs2_*()` implements an ioctl-configured register access path with explicit GRBM/SRBM/XCC state.
- Wave/GPR readers call GFX function pointers such as `read_wave_data`, `read_wave_vgprs`, and `read_wave_sgprs`.
- `amdgpu_debugfs_ib_preempt()` exercises ring IB preemption and scheduler recovery.
- `amdgpu_debugfs_vm_init()` and `amdgpu_debugfs_userq_init()` create per-file/per-queue diagnostic nodes.

## Control Flow

Register access paths validate alignment and encoded offsets, resume the device with runtime PM, enable virtualized debugfs access, select GRBM or SRBM banks when requested, optionally hold the PM mutex, perform repeated dword/qword reads or writes, restore bank selection, release locks, autosuspend the device, and disable debugfs access. Wave/GPR paths decode the requested wave location from `pos` or ioctl state, select SE/SH/CU, call GFX callbacks, and copy collected data to userspace.

`amdgpu_debugfs_init()` first creates core control nodes, initializes TTM/PM/SA/fence/GEM/register/firmware/TA/MES/DC/ring/VCN/UMSCH/scheduler-mask/RAS/RAP/securedisplay/attestation/PSP debugfs, then adds eviction, IB test, VM info, benchmark, VBIOS, and discovery entries. Per-file VM debugfs exposes page-table metadata, while per-userqueue debugfs exposes MQD metadata.

IB preemption debugfs stops a ring scheduler, calls the ring preemption hook, processes fences, marks partially preempted jobs, swaps out old fences, forces completion, resubmits unfinished jobs, waits for completion, signals old fences, and restarts the scheduler under reset-domain protection.

## Dependencies

The file depends on Linux debugfs, runtime PM, uaccess, PCI, kthread support, DRM seq/debug helpers, AMDGPU PM, DM debugfs, RAS, RAP, secure display, firmware attestation, UMR, reset, PSP TA, user queues, TTM, fence/ring/scheduler helpers, GFX bank selection, and virtualization debugfs access helpers.

## Integration Points

- Device debugfs root under the DRM primary minor.
- Per-client debugfs directories through `drm_file->debugfs_client`.
- Subsystem debugfs initializers for memory management, PM, firmware, RAS, PSP, display core, rings, VCN, JPEG, GFX, compute, and SDMA.
- Hardware register access and wave inspection used by debugging tools and bring-up workflows.

## Risks

- Debugfs write paths can change registers, clocks, GFXOFF state, and scheduler behavior; permissions and feature gating are important.
- Runtime PM, virtualization access, GRBM/SRBM locks, PM locks, and reset-domain semaphores must be balanced on every error path.
- Encoded offsets are ABI-like for diagnostic tooling; changing bit layouts breaks tools.
- GPR/wave reads depend on hardware-specific callbacks and may return invalid data if bank selection or XCC selection is wrong.
- IB preemption debugfs is invasive and must not run during incompatible reset/scheduler states.
- The snapshot shows duplicated declarations in at least one function, which would be a build signal in a normal kernel source tree.

## Test and Build Signals

- Build should be checked with `CONFIG_DEBUG_FS=y` and `CONFIG_DEBUG_FS=n`; stub functions must satisfy callers when disabled.
- Runtime smoke tests include reading `amdgpu_regs`, `amdgpu_regs2` with ioctl state, sensors, GCA config, wave/GPR files on supported hardware, GFXOFF status/count/residency, VBIOS/discovery blobs, VM pagetable info, and user queue MQD info.
- Destructive paths such as register writes, forced SCLK, eviction, benchmark, IB test, and IB preemption need controlled hardware test environments.
- Lockdep, runtime PM warnings, and reset/scheduler warnings are key signals.
