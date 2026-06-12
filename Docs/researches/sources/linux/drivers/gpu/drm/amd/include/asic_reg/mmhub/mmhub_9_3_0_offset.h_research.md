# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h

## Purpose

This header defines MMHUB 9.3.0 register offsets for the AMDGPU driver. It is a generated-style hardware register map: each register gets a `mm...` preprocessor macro containing its offset, and each register also gets a paired `mm..._BASE_IDX` macro identifying the register base index used by the driver register-access layer.

The file does not implement behavior. Its purpose is to give compile-time names to the MMHUB 9.3.0 address space so low-level GPU code can program, inspect, reset, save, restore, and diagnose memory-management hub registers without embedding raw numeric offsets directly in C code.

## Important APIs/Data Structures

- Include guard: `_mmhub_9_3_0_OFFSET_HEADER`.
- Public API surface: 951 register offset macros and 951 paired `_BASE_IDX` macros, for 1902 total `#define` entries.
- Offset macro shape: `#define mm<REGISTER_NAME> 0x....`.
- Base-index macro shape: `#define mm<REGISTER_NAME>_BASE_IDX 0`.
- All `_BASE_IDX` values in this file are `0`, so consumers can pass these symbols into common AMDGPU register access helpers without per-register base selection changes for this MMHUB map.
- Address-block comments divide the table into hardware decode regions and document the physical register block base:
  - `mmhub_dagbdec`, base `0x68000`: `mmDAGB0_*` and `mmDAGB1_*` read/write client, virtual channel, credit, pending, FIFO, reserved, clock-gating, and performance-counter offsets.
  - `mmhub_ea_mmeadec`, base `0x68400`: `mmMMEA0_*` and `mmMMEA1_*` DRAM and IO arbitration, client-to-group maps, group-to-VC maps, address normalization, DRAM address decode/hash, SDP, error, clock-gating, and performance-counter offsets.
  - `mmhub_pctldec`, base `0x68e00`: `mmPCTL*` power/deep-sleep controls, register-engine RAM access, state-save ranges, and exclusion sets.
  - `mmhub_l1tlb_vml1dec`, base `0x69600`: L1 TLB status offsets for `mmMC_VM_MX_L1_TLB0_STATUS` through `mmMC_VM_MX_L1_TLB7_STATUS`.
  - `mmhub_l1tlb_vml1pldec` and `mmhub_l1tlb_vml1prdec`, bases `0x69650` and `0x69670`: L1 TLB performance-counter configuration and result offsets.
  - `mmhub_utcl2_atcl2dec`, base `0x69900`: ATC L2 control, cache-data, status, clock-gating, and memory-power offsets.
  - `mmhub_utcl2_vml2pfdec`, base `0x69a00`: VM L2 control, status, dummy page-fault, protection-fault, invalidate, bank-selection, parity, and clock-gating offsets.
  - `mmhub_utcl2_vml2vcdec`, base `0x69b00`: VM context control, invalidate-engine semaphore/request/ack/status, page-table base, page-table start, and page-table end offsets for contexts 0 through 15.
  - `mmhub_utcl2_vml2pldec` and `mmhub_utcl2_vml2prdec`, bases `0x69e90` and `0x69ee0`: VM L2 performance-counter configuration and result offsets.
  - `mmhub_utcl2_vmsharedhvdec`, base `0x69f30`: virtualization, VF frame-buffer size/offset, IOMMU MMIO, MARC, PCIe ATS, active function, and XGMI GPUIOV offsets.
  - `mmhub_utcl2_vmsharedpfdec`, base `0x6a040`: PF-visible PCI/MMIO, top-of-DRAM, frame-buffer offset, system aperture default address, cacheable DRAM, APT, local HBM, and XGMI local frame-buffer offsets.
  - `mmhub_utcl2_vmsharedvcdec`, base `0x6a0b0`: frame-buffer location, AGP aperture, system aperture bounds, and L1 TLB control offsets.
  - `mmhub_utcl2_atcl2pfcntrdec` and `mmhub_utcl2_atcl2pfcntldec`, bases `0x6a100` and `0x6a120`: ATC L2 performance-counter result and configuration offsets.

