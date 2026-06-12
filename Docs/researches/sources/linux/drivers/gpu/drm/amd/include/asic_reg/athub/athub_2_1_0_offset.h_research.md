# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_1_0_offset.h

## Purpose
This header is the ATHUB 2.1.0 register offset map for the AMD DRM driver. It provides compile-time `#define` constants that name MMIO registers and their base-index selectors for the ATHUB ATS decoder, XPB decoder, and RPB decoder address blocks.

The file is data-only: it does not implement executable logic, declare functions, or define C data structures. Its value is that other generated or hand-written AMDGPU code can refer to symbolic register names instead of hard-coded offsets.

## Important APIs/Data Structures
- Include guard: `_athub_2_1_0_OFFSET_HEADER` prevents duplicate macro definitions across transitive includes.
- Register offset macros: each `mm...` macro maps a hardware register name to a numeric register offset, for example `mmATHUB_ATS_MODE_CNTL`, `mmATC_ATS_CNTL`, `mmXPB_RTR_SRC_APRTR0`, and `mmRPB_ATS_CNTL`.
- Base-index macros: each register has a paired `..._BASE_IDX` macro. In this header every base index is `0`, indicating that all listed registers use the same register base selector in consumers that combine base tables with offsets.
- Address-block comments identify three hardware blocks:
  - `athub_atsdec`, base address `0x3000`, covering ATS, ATC, PCIE ATS/PASID/page-request, VF ATS control, and VMID/PASID mapping registers.
  - `athub_xpbdec`, base address `0x31a0`, covering XPB routing aperture, destination mapping, peer/system BAR, clock-gating, interface/status, CLG match/mask, and unit-id mapping registers.
  - `athub_rpbdec`, base address `0x3350`, covering RPB arbitration, BIF, queue, performance counter, ATS, and SDP port control registers.

## Control Flow
There is no runtime control flow in this file. During preprocessing, including code receives a flat list of constants. Driver code can then pass these constants into AMDGPU register access helpers, generated register tables, debug paths, or initialization sequences.

The practical flow is:
1. A consumer includes this ASIC-specific offset header.
2. The consumer selects a symbolic macro for an ATHUB register.
3. Register access infrastructure combines the macro's offset with the appropriate hardware register base information.
4. The paired `_BASE_IDX` macro tells the consumer which base selector to use when the access path supports multiple register bases.

## Dependencies
- No local or kernel headers are included by this file.
- The header depends only on the C preprocessor and on consumers understanding AMDGPU register naming conventions.
- It is designed to be paired with sibling generated headers that describe bit fields and masks for the same register names, although this file itself contains offsets only.
- The copyright and permissive license block indicates AMD-generated hardware-description content.

## Integration Points
- Integrates with AMDGPU code that configures ATHUB address translation, ATS/PASID behavior, virtual functions, VMID-to-PASID mappings, XPB routing, BAR mappings, and RPB queues.
- The register names are the stable interface between generated ASIC register metadata and code that performs MMIO reads/writes.
- The ATHUB ATS/ATC region is likely consumed by GPU memory-management and IOMMU/ATS setup paths because it names fault controls, default page handling, PCIE ATS control, PASID control, page-request control, and VMID/PASID mappings.
- The XPB region provides integration points for routing and peer/BAR configuration code through aperture, destination-map, peer-system-BAR, CLG, and unit-id mapping offsets.
- The RPB region provides integration points for request-path queueing, arbitration, performance counter, ATS, and SDP port configuration.

## Risks
- Offset correctness is critical. A wrong numeric macro can make a register write hit a different hardware register, causing hard-to-debug GPU hangs, memory-translation failures, or virtualization faults.
- The file contains only offsets, not field definitions. Consumers must include the matching mask/shift definitions from the same ASIC generation to avoid mixing offset and field metadata from different hardware versions.
- All `_BASE_IDX` values are `0`; if a later ASIC revision or copied register block needs a different base selector, silently reusing this header would produce valid C but invalid MMIO addressing.
- Dense sequences such as `mmATHUB_PCIE_ATS_CNTL_VF_0` through `mmATHUB_PCIE_ATS_CNTL_VF_30` and `mmATC_VMID0_PASID_MAPPING` through `mmATC_VMID31_PASID_MAPPING` are vulnerable to off-by-one mistakes in generated metadata or loops in consumers.
- The address-block base comments are documentation only. The compiler does not validate that the listed offsets match the commented block bases.

## Test/Build Signals
- This header should compile cleanly as a standalone include because it has no external include dependencies.
- Build coverage comes from AMDGPU objects that include ATHUB 2.1.0 register headers and reference these macros.
- Useful static checks include verifying that every non-`_BASE_IDX` `mm...` macro has exactly one paired `_BASE_IDX` macro, that register offsets remain monotonically arranged within each address block except intentional gaps, and that generated offset headers match their corresponding mask/shift headers.
- Runtime validation is indirect: successful GPU bring-up, ATS/PASID setup, virtualization paths, MMIO debug reads, and absence of ATHUB/ATC/RPB fault logs provide signals that the offsets match the target ASIC.
