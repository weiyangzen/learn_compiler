# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_0_0_sh_mask.h

## Purpose
`athub_2_0_0_sh_mask.h` is a generated AMDGPU register-field header for ATHUB 2.0.0 hardware. It provides compile-time bit shifts and masks for fields in the ATHUB ATS decoder, XPB decoder, and RPB decoder register blocks so driver code can build, update, and decode 32-bit register values without hard-coded bit positions.

## Important APIs/Data Structures
- The public interface is the macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- ATS/ATC macros cover translation service enablement, PASID/PRI controls, fault logging, VMID-to-PASID mapping, outstanding VMID status, ATCL2 power state, and ATC performance counters.
- PCIe-facing ATHUB macros cover ATS, PASID, page request, bus master, per-VF ATS enable, memory light-sleep timing, and interrupt-handler credit fields.
- XPB macros cover router source aperture bases, destination maps, client latency gating configuration, local bus address/status, host and peer-to-peer BAR configuration, interface/pipe status, sticky status bits, and unit-ID matching/mapping fields for GFX, MM, and GUS clients.
- RPB macros cover pass-through/write-combine/read-switch behavior, arbitration, queue controls, BIF controls, performance counters, ATS controls, and SDP port controls.

## Control Flow
This file has no runtime control flow. Inclusion is guarded by `_athub_2_0_0_SH_MASK_HEADER`, after which the preprocessor exposes constants used by C code that reads or writes hardware registers. The operational flow happens in consumers: they combine `*_MASK` values with shifted field values, or decode register reads by applying a mask and shifting by the corresponding `*_SHIFT`.

## Dependencies
- It is self-contained apart from the C preprocessor and does not include other headers.
- It is intended to be used with the matching ATHUB 2.0.0 offset and default headers, especially `athub_2_0_0_offset.h` and `athub_2_0_0_default.h`, so consumers have register addresses, reset defaults, and field encodings together.
- It depends on AMD ASIC register-generation conventions: the register and field names must match the generated offsets and the names expected by AMDGPU ATHUB/MMHUB/SOC15 register access code.

## Integration Points
- AMDGPU ATHUB 2.0-family code uses these masks for programming `ATHUB_MISC_CNTL` clock-gating and memory light-sleep fields.
- ATS/PASID/PRI-related masks integrate with GPU virtual memory and IOMMU-facing code that enables address translation services, manages VMID/PASID mappings, and inspects translation faults.
- XPB and RPB masks integrate with low-level initialization, routing, peer BAR, queue, arbitration, and performance-counter setup for the ATHUB datapath.
- The per-VF `ATHUB_PCIE_ATS_CNTL_VF_*` macros are relevant to SR-IOV virtualization paths that must program or inspect virtual-function ATS enable bits independently.

## Risks
- The header is hardware-contract data: an incorrect shift or mask can silently program the wrong register bits, causing translation faults, broken routing, bad performance-counter readings, or power-management regressions.
- Many register groups are repetitive, such as VMID 0-31 mappings/status and per-VF ATS controls, so generator or copy errors may affect only one indexed instance and be hard to notice in broad smoke tests.
- Field widths are encoded only by masks, not typed accessors; callers must still provide values that fit inside the field before shifting.
- The `L` suffix on 32-bit masks relies on normal C integer conversion rules. Consumers should avoid assumptions about signedness when combining high-bit masks such as `0x80000000L`.
- Because the file has no semantic validation, compatibility depends on using it only with ATHUB 2.0.0-compatible hardware and matching offset/default headers.

## Test/Build Signals
- Primary build signal: AMDGPU objects that include ATHUB 2.0.0 register headers compile with all referenced macro names resolved.
- Static review signal: each field should have a matching `__SHIFT` and `_MASK`, and repeated indexed registers should preserve consistent masks across VMIDs, VFs, counters, apertures, destination maps, and BARs.
- Runtime signals come from consumers: ATHUB clock-gating and light-sleep toggles affect the expected `ATHUB_MISC_CNTL` bits; ATS/PASID/PRI enablement works without translation-service faults; VMID/PASID remapping status bits settle as expected; XPB/RPB performance counters and routing registers report plausible values.
- There are no direct unit tests for this header alone; coverage is indirect through driver build coverage and hardware/ASIC bring-up tests that exercise the generated register definitions.
