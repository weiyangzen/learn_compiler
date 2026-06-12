# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_1_0_sh_mask.h

## Purpose

`athub_1_0_sh_mask.h` is a generated AMDGPU register field definition header for the ATHUB 1.0 hardware block. It does not implement executable logic; it publishes compile-time constants that describe bit positions and bit masks for ATHUB ATS decoder, XPB decoder, and RPB decoder registers.

The file is the field-layout half of the register contract. Driver code can combine these `__SHIFT` and `_MASK` constants with register offset macros from matching ATHUB offset headers to read, compose, modify, and decode 32-bit MMIO register values without hard-coding bit numbers at each call site.

## Important APIs/Data Structures

The only exported interface is preprocessor state:

- Header guard `_athub_1_0_SH_MASK_HEADER`.
- `REGISTER__FIELD__SHIFT` macros, giving the low bit of a field.
- `REGISTER__FIELD_MASK` macros, giving the field mask in a 32-bit register word.

Major register families covered in the file include:

- ATS/ATC controls and status: `ATC_ATS_CNTL`, `ATC_ATS_STATUS`, `ATC_ATS_FAULT_CNTL`, `ATC_ATS_FAULT_STATUS_INFO`, `ATC_ATS_FAULT_STATUS_INFO2`, `ATC_ATS_FAULT_STATUS_ADDR`, and `ATC_ATS_DEFAULT_PAGE_LOW`.
- VMID/PASID mapping and VMID state: `ATC_VMID*_PASID_MAPPING`, `ATC_VMID_PASID_MAPPING_UPDATE_STATUS`, `ATC_ATS_VMID_STATUS`, `ATC_ATS_VMID_SNAPSHOT_GFX_STAT`, and `ATC_ATS_VMID_SNAPSHOT_MMHUB_STAT`.
- PCIe ATS/PASID/PRI control: `ATHUB_PCIE_ATS_CNTL`, `ATHUB_PCIE_PASID_CNTL`, `ATHUB_PCIE_PAGE_REQ_CNTL`, `ATHUB_PCIE_OUTSTAND_PAGE_REQ_ALLOC`, `ATHUB_PCIE_ATS_CNTL_VF_*`, and `ATHUB_COMMAND`.
- Power, interrupt, and virtualization controls: `ATHUB_MISC_CNTL`, `ATHUB_MEM_POWER_LS`, `ATS_IH_CREDIT`, `ATHUB_IH_CREDIT`, `ATHUB_SHARED_VIRT_RESET_REQ`, and `ATHUB_SHARED_ACTIVE_FCN_ID`.
- Performance counters: `ATC_PERFCOUNTER*_CFG`, `ATC_PERFCOUNTER_RSLT_CNTL`, `ATC_PERFCOUNTER_LO`, `ATC_PERFCOUNTER_HI`, and corresponding RPB counter definitions.
- XPB routing and peer-to-peer address programming: `XPB_RTR_SRC_APRTR*`, `XPB_RTR_DEST_MAP*`, `XPB_XDMA_RTR_*`, `XPB_P2P_BAR*`, `XPB_PEER_SYS_BAR*`, and `XPB_XDMA_PEER_SYS_BAR*`.
- XPB clocking, credits, status, stalls, resets, and client lookup/grouping: `XPB_CLK_GAT`, `XPB_INTF_CFG`, `XPB_INTF_STS`, `XPB_PIPE_STS`, `XPB_SUB_CTRL`, `XPB_CLG_*`, and `XPB_*UNITID_MAPPING*`.
- RPB arbitration, queueing, ordering, and ATS controls: `RPB_PASSPW_CONF`, `RPB_BLOCKLEVEL_CONF`, `RPB_ARB_CNTL`, `RPB_BIF_CNTL`, `RPB_*QUEUE*`, `RPB_ATS_CNTL`, `RPB_ATS_CNTL2`, and `RPB_SDPPORT_CNTL`.

The file contains about 1,804 field macros and follows the common AMD register-header naming convention used by helper macros that set or get masked fields.

