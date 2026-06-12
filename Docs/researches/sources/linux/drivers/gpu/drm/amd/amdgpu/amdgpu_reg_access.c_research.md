# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_reg_access.c

## Purpose
This file implements AMDGPU register access helpers for direct MMIO, indirect PCIe-indexed registers, SMN base addressing, byte MMIO access, and callback-backed register spaces such as SMC, UVD context, DIDT, GC/SE CAC, audio endpoint, and PCIe. It centralizes access-path decisions for normal devices, SR-IOV runtime access through KIQ, SR-IOV VF RLCG access, skipped hardware access, and out-of-MMIO fallback through PCIe indirect callbacks.

## Important APIs/Data Structures
The main exported APIs are `amdgpu_reg_access_init`, `amdgpu_device_rreg`, `amdgpu_device_wreg`, `amdgpu_device_xcc_rreg`, `amdgpu_device_xcc_wreg`, `amdgpu_mm_rreg8`, `amdgpu_mm_wreg8`, the `amdgpu_reg_*_rd32/wr32` callback wrappers, `amdgpu_reg_get_smn_base64`, the indirect PCIe accessors, and `amdgpu_device_wait_on_rreg`. The implementation operates on `adev->reg`, `adev->rmmio`, `adev->rmmio_size`, `adev->nbio.funcs`, `adev->reset_domain`, `adev->gfx.rlc`, and the tracepoints from `amdgpu_trace.h`.

## Control Flow
Initialization clears all function pointers and initializes spinlocks. Callback wrappers first check whether the target register-space function exists, log `dev_err_once` if unsupported, and otherwise dispatch. Direct read/write helpers return early when hardware access is skipped, choose MMIO when `reg * 4` is inside `rmmio_size`, choose KIQ in SR-IOV runtime when allowed and the reset semaphore can be read-locked, choose RLCG for selected VF/XCC access, and otherwise route out-of-range registers through PCIe. Indirect PCIe helpers serialize index/data register programming with `adev->reg.pcie.lock`, handle optional high address registers, read back posted writes, and clear high-address state after extended accesses.

## Dependencies
The file depends on AMDGPU core device state, reset-domain semaphores, SR-IOV helpers from `amdgpu_virt.h`, KIQ register helpers, NBIO offset callbacks, Linux MMIO primitives, delay helpers, and tracepoint definitions. SMN base fallback depends on PCI device IDs and AMD HW IP block identifiers.

## Integration Points
Register macros and debug paths use these helpers to abstract physical register transport. Reset recovery and SR-IOV paths integrate through `reset_domain->sem`, KIQ, and RLCG. Trace output is emitted for generic 32-bit reads and writes. PCIe register access functions can be installed in `adev->reg.pcie` by ASIC-specific code.

## Risks
Unsupported callback pointers silently return zero or drop writes after a one-time error, so callers must know which register spaces exist on an ASIC. Incorrect NBIO index/data offsets can corrupt indirect access. Extended indirect access must clear high bits; stale high-address state would misroute later accesses. The wait helper spins with microsecond delays and has a warning format typo ending in `n`, which may reduce log clarity on timeout.

## Test/Build Signals
Build coverage requires all declared symbols in `amdgpu_reg_access.h` to match these definitions and the included AMDGPU structures to expose the used fields. Runtime signals include trace events `amdgpu_device_rreg/wreg`, one-time unsupported-register errors, timeout warnings from `amdgpu_device_wait_on_rreg`, and SR-IOV/RLCG paths exercised under VF or runtime virtualization configurations.
