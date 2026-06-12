# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_0_0_offset.h

## Purpose

This header is an ASIC register offset map for the AMD GPU ATHUB 2.0.0 block. It provides preprocessor constants for memory-mapped hardware registers, grouped by ATHUB address block, so driver code and generated register-access helpers can refer to symbolic names instead of hard-coded offsets.

The file is declarative: it contains the MIT-style AMD copyright/license block, an include guard, address-block comments, and `#define` constants. It has no functions, runtime state, or executable control flow.

## Important APIs/Data Structures

The public interface is the set of `mm...` register offset macros and their matching `..._BASE_IDX` macros.

- Include guard: `_athub_2_0_0_OFFSET_HEADER`.
- `athub_atsdec`, base address `0x3000`: ATC/ATS control and status registers, translation-fault reporting registers, VMID-to-PASID mapping registers for VMIDs 0 through 31, PCIe ATS/PASID/page-request controls, per-VF PCIe ATS control registers, interrupt-credit registers, shared virtualization reset/active-function registers, and GFX/MMHUB ATS snapshot/status registers.
- `athub_xpbdec`, base address `0x3190`: XPB routing aperture registers, XDMA routing aperture registers, destination maps, credit/lane-grouping configuration, P2P BAR setup, peer system BARs, clock-gating/interface/status controls, sticky status, matching masks, and GFX/MM/GUS unit ID mappings.
- `athub_rpbdec`, base address `0x3350`: RPB pass-through/block/tag configuration, arbitration and BIF controls, read/write switch and combine controls, queue inspection registers, performance counters, queue controls, ATS controls, and SDP port controls.

Every visible register macro uses a compact per-block offset value such as `mmATC_ATS_CNTL 0x0000` or `mmRPB_NBIF_SDPPORT_CNTL 0x00fa`. In this file all corresponding `_BASE_IDX` values are `0`, indicating the same register base index is used for these ATHUB 2.0.0 offsets.

## Control Flow

There is no runtime control flow. At compile time, the preprocessor either includes or skips the header through the include guard. Consumers expand these macros into numeric register offsets when building register read/write expressions.

The logical ordering is still important:

1. The ATS decoder block defines address translation, PASID/VMID, PCIe ATS, virtualization, interrupt, and status offsets.
2. The XPB decoder block defines routing, BAR, peer, interface, status, and unit mapping offsets.
3. The RPB decoder block defines request buffer, arbitration, queue, performance counter, ATS, and SDP port offsets.

## Dependencies

This file has no `#include` directives and does not depend on C types or kernel helper macros directly. Its practical dependencies are external to the file:

- AMDGPU register-access code must know how to combine `mm...` offsets with base indices and physical MMIO register bases.
- Companion ATHUB headers, especially register mask/shift headers for the same ASIC generation, are needed to interpret bit fields within the registers named here.
- Hardware documentation or generated register databases are the source of truth for the numeric offsets and address-block comments.

## Integration Points

The header integrates with AMDGPU driver code that programs ATHUB behavior on ASICs using the ATHUB 2.0.0 register layout. Typical consumers use these macros with low-level register access helpers to configure address translation, ATS/PASID behavior, virtual-function controls, routing tables, peer BAR mappings, queue behavior, and performance counters.

Important integration surfaces include:

- ATC/ATS setup paths that enable, monitor, or diagnose address translation.
- VMID/PASID programming paths that map GPU virtual memory contexts to process address spaces.
- SR-IOV or virtualization paths that touch per-VF PCIe ATS controls and shared active-function/reset registers.
- XPB routing and peer-to-peer configuration paths that depend on aperture, destination map, BAR, peer BAR, and unit ID mapping offsets.
- RPB arbitration, queue, and performance-monitoring paths that configure request flow and inspect counters/status.

Because this header only supplies offsets, it must stay synchronized with mask/shift definitions and with the ASIC-specific code that selects ATHUB 2.0.0 for the active GPU.

## Risks

- Incorrect numeric offsets can cause driver reads or writes to target the wrong hardware register, which may break memory translation, routing, virtualization, or performance monitoring.
- The file is likely generated from a hardware register database; manual edits risk divergence from the authoritative register description.
- Repeated indexed families, such as VMID mappings, VF ATS controls, routing apertures, peer BARs, and unit ID mappings, are prone to off-by-one mistakes if consumers assume contiguous ranges without checking the actual defined offsets.
- `_BASE_IDX` is uniformly `0` here; code shared with other ASIC generations should not assume that all generations use the same base index policy.
- Bit semantics are not available in this offset header. Consumers must pair these offsets with the correct mask/shift header to avoid writing malformed register values.

## Test/Build Signals

Useful validation signals are compile-oriented rather than unit-test-oriented:

- Kernel or AMDGPU build succeeds with this header included by ATHUB 2.0.0 register programming code.
- Preprocessor consumers resolve all expected `mm...` and `..._BASE_IDX` symbols without duplicate or missing macro errors.
- ASIC-specific smoke tests or boot logs show AMDGPU initializes ATHUB-related translation, routing, and virtualization paths without MMIO access faults.
- Runtime diagnostics involving ATS faults, VMID/PASID mappings, XPB routing, and RPB performance counters report plausible values on hardware that uses ATHUB 2.0.0.
- Generated-header consistency checks, if available in the source pipeline, should confirm these offsets match the upstream hardware register database.
