# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_1_0_offset.h

## Purpose

This generated register-offset header defines ATHUB 1.0 register offsets and base-index selectors. It gives AMDGPU code symbolic names for ATC/ATS, VMID/PASID mapping, PCIe ATS, XPB routing, and RPB queue/performance registers inside the ATHUB block.

## Important APIs/Data Structures

- Every register is represented by an `mm...` offset macro and a paired `mm..._BASE_IDX` macro.
- The first address block is documented as `athub_atsdec` with base address `0x3080`; offsets start at `mmATC_ATS_CNTL` and related ATC/ATS status/fault/default-page registers.
- VMID/PASID mapping registers cover `mmATC_VMID0_PASID_MAPPING` through `mmATC_VMID31_PASID_MAPPING`.
- PCIe virtualization and ATS controls include `mmATHUB_PCIE_ATS_CNTL`, `mmATHUB_PCIE_PASID_CNTL`, `mmATHUB_PCIE_PAGE_REQ_CNTL`, per-VF `mmATHUB_PCIE_ATS_CNTL_VF_0` through `_VF_15`, and shared virtualization reset/active-function registers.
- XPB and RPB groups define routing aperture, destination-map, clock-gating, queue, ATS, and performance counter registers.

## Control Flow

- There is no executable control flow.
- Register accessor code adds these block-relative offsets to an ATHUB base selected from an ASIC IP offset header, using the paired base index when access macros support multiple base segments.
- VMID/PASID and ATS-related code can iterate over the sequential macro ranges where the hardware exposes per-VMID or per-VF registers.

## Dependencies

- This header has no includes and no type dependencies.
- It depends on companion ATHUB mask/shift headers for field-level bit definitions and ASIC IP offset headers for block base addresses.
- Consumers must use AMDGPU register accessors that understand `mm` register offset units and `_BASE_IDX` selectors.

## Integration Points

- ATHUB initialization, GPU virtual memory, IOMMU/ATS, SR-IOV, and PASID programming paths use these symbolic offsets.
- Fault handling and diagnostics can read `ATC_ATS_FAULT_*`, VMID snapshot, and ATCL2 status registers.
- Performance and routing diagnostics integrate through ATC, XPB, and RPB performance counter and routing map registers.

## Risks

- Offsets are hardware-version-specific; using ATHUB 1.0 offsets with a different ATHUB generation can program the wrong registers.
- Most `_BASE_IDX` values are `0`, so consumers that need a nonzero base segment must verify compatibility with the selected ASIC base map.
- Sequential ranges invite loops; loop bounds must match the actual hardware range, especially 32 VMID mappings and 16 per-VF ATS controls.
- Offset headers do not define bit masks, so writing raw values without the matching mask/shift definitions is error-prone.

## Test/Build Signals

- Build signal: files including this header should resolve all ATHUB 1.0 symbolic register names used by the relevant IP implementation.
- Runtime signal: ATHUB setup should successfully program ATS, PASID, and VMID mapping registers and observe stable status values.
- Diagnostic signal: fault-status and VMID snapshot registers should provide meaningful data during address-translation faults.
- Failure signal: repeated ATC/ATS faults, failed PASID mapping updates, or bad RPB/XPB routing counters can indicate offset/base mismatches.