Repeated families are a core part of the file's data model. Examples include `mmDAGB0_RDCLI0` through `mmDAGB0_RDCLI15`, `mmDAGB0_WRCLI0` through `mmDAGB0_WRCLI15`, matching `mmDAGB1_*` families, `mmMMEA0_*` and `mmMMEA1_*` mirrored register groups, `mmVM_CONTEXT0_*` through `mmVM_CONTEXT15_*`, invalidate engines, and VF-specific virtualization registers.

## Control Flow

There is no runtime control flow. The only compile-time flow is the include guard:

1. If `_mmhub_9_3_0_OFFSET_HEADER` is already defined, the preprocessor skips the body.
2. Otherwise the guard is defined and the register offset macros become visible to the including translation unit.
3. The file ends with the guard-closing `#endif`.

The ordering inside the file is declarative. Register macros are laid out by address block and then by register family. This lets generated tooling and driver code correlate offsets with companion headers for bit masks, shifts, and reset defaults for the same MMHUB generation.

## Dependencies

This header has no `#include` directives and declares no C functions, structs, enums, variables, or storage. It depends only on the C preprocessor.

The practical dependencies are naming and address-space consistency with the rest of the MMHUB 9.3.0 register-definition set. Consumers need compatible mask/shift headers to interpret bit fields and, often, default-value headers to know reset-state expectations. Register access code also relies on the AMDGPU convention that a register macro and its `_BASE_IDX` macro can be paired when building MMIO read/write expressions.

## Integration Points

The direct integration point is compile-time inclusion by AMDGPU MMHUB, GFXHUB, VM, reset, power-management, diagnostic, or generated register-access code that targets MMHUB 9.3.0 hardware.

Expected use patterns include:

- MMIO reads and writes through register helper macros that combine an offset such as `mmVM_L2_CNTL` or `mmMC_VM_FB_LOCATION_BASE` with its paired `_BASE_IDX`.
- VM setup paths programming L2 controls, VM contexts, page-table base/start/end registers, invalidate engines, and protection-fault controls.
- Virtualization and SR-IOV paths using VF-specific frame-buffer, PCIe ATS, MARC, active-function, and GPUIOV register offsets.
- Power-management paths addressing MMHUB deep-sleep, clock-gating, memory-power, and state-save related registers.
- Performance tooling and diagnostics selecting L1 TLB, VM L2, DAGB, MMEA, or ATC L2 performance-counter configuration/result registers.
- Generated-header consistency tooling that expects offset macro names to match related mask, shift, and default-value symbols.

## Risks

- These offsets encode a hardware contract. A wrong numeric value can redirect an MMIO access to the wrong register, which may cause initialization failures, VM faults, hangs, incorrect power-management behavior, or misleading diagnostics.
- The file contains many dense repeated numeric families. Manual edits are vulnerable to off-by-one suffix mistakes, skipped registers, duplicated values, or mismatched `_BASE_IDX` names.
- The offset macros do not describe bit fields or access rules. Read/write safety, reserved-bit handling, and reset semantics must come from companion headers or hardware documentation.
- All `_BASE_IDX` macros are currently `0`. If a future integration assumes another base index for part of the address space, this file would need a coordinated generated update rather than a local one-off patch.
- Some names describe reserved, fault, performance-counter, virtualization, and power-control registers. Accessing those at the wrong time in driver control flow can have hardware-visible side effects even though this header itself is passive.
- The address-block base comments and macro offsets must remain synchronized. Tools or reviewers may use the comments to reason about absolute addresses even though the compiler only sees the macros.

## Test/Build Signals

- A successful build of AMDGPU code including this header is the primary compile-time signal; the file is self-contained and should preprocess without other includes.
- Static checks can verify the include guard, macro naming pattern, paired `_BASE_IDX` coverage, hexadecimal offset syntax, and absence of duplicate register macro names.
- Generated-register validation should compare this offset header against companion MMHUB 9.3.0 mask/shift/default headers to catch missing, renamed, extra, or misaligned symbols.
- Behavioral signals come from driver integration tests and hardware runs that exercise GPU VM setup, page-table programming, invalidate engines, protection-fault handling, suspend/resume, clock gating, SR-IOV/virtualization paths, and performance counters.
- Diagnostic evidence for offset regressions would include unexpected MMIO readback values, register write failures, VM fault status mismatches, invalidation timeouts, performance-counter misreads, or power-management instability on MMHUB 9.3.0 devices.