## Control Flow

There is no runtime control flow. Compilation flow is:

1. A C source or another register bundle header includes this file.
2. The preprocessor admits the definitions once through the header guard.
3. Later register access code uses the macros in expressions, typically to shift a value into position, mask a read value, or build a read-modify-write update.

The semantic flow represented by the constants follows the hardware datapath:

- ATC/ATS fields configure translation behavior, page request interface support, fault reporting, VMID/PASID association, and outstanding translation status.
- XPB fields configure routing apertures, destination maps, P2P BAR translation, write-combine buffers, pipe status, clock gating, and block resets.
- RPB fields configure request pass-through behavior, block levels, arbitration, queues, VC switching, and ATS request routing toward downstream fabric.

## Dependencies

This header has no C includes and depends only on the C preprocessor. Its practical dependencies are naming alignment with the matching AMD register offset headers and with register access helpers used elsewhere in AMDGPU.

The constants are meaningful only when paired with:

- A matching ATHUB offset header that defines `reg...` register identifiers.
- Register access helpers that know the MMIO base selected by each register offset's base index.
- Hardware documentation or generated source data that gives the authoritative bit layout.

Because all masks are literal constants with `L` suffixes, consumers should treat the underlying register word as 32-bit even when the host C `long` width is wider.

## Integration Points

Expected integration points are AMDGPU ASIC initialization, reset, virtualization, memory-management, and diagnostic paths that need to program ATHUB registers. Typical consumers include code that:

- Enables or disables ATC/ATS, PASID, and PRI behavior.
- Programs VMID-to-PASID mappings and polls update or outstanding-request status.
- Reads fault status registers and decodes fault type, VMID, address, page request, and status fields.
- Enables PCIe ATS on the physical function or virtual functions.
- Adjusts ATHUB clock gating, light sleep, interrupt-handler credit, or power-state controls.
- Programs XPB routing apertures, P2P BARs, peer system BARs, and CLG unit mappings.
- Reads ATHUB/XPB/RPB performance counters or configures perf counter events.
- Tunes or resets RPB queues and arbitration settings.

The file is version-specific: its field definitions describe ATHUB 1.0 layouts and should not be assumed valid for later ATHUB blocks unless the corresponding generated headers intentionally share names and layouts.

## Risks

- Hardware contract drift is the main risk. An incorrect shift or mask compiles cleanly but can silently program the wrong hardware bits.
- Several families are repetitive, such as VMID 0-31, VF 0-15, aperture maps, P2P BARs, and unit mappings. Manual edits are error-prone because one inconsistent entry can affect only one VMID, VF, or route.
- Mask constants that reach bit 31, such as `0x80000000L`, should be used with unsigned-aware expressions to avoid signedness surprises in driver-side arithmetic or comparisons.
- This header defines fields but not access policy. Some fields represent status, sticky write-one-to-clear bits, reset controls, stalls, or power controls; using a correct mask in the wrong access pattern can still break hardware behavior.
- Register version mixing is hazardous. Pairing this ATHUB 1.0 field file with a nonmatching offset file can produce writes to valid addresses with invalid bit layouts.
- Generated placeholder-looking names such as `XPB_MISC_CFG__FIELDNAME*` carry little semantic meaning, so driver code using them has less self-documenting context than more descriptive fields.

## Test/Build Signals

Useful validation signals are mostly build and hardware-facing:

- A kernel or AMDGPU build that includes ATHUB 1.0 register programming should compile without undefined register-field macros.
- Static checks can verify that each `__SHIFT` and `_MASK` pair is internally consistent for known generated patterns, especially repeated VMID, VF, aperture, BAR, perf-counter, and queue groups.
- Runtime smoke signals include successful GPU initialization, no ATHUB-related MMIO programming faults, no unexpected ATS/ATC fault interrupts, and stable VMID/PASID update polling.
- Hardware or emulation diagnostics that read back registers can confirm that field-setting helpers place values inside the documented masks.
- Because this file contains no executable code, unit tests would target consumers and helper macros rather than this header directly.
