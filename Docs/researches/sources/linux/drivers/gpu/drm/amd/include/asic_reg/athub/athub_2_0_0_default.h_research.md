# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_0_0_default.h

## Purpose
This generated AMDGPU register header records ATHUB 2.0.0 reset/default values for ATS, XPB, and RPB registers. It acts as a version-specific baseline table for code, diagnostics, or generated tooling that needs to know the expected initial 32-bit value of each listed ATHUB register.

## Important APIs/Data Structures
- Header guard: `_athub_2_0_0_DEFAULT_HEADER`.
- Macro pattern: each default is named `mm<REGISTER>_DEFAULT` and expands to a 32-bit hexadecimal constant.
- Address blocks: `athub_atsdec`, `athub_xpbdec`, and `athub_rpbdec`.
- ATS defaults include core ATS control/status/fault registers, `ATC_TRANS_FAULT_RSPCNTRL`, VMID-to-PASID mappings for VMIDs 0 through 31, PCIe ATS/PASID/PRI controls, per-VF PCIe ATS controls for VF 0 through VF 30, interrupt credits, shared virtualization state, SDP port control, and GFX/MMHUB snapshot status registers.
- XPB defaults include aperture source registers, XDMA aperture sources, destination maps, client group configuration, P2P BAR setup, peer system BARs, interface/pipe/sticky/status controls, match/mask values, and GFX/MM/GUS unit-id mappings.
- RPB defaults include pass-pw, block/tag, arbitration, BIF, read/write switching, queue status, performance-counter, VC switching, ATS, and SDP port defaults.

## Control Flow
There is no executable control flow. The file contributes constants at compile time. Initialization or diagnostics code can compare live register values against these constants, restore selected registers to their default state, or use them as base values before applying field updates from companion mask headers.

The constants are grouped by address block, then by register name. Most defaults are zero, while selected control registers have nonzero hardware reset baselines such as `mmATC_ATS_CNTL_DEFAULT`, `mmATC_TRANS_FAULT_RSPCNTRL_DEFAULT`, `mmATC_PERFCOUNTER_RSLT_CNTL_DEFAULT`, `mmATC_ATS_SDPPORT_CNTL_DEFAULT`, XPB interface/match/mapping defaults, and RPB arbitration/ATS/SDP defaults.

## Dependencies
- This header depends only on the C preprocessor; it includes no other files.
- It is meaningful when paired with ATHUB 2.0.0 offset and shift/mask headers that identify register addresses and bit layouts.
- Consumers depend on AMDGPU register read/write helpers outside this file to apply or validate the constants against hardware.

## Integration Points
- ASIC bring-up and reset paths may use these values as known reset baselines when deciding which ATHUB registers need explicit programming.
- Diagnostic dumps can use the constants to flag registers whose live values differ from ATHUB 2.0.0 defaults.
- VM and ATS setup code can start from defaults for PASID mappings, PCIe ATS/PRI controls, fault response control, and SDP port control before enabling device-specific behavior.
- XPB and RPB configuration code can use nonzero defaults for routing, client grouping, arbitration, switching, and ATS request-buffer policy as hardware-tuned starting points.
- Generated register tooling can pair this table with offset and mask headers to produce complete register metadata for ATHUB 2.0.0.

## Risks
- These values are specific to ATHUB 2.0.0. Applying them to another ATHUB generation could overwrite valid hardware-specific reset values.
- Defaults are not necessarily safe runtime programming values after firmware, PSP, BIOS, SR-IOV, or driver initialization has configured the device.
- A stale default can mislead diagnostics by reporting false deviations or hiding true register programming errors.
- The per-VF ATS defaults cover VF 0 through VF 30 in this file; code must not infer unsupported VF counts without checking the matching offset and hardware capability data.
- Nonzero defaults in performance-counter result control and fault-response control can encode policy, not just harmless reset state, so changing them requires hardware-spec validation.

## Test/Build Signals
- Build signal: consumers should include this header as a macro-only data table with no link-time symbols.
- Static sanity signals include verifying that default macro names match the ATHUB 2.0.0 register names in companion offset headers and that values are 32-bit constants.
- Runtime validation is hardware-specific: reset-state register dumps on ATHUB 2.0.0 hardware should match these constants before later firmware or driver programming changes the registers.
- This file defines 239 register default macros across 3 address blocks, making generated consistency and version matching the primary review checks.
