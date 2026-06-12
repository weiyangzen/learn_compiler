# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_14a07a114037_0001: lines 1-2455
- chunk_f518a1c2de54_0002: lines 2456-4914
- chunk_6a1b12d6a6b5_0003: lines 4915-7397
- chunk_fe9da5737fc1_0004: lines 7398-9857
- chunk_3de9ce021ac2_0005: lines 9858-12358
- chunk_adba7e97b905_0006: lines 12359-14869
- chunk_6caf0605ce00_0007: lines 14870-17307
- chunk_365a1ff63651_0008: lines 17308-19746
- chunk_84fac94a5ac0_0009: lines 19747-22188
- chunk_3cf2197acf5d_0010: lines 22189-24638
- chunk_3f9ac3e23d15_0011: lines 24639-27082
- chunk_ae334c94236f_0012: lines 27083-29542
- chunk_8414ba7e2443_0013: lines 29543-31998
- chunk_740d08786749_0014: lines 31999-34416
- chunk_0d14545f2c5c_0015: lines 34417-36877
- chunk_fdd5a32b3ebf_0016: lines 36878-39278
- chunk_fd8b960089aa_0017: lines 39279-41655
- chunk_634793c9949a_0018: lines 41656-44060
- chunk_b07d902c4a16_0019: lines 44061-46370
- chunk_3631048a2e0a_0020: lines 46371-48843
- chunk_42d2b2b3bf9c_0021: lines 48844-51310
- chunk_b3c81bd42afe_0022: lines 51311-53744
- chunk_f90d3496b801_0023: lines 53745-56213
- chunk_509c161d96c4_0024: lines 56214-58654
- chunk_62041355e3f4_0025: lines 58655-61100
- chunk_7cb6c97e9e75_0026: lines 61101-63554
- chunk_b6913277c936_0027: lines 63555-65973
- chunk_3e084904022d_0028: lines 65974-68383
- chunk_3ab351bada09_0029: lines 68384-70796
- chunk_41e572692707_0030: lines 70797-73215
- chunk_7b19c931eb54_0031: lines 73216-75627
- chunk_749f3c1605df_0032: lines 75628-77997
- chunk_0c679cdce3bc_0033: lines 77998-80304
- chunk_e256567612a1_0034: lines 80305-82627
- chunk_ba7c018373b5_0035: lines 82628-84979
- chunk_1799a481a02e_0036: lines 84980-87376
- chunk_1201f8941e7d_0037: lines 87377-89802
- chunk_cd4eeed35659_0038: lines 89803-92217
- chunk_322170c20708_0039: lines 92218-94638
- chunk_af7819163e98_0040: lines 94639-97059
- chunk_d72a64c8e969_0041: lines 97060-99479
- chunk_ee2293a0ca16_0042: lines 99480-101890
- chunk_83a83223358f_0043: lines 101891-104197
- chunk_82f96b011c06_0044: lines 104198-106520
- chunk_c298f3432bfa_0045: lines 106521-108828
- chunk_c6f4a471c21b_0046: lines 108829-111162
- chunk_dc0d429cb7b3_0047: lines 111163-113633
- chunk_fa0b6ae7cd96_0048: lines 113634-115980
- chunk_7cd50dd5a75b_0049: lines 115981-118433
- chunk_0069ba1a1fd3_0050: lines 118434-120861
- chunk_b05e51c75f5c_0051: lines 120862-123265
- chunk_2fe7750d1f61_0052: lines 123266-125643
- chunk_b7ad44e05a2b_0053: lines 125644-128040
- chunk_8becbf29fd4b_0054: lines 128041-130446
- chunk_43814b6edb57_0055: lines 130447-132856
- chunk_a7468b4375e3_0056: lines 132857-135293
- chunk_c4817ebaa841_0057: lines 135294-137728
- chunk_dde063ef77ee_0058: lines 137729-140178
- chunk_c519694e6db0_0059: lines 140179-142644
- chunk_554a91db7ef5_0060: lines 142645-145094
- chunk_1f391f538394_0061: lines 145095-147541
- chunk_0a8a5266351d_0062: lines 147542-150003
- chunk_f0187fee3762_0063: lines 150004-152439
- chunk_c222fcb3c785_0064: lines 152440-154426

## Synthesized Findings

### chunk_14a07a114037_0001 lines 1-2455

# Chunk Research: chunk_14a07a114037_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 1-2455

## Scope and Role

This chunk is the opening portion of a generated AMD NBIO 7.7.0 register shift/mask header. It contains no functions or executable control flow; its API surface is preprocessor constants used by AMDGPU NBIO code and register helper macros to compose, extract, and test bitfields in NBIO/PCIe configuration registers.

The visible range covers the license and include guard, a small NB configuration block, the complete `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` root-complex PCI configuration mask block, and the beginning of the matching `dev1` block through part of `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_SEVERITY`. Line 2455 stops before that DEV1 severity register's final mask constants and before the later DEV1 corrected-error, lane/equalization, margining, and subsequent address blocks.

## Visible APIs and Register Constants

- Header guard: `_nbio_7_7_0_SH_MASK_HEADER`.
- Macro naming scheme: each bitfield is exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Callers typically combine these with AMDGPU helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`, or with direct mask/shift operations.
- The first address block, `nbio_iohub_nb_nbcfg_nb_cfgdec`, defines masks for `NB_VENDOR_ID`, `NB_DEVICE_ID`, `NB_COMMAND`, `NB_STATUS`, `NB_REVISION_ID`, `NB_CACHE_LINE`, `NB_LATENCY`, `NB_HEADER`, `NB_ADAPTER_ID`, `NB_ADAPTER_ID_W`, and `NBCFG_SCRATCH_4`.
- The main visible address block, `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, defines the DEV0 root-complex PCI configuration-space layout from basic vendor/device/command/status registers through PCIe capabilities and extended capabilities.
- DEV0 standard PCI/bridge fields include command bits, status bits, revision/class code fields, BAR/base-address registers, bus-number/latency fields, I/O and memory base/limit windows, bridge control, interrupt line/pin, ROM base address, and capability-list pointers.
- DEV0 power/MSI/SSID/vendor capability fields include PMI capability/status-control, MSI message control/address/data variants, SSID capability, MSI-map capability, and vendor-specific enhanced capability list/header/data words.
- DEV0 PCIe capability fields include device/link/slot/root capability, control, and status registers; second-generation device/link/slot status/control registers; virtual-channel capability/control/status and VC0/VC1 resource registers.
- DEV0 AER fields include enhanced capability list metadata, uncorrectable error status/mask/severity, corrected error status/mask, advanced error capability/control, four TLP header log words, root error command/status, error source IDs, and four TLP prefix log words.
- DEV0 lane and link feature fields include secondary PCIe enhanced capability metadata, lane error status, per-lane 8GT equalization control for lanes 0-15, ACS capability/control, Data Link Feature capability/status, 16GT PHY enhanced capability metadata, 16GT link status, parity mismatch status registers, and per-lane 16GT equalization control for lanes 0-15.
- DEV0 margining fields include PCIe margining enhanced capability metadata, margining port capability/status, and per-lane margining control/status for lanes 0-15.
- The visible DEV1 block starts at line 1636 and mirrors the early DEV0 root-complex definitions: basic PCI config, bridge windows/control, PMI, PCIe device/link/slot/root capabilities, MSI/SSID/MSI-map/vendor-specific capabilities, VC capability/resources, device serial number, and the start of AER uncorrectable status/mask/severity definitions.

## Control Flow

- There is no runtime control flow in this chunk. The preprocessor makes the constants available to any C translation unit that includes the header.
- Runtime use is indirect: AMDGPU code reads or writes an NBIO/PCIe register, applies a visible `_MASK` and `_SHIFT` pair through field helper macros or direct bit arithmetic, then writes the updated value back.
- The paired offset header `nbio_7_7_0_offset.h` supplies register addresses such as `cfgBIF_CFG_DEV0_RC_PCIE_UNCORR_ERR_STATUS`; this header supplies the bit positions within those registers. Correct operation requires the offset and mask headers to remain synchronized.
- Repeated DEV0 and DEV1 register families imply per-device/port selection by choosing the corresponding register name prefix. The chunk itself has no abstraction for iterating lanes or devices; callers must choose the exact generated macro names.

## State and Data Model

- The only state represented here is hardware register layout encoded as compile-time constants.
- Each logical field is represented by two macros: a bit offset and a mask. Single-bit fields have one-bit masks; multi-bit fields expose contiguous masks that callers must shift before comparing or assigning raw field values.
- Width varies by configuration-space register: 8-bit fields such as class-code bytes, 16-bit PCI command/status/MSI control fields, and 32-bit PCIe capability/AER/log fields are all represented with integer literals ending in `L`.
- DEV0 lane families are highly regular. 8GT equalization registers expose downstream/upstream TX preset and RX preset-hint fields; 16GT equalization registers expose DSP/USP TX presets; margining control/status registers expose receiver number, margin type, usage model, and payload fields.
- AER status, mask, and severity registers intentionally repeat field positions with different semantic suffixes. For example an uncorrectable error bit may appear as `*_STATUS`, `*_MASK`, and `*_SEVERITY` at the same bit position but in different registers.

## Dependencies

- The exact source consumer visible in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio/nbio_7_7_0_offset.h` and this mask header.
- AMDGPU register access depends on surrounding driver infrastructure such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`. Those helpers are outside this chunk.
- Register addresses are not defined here. Consumers must include or otherwise know the matching `nbio_7_7_0_offset.h` symbols (`cfg...`/`reg...`) to access the hardware locations described by these masks.
- The field definitions mirror PCI/PCIe architectural concepts: standard config header registers, PCI bridge registers, PCI Power Management capability, MSI capability, PCIe capability, AER extended capability, ACS, Data Link Feature, 16GT PHY, and lane margining.
- Similar generated NBIO headers for other versions (`nbio_7_2_0`, `nbio_7_9_0`, `nbio_7_11_0`) contain comparable field families, so version-specific code must include the header that matches the targeted ASIC generation.

## Risks and Invariants

- Mask/shift pairs are generated hardware contract data. A wrong constant can silently corrupt register programming, misreport PCIe/AER state, or toggle unrelated hardware bits.
- The `_MASK` suffix is part of both the macro convention and some field names. Registers such as `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` are awkward but intentional: the register is an error-mask register and the field is also a mask bit. Consumers must use exact names.
- Several registers are narrower than 32 bits but represented by C integer literals with an `L` suffix. Callers must preserve the hardware access width required by the offset/register-access layer rather than infer width solely from the literal type.
- Some fields are reserved or full-width placeholders (`*_RESERVED`, `TLP_HDR`, `TLP_PREFIX`, `SERIAL_NUMBER_*`, scratch fields). Treating reserved bits as writable policy fields is unsafe unless later hardware documentation explicitly allows it.
- AER status bits often have write-one-to-clear behavior in PCIe hardware. This header does not encode access semantics; callers must know whether a mask is safe for read, write, clear, or preserve operations.
- Capability-list metadata fields (`CAP_ID`, `CAP_VER`, `NEXT_PTR`) describe linked PCIe capability structures. Incorrect masks or stale offsets can break capability traversal and feature discovery.
- DEV0 and DEV1 blocks are similar but not interchangeable. Copying a DEV0 macro into DEV1 code, or the reverse, would target the wrong generated register namespace.
- The line range ends inside the DEV1 uncorrectable error severity block. Any summary or automated parser that treats this chunk alone as a complete DEV1 AER description will miss masks after `UNSUPP_REQ_ERR_SEVERITY_MASK`.

## Unresolved Cross-Chunk References

- Lines after 2455 complete `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_SEVERITY` with remaining masks such as ACS violation, internal error, MC blocked TLP, atomic-op egress blocked, TLP prefix blocked, and poisoned TLP egress blocked.
- Later chunks are required for DEV1 corrected-error status/mask, advanced error capability/control, header/TLP-prefix logs, secondary capability, lane error/equalization, ACS, DLF, 16GT PHY, margining, and additional NBIO address blocks.
- The corresponding offset definitions in `nbio_7_7_0_offset.h` are needed to map each visible register name to a concrete config-space offset or SOC15 register offset.
- Access semantics, reset values, side effects, and write-clear behavior are not represented in this mask header and must be recovered from hardware documentation or from driver code that uses these fields.
- The generation source for this header is not visible in this chunk. If these constants need to be changed, the proper workflow may be regenerating the ASIC register headers rather than hand-editing individual macros.


### chunk_f518a1c2de54_0002 lines 2456-4914

# Chunk Research: chunk_f518a1c2de54_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 2456-4914

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header segment. It contains only preprocessor constants: field `__SHIFT` values and field `_MASK` values grouped by register-name comments. There are no C functions, structs, enums, includes, or executable statements in this range.

The requested range starts inside `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_SEVERITY` and ends inside the `BIF_CFG_DEV0_EPF0_PCIE_LANE_*_EQUALIZATION_CNTL` series. Complete interpretation of both boundary regions needs adjacent chunks.

## APIs and Definitions

The public API is the macro namespace exported to AMDGPU/DRM code for extracting, testing, and composing NBIO PCI/PCIe configuration register fields. The visible pattern is:

- `BIF_CFG_*__FIELD__SHIFT` gives the right-shift amount for a register field.
- `BIF_CFG_*__FIELD_MASK` gives the already-positioned bit mask for that field.
- Register comments such as `//BIF_CFG_DEV2_RC_LINK_CAP` group the macros by PCI configuration register.
- Address-block comments identify generated hardware decode groups, notably `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`.

Major visible macro families:

- Tail of `BIF_CFG_DEV1_RC`: PCIe Advanced Error Reporting, corrected-error status/masks, AER capability control, header/TLP prefix logs, root error command/status/source ID, secondary enhanced capability, lane error status, 8 GT/s per-lane equalization controls for lanes 0-15, ACS capability/control, Data Link Feature capability/status, PCIe 16 GT/s PHY capability/status/equalization fields, and PCIe margining port/lane control/status fields for lanes 0-15.
- Full `BIF_CFG_DEV2_RC` address block: root-complex PCI bridge identity/class/header/BIST fields, BARs, bus numbering, I/O and memory window fields, bridge status/control, power-management status/control, PCIe capability/device/link/slot fields, MSI and SSID/MSI-map fields, vendor-specific enhanced capability fields, virtual-channel capability/resource fields, serial-number fields, corrected-error AER fields, TLP/header logs, secondary enhanced capability, lane error status, ACS capability/control, and short 16 GT/s PHY/margining enhanced capability headers.
- Start and middle of `BIF_CFG_DEV0_EPF0`: endpoint function 0 identity/class/header/BIST fields, BAR1-BAR6 and ROM/CIS/subsystem fields, interrupt/min-grant/max-latency fields, vendor capability and adapter ID aliases, PMI capability/status/control fields, PCIe capability/device/link fields, MSI and MSI-X fields, vendor-specific and virtual-channel enhanced capability fields, serial-number fields, complete uncorrectable/correctable AER status/mask/severity/control fields, header/TLP prefix logs, resizable BAR capability/control fields for BAR1-BAR6, power-budgeting fields, Dynamic Power Allocation fields and substate allocation fields, secondary enhanced capability, Link Control 3, lane error status, and per-lane 8 GT/s equalization controls through lane 13.

This slice contains 2134 `#define` lines: 1064 shift macros and 1070 mask macros. The imbalance is visible because the line range cuts through two generated register groups.

## Control Flow

There is no runtime control flow in this chunk. Consumers elsewhere select these macros at compile time and use them with register reads/writes or bitfield helpers.

The only ordering visible here is hardware-layout ordering: PCI/PCIe capability structures, enhanced capability lists, repeated per-lane tables, and repeated root-complex or endpoint-function blocks. That ordering may matter to generator validation or human comparison against PCI configuration-space layouts, but the C preprocessor does not enforce sequencing.

## State

The chunk represents static hardware bitfield metadata:

- Shift constants are small bit positions such as `0x0`, `0x4`, `0x10`, or `0x1f`.
- Mask constants are positioned integer masks with an `L` suffix, including 8-bit, 16-bit, 32-bit, and high-bit fields such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`.
- Repeated lane/equalization and lane/margining registers expose homogeneous state across lanes; each lane has the same field layout under a lane-specific macro name.
- Several register groups represent writable control state, including command bits, power-management controls, PCIe link/device controls, MSI/MSI-X control, ACS control, AER masks/severities, resizable BAR controls, DPA controls, and lane equalization/margining controls.
- Other groups represent status or captured diagnostic state, including PCI status, link/device/slot status, corrected/uncorrected error status, header/TLP prefix logs, lane error status, VC negotiation status, DPA status, and margining status.

The header does not encode reset values, write-one-to-clear semantics, read-only/write-only policy, lock ordering, or whether a field is valid on a given product configuration.

## Dependencies

This file depends on the generated AMD register naming contract used by the AMDGPU driver:

- Callers need the matching NBIO 7.7.0 offset/address header to locate the registers; this chunk only supplies field positions and masks.
- Callers need register access helpers elsewhere to read or write PCI configuration/MMIO-backed NBIO registers and apply these masks safely.
- Field names mirror PCI/PCIe concepts, so semantic interpretation depends on PCI/PCI Express specifications and AMD hardware documentation.
- The repeated `DEV1_RC`, `DEV2_RC`, and `DEV0_EPF0` namespaces imply corresponding address blocks and register offset definitions outside this chunk.

## Risks

- Manual edits are high risk. A wrong shift or mask can silently corrupt PCIe configuration, error reporting, MSI/MSI-X programming, ACS isolation, BAR sizing, power management, or link equalization behavior.
- The generated naming has intentional-looking repetition. Mechanical deduplication across `DEV1_RC`, `DEV2_RC`, and `DEV0_EPF0` would break source compatibility and may erase device/function-specific differences.
- Register names ending in `_MASK` produce field macros ending in `_MASK_MASK`, for example corrected-error mask fields. This is awkward but intentional in the generator pattern; cleanup would likely break users.
- Some fields use full-width masks or high-bit masks with signed-looking `L` constants. Consumers must use appropriate unsigned types when combining or inverting masks.
- Per-lane tables are easy to damage with copy/paste mistakes. This chunk includes complete DEV1 lane 0-15 tables and a partial DEV0 EPF0 lane table; validation should compare against the authoritative generated register database.
- AER status/mask/severity fields have similar names but different semantics. Mixing status, mask, and severity macros in callers would compile but change error handling behavior.

## Unresolved Cross-Chunk References

- Prior chunk: beginning of `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_SEVERITY`, including its comment header and earlier severity fields before line 2456.
- Prior chunk: earlier `BIF_CFG_DEV1_RC` PCI/PCIe capability fields that define the start of this root-complex block.
- Next chunk: remainder of `BIF_CFG_DEV0_EPF0_PCIE_LANE_13_EQUALIZATION_CNTL`, lane 14-15 equalization controls, and following DEV0 EPF0 enhanced capability fields.
- External offset header: register address macros for the `BIF_CFG_*` names described here.
- External driver users: the actual read/modify/write paths, error interrupt handling, PCIe link management, BAR sizing, ACS policy, MSI/MSI-X setup, and power-management flows are not visible in this macro-only chunk.


### chunk_6a1b12d6a6b5_0003 lines 4915-7397

# Chunk Research: chunk_6a1b12d6a6b5_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 4915-7397

## Scope

This chunk is a generated AMD NBIO 7.7.0 register field shift/mask header slice. It contains preprocessor constants only: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros grouped by `//REGISTER` comments, plus one visible address-block comment at the start of the EPF1 configuration block. There are no C functions, structs, enums, executable statements, local variables, or runtime branches.

The requested range contains 2,105 `#define` lines and 376 comment lines. It starts at the complete `BIF_CFG_DEV0_EPF0_PCIE_LANE_14_EQUALIZATION_CNTL` group, after earlier EPF0 lane equalization groups defined in the previous chunk, and ends inside `BIF_CFG_DEV0_EPF1_LANE_5_EQUALIZATION_CNTL_16GT`: the DSP 16GT TX preset mask is visible, but the corresponding USP 16GT TX preset mask at line 7398 is outside this range.

## APIs and Macro Surface

The API surface is the generated macro namespace consumed by AMDGPU/NBIO PCIe register access code. Each field is exposed as:

- `REGISTER__FIELD__SHIFT`: bit position for the field.
- `REGISTER__FIELD_MASK`: pre-shifted bit mask for extracting or updating the field.

These macros are not self-sufficient register addresses. They must be paired with matching NBIO 7.7.0 offset/address macros and the driver's MMIO or PCI configuration access helpers.

Major macro groups in this chunk:

- Lines 4915-4932: tail of EPF0 PCIe 8GT lane equalization for lanes 14-15, with downstream/upstream TX presets and RX preset hints.
- Lines 4933-5101: EPF0 enhanced capability blocks for ACS, ATS, Page Request Interface, PASID, multicast, LTR, and ARI. These expose capability-list headers, capability/status fields, and control enables.
- Lines 5123-5204: EPF0 SR-IOV capability/control/status and VF resource fields, including initial/total/active VF counts, function dependency link, first VF offset, stride, VF device ID, supported/system page size, six VF BAR base address fields, and VF migration state array offset.
- Lines 5205-5334: EPF0 Data Link Feature and PCIe 16GT capability groups, including local/remote DLF support, 16GT link status/equalization status, parity mismatch status, and 16GT lane equalization controls for lanes 0-15.
- Lines 5335-5716: EPF0 PCIe margining and VF resizable BAR groups, including margining port capability/status, per-lane margining control/status for lanes 0-15, and VF resizable BAR1-BAR6 capability/control fields.
- Lines 5717-5988: unprefixed GPUIOV vendor-specific extended capability fields, including VSEC header metadata, SR-IOV shadow state, reset control, HVVM mailbox words, GPUIOV context and framebuffer allocation per VF0-VF15, and scheduler DW registers for UVD, VCE, and GFX.
- Lines 5990-6505: start of address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, defining EPF1 standard PCI configuration, power management, PCIe capability, MSI/MSI-X, vendor-specific, serial number, and start of Advanced Error Reporting fields.
- Lines 6506-6727: EPF1 extended vendor-specific, device serial number, AER uncorrectable/correctable status-mask-severity, AER capability/control, header log, and TLP prefix log fields.
- Lines 6728-6885: EPF1 BAR enhanced capability, BAR1-BAR6 capability/control, power-budgeting, and Dynamic Power Allocation capability/status/control/substate allocation fields.
- Lines 6886-7046: EPF1 secondary PCIe extended capability and 8GT lane equalization fields, including link control 3, lane error status, and lanes 0-15 downstream/upstream TX presets and RX preset hints.
- Lines 7047-7236: EPF1 ACS, ATS, Page Request, PASID, multicast, LTR, and ARI groups, mirroring the EPF0 capability/control/status pattern under the EPF1 namespace.
- Lines 7237-7318: EPF1 SR-IOV capability/control/status and VF resource fields.
- Lines 7319-7397: EPF1 Data Link Feature and PCIe 16GT groups through the partial lane 5 equalization group.

## Control Flow

There is no C control flow in this chunk. The only ordering is generated declaration order, which reflects PCIe configuration-space layout and hardware capability chaining rather than executable behavior.

The generated structure is still important for consumers:

- The chunk completes EPF0 8GT lane equalization before enumerating EPF0 extended capabilities in PCIe capability order.
- EPF0 SR-IOV and VF resource fields are followed by data-link, 16GT equalization, margining, and VF resizable BAR definitions.
- A standalone GPUIOV vendor-specific capability area sits between EPF0 and EPF1 groups. Its mailbox, framebuffer, and scheduler fields are not prefixed with `BIF_CFG_DEV0_EPF0` or `EPF1`, so consumers must use the matching offset macros to know its exact configuration-space location.
- EPF1 starts at line 5990 with a visible address-block marker, then repeats standard PCI config, PCIe capability, MSI/MSI-X, AER, BAR, power, secondary PCIe, ACS/ATS/PRI/PASID/MC/LTR/ARI, SR-IOV, DLF, and 16GT groups.

Runtime control flow is external: AMDGPU code includes this header, selects the NBIO 7.7.0 register map for the ASIC, reads or writes a register, then uses these constants to pack, mask, test, or update fields.

## State and Data Semantics

The macros describe hardware-visible PCIe/NBIO register fields, not software-owned memory state. State categories visible in this chunk include:

- PCIe link training and equalization state: 8GT per-lane downstream/upstream presets and RX hints, 16GT link equalization completion/phase success/request bits, 16GT lane DSP/USP TX presets, and parity mismatch status.
- PCIe capability-chain metadata: repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields for ACS, ATS, PRI, PASID, multicast, LTR, ARI, SR-IOV, DLF, PHY 16GT, margining, BAR, power-budgeting, DPA, secondary PCIe, AER, serial number, and vendor-specific capabilities.
- Isolation, translation, and virtualization controls: ACS redirect/forwarding/egress/direct-translated P2P bits, ATS enable/STU, page request enable/reset/status/capacity/allocation, PASID support/enable bits, and SR-IOV VF enable/migration/MSE/ARI hierarchy/ten-bit tag fields.
- Multicast and BAR resource state: multicast group/window/ECRC capability, multicast address/receive/block vectors, BAR capability/control fields, VF BAR base addresses, supported/system page sizes, VF offsets, stride, and device IDs.
- Error reporting and diagnostics: PCIe standard status, AER uncorrectable/correctable status, masks, severity, first-error pointer, ECRC controls, header logs, TLP prefix logs, lane error status, margining status, and data-link feature status.
- Power management state: PCI PM capability/status-control fields, LTR latency values/scales, power-budget data/select/capability fields, DPA capability/status/control, and DPA per-substate power allocations.
- Interrupt state: EPF1 MSI/MSI-X controls, message addresses/data, mask and pending bits, MSI-X table/PBA descriptors, plus standard command interrupt disable/status bits.
- GPUIOV virtualization state: SR-IOV shadow VF enable/count, software PF FLR, hypervisor-to-VM mailbox data/valid/ack fields, per-VF transmit-ack/receive-valid bits for VF0-VF15, context location/offset/size, total and per-VF framebuffer available/consumed fields, and UVD/VCE/GFX scheduler dword windows.

Most fields are low-width PCIe bitfields, but several groups intentionally expose full 32-bit payloads or vectors, such as outstanding page request capacity/allocation, multicast vectors, page-size masks, VF BAR base addresses, GPUIOV scheduler dwords, AER header/TLP prefix log words, and some vendor-specific registers.

## Dependencies

- The file-level include guard and surrounding generated header context are outside this chunk.
- These shift/mask definitions are normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, which supplies the register offsets/addresses.
- Consumers depend on AMDGPU/NBIO register access helpers and bitfield update idioms that combine an address macro with these `__SHIFT` and `_MASK` constants.
- The semantic layout follows PCI/PCIe capability definitions for ACS, ATS, PRI, PASID, SR-IOV, MSI/MSI-X, AER, LTR, ARI, DLF, 16GT PHY, lane margining, resizable BAR, power budgeting, DPA, and secondary PCIe capabilities.
- The GPUIOV section depends on AMD-specific vendor capability definitions and virtualization management code; this chunk only exposes raw bit locations, not mailbox protocol meanings.

## Risks and Edge Cases

- The chunk boundaries split generated register groups. The first visible group begins at EPF0 lane 14, while lanes 0-13 are defined before line 4915. The final group ends before `BIF_CFG_DEV0_EPF1_LANE_5_EQUALIZATION_CNTL_16GT__LANE_5_USP_16GT_TX_PRESET_MASK`, so any complete lane 5 interpretation must include the next line.
- EPF0 and EPF1 groups have many nearly identical field names with only the endpoint-function prefix changed. Copying a macro between functions would silently target the wrong PCI function field layout when paired with a different offset.
- Several masks have repeated words such as `..._ERR_MASK__..._MASK_MASK`; this is generated naming for fields whose hardware field name includes `MASK`, not a typographical error.
- Some fields have reserved or sparse bit positions. Consumers should use the generated masks instead of deriving masks from adjacent shifts.
- The unprefixed `PCIE_VENDOR_SPECIFIC_*_GPUIOV` macros may be easier to confuse with generic PCIe vendor capabilities because their names do not encode EPF0/EPF1. Offset-header context is required before using them.
- Many fields represent control/status registers with write-one-to-clear, capability-read-only, or hardware-updated behavior in the PCIe specification. This header does not encode access type, reset value, side effects, or ordering requirements.

## Unresolved Cross-Chunk References

- Earlier EPF0 standard PCI configuration, PCIe capability, AER/BAR/power sections, and lane equalization controls through lane 13 are outside this chunk and needed for a full EPF0 report.
- The final EPF1 16GT lane equalization sequence continues after line 7397, beginning with the missing lane 5 USP TX preset mask and then lanes 6-15 plus later EPF1 capability groups.
- The matching offset header is required to map these field macros to concrete register addresses and base indices.
- Actual driver call sites that read/write these fields are not visible in this generated header slice, so access ordering, locking, and ASIC-specific policy remain cross-file concerns.


### chunk_fe9da5737fc1_0004 lines 7398-9857

# Chunk Research: chunk_fe9da5737fc1_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 7398-9857

## Scope

This chunk is a generated AMD NBIO 7.7.0 register field-mask header slice. It contains C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for BIF PCI configuration-space registers. There are no functions, structs, enums, inline helpers, conditionals, storage objects, executable statements, direct register reads, or direct register writes in this range.

The visible range starts at the last mask in `BIF_CFG_DEV0_EPF1_LANE_5_EQUALIZATION_CNTL_16GT`, continues through the rest of the visible EPF1 lane equalization, margining, and VF resizable-BAR fields, then contains complete generated PCI/PCIe capability maps for `BIF_CFG_DEV0_EPF2_*` and `BIF_CFG_DEV0_EPF3_*`. It ends after the first three shift definitions for `BIF_CFG_DEV0_EPF4_COMMAND`, so EPF4 is only a boundary fragment here.

The range defines 2,138 macros: 375 under `BIF_CFG_DEV0_EPF1_*`, 878 under `BIF_CFG_DEV0_EPF2_*`, 878 under `BIF_CFG_DEV0_EPF3_*`, and 7 under `BIF_CFG_DEV0_EPF4_*`.

## APIs And Data Defined

The public API surface is the macro namespace consumed by register access code and generated register tooling:

- `BIF_CFG_DEV0_EPF<N>_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF<N>_<REGISTER>__<FIELD>_MASK`

Visible EPF1 content includes:

- Tail of lane equalization presets for 16 GT/s, beginning with `LANE_5_USP_16GT_TX_PRESET_MASK` and then lanes 6 through 15 with downstream/upstream 4-bit TX preset fields.
- PCIe margining enhanced capability list, port capability/status, and per-lane margining control/status registers for lanes 0 through 15. Each lane control/status pair exposes receiver number, margin type, usage model, and margin payload fields.
- VF resizable BAR enhanced capability list and BAR1 through BAR6 capability/control fields, including supported size masks, BAR index, total count, selected size, and upper supported-size bits.

The EPF2 address block (`nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`) is complete within this chunk. It covers:

- Standard PCI configuration header fields: vendor/device IDs, command/status, revision/class code, cache line, latency, header/BIST, BAR1 through BAR6, CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, and latency grant fields.
- Vendor capability, writable adapter ID, power-management capability/status-control, SBRN, FLADJ, DBESL/DBESLD, PCIe capability, device capability/control/status, link capability/control/status, and second-generation device/link capability/control/status registers.
- MSI and MSI-X capability fields, including message control, address/data, masks, pending bits, table, and PBA descriptors.
- SATA capability/index/data register fields.
- PCIe vendor-specific enhanced capability and header fields.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- Resizable BAR, power budgeting, Dynamic Power Allocation, Access Control Services, PASID, and Alternative Routing-ID Interpretation extended capability fields.

The EPF3 address block (`nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`) mirrors the EPF2 layout and field names with the `BIF_CFG_DEV0_EPF3_*` prefix. The field structure is effectively parallel to EPF2: standard PCI config header, PM/PCIe/MSI/MSI-X/SATA/vendor-specific/AER/resizable BAR/power budget/DPA/ACS/PASID/ARI fields.

The EPF4 fragment begins `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp` and defines complete vendor/device ID field macros plus only the first three `COMMAND` shift macros: I/O access enable, memory access enable, and bus-master enable.

## Control Flow

There is no runtime control flow in this chunk. The apparent ordering is generated register-map order:

1. Finish the EPF1 lane equalization sequence.
2. Emit EPF1 PCIe margining capability fields for all 16 lanes.
3. Emit EPF1 VF resizable-BAR capability fields.
4. Emit the full EPF2 endpoint-function PCI configuration and extended capability map.
5. Emit the full EPF3 endpoint-function PCI configuration and extended capability map.
6. Begin EPF4 standard PCI configuration fields, stopping mid-`COMMAND`.

Any runtime sequencing, such as link setup, capability discovery, interrupt configuration, AER handling, PASID/ACS policy, or BAR sizing, is in consumer C code. This header only supplies the bit positions and masks that make those accesses compile.

## State And Data Effects

This chunk has no direct state effects. Including it does not allocate memory, mutate driver state, access MMIO, access PCI config space, take locks, or perform I/O.

The constants indirectly describe mutable hardware state and configuration fields. Consumers can use these masks to extract or program PCI command/status bits, power-management state, PCIe device/link controls, MSI/MSI-X setup, SATA capability state, AER status/masks/severity, resizable BAR sizing, power budgeting, DPA substate controls, ACS routing/isolation policy, PASID enablement, ARI function-group controls, PCIe margining commands/status, and lane equalization presets.

Most visible fields are standard low-width PCI/PCIe bitfields encoded as 8-, 16-, or 32-bit masks with `L` suffixes. Repeated lane, BAR, and substate groups use regular generated naming where the lane/BAR/substate index is embedded in both the register token and field token.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes this header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` is the sibling register offset namespace for the same NBIO generation. Consumers need those offsets or other address definitions to pair these field masks with actual registers.
- AMDGPU register helpers and field helpers in consumer code decide how these `__SHIFT` and `_MASK` constants are applied. This chunk itself does not define helper macros such as read/modify/write operations.
- PCIe architectural meaning comes from hardware metadata and PCI/PCIe specifications, not from this header. The generated names expose intent, but access permissions, sticky bits, write-one-to-clear behavior, and side effects are external.

## Risks And Invariants

- EPF2 and EPF3 are highly symmetric. Prefix drift, missing fields, or mismatched masks between these two blocks could compile cleanly while making two endpoint functions behave differently.
- Lane-indexed EPF1 margining and equalization fields must remain aligned across lanes. Off-by-one lane naming errors are hard to detect from C type checking because every symbol is only a macro.
- Capability-list fields use common `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layouts. Incorrect masks can break software walking PCIe extended capability chains.
- AER status/mask/severity fields include many similarly named error bits. A wrong mask can invert handling between reporting, masking, and severity classification paths.
- ACS and PASID fields affect isolation and address-space tagging policy. Misprogramming through these masks can have security and DMA-routing consequences even though this file is data-only.
- BAR and VF resizable-BAR masks describe address sizing and supported-size encodings. Incorrect field widths can lead consumers to choose unsupported BAR sizes or corrupt adjacent control bits.
- This file is generated-style content. Manual edits risk desynchronizing it from the offset header, hardware register database, and repeated EPF blocks.

## Unresolved Cross-Chunk References

- Lines before 7398 contain the start of `BIF_CFG_DEV0_EPF1_LANE_5_EQUALIZATION_CNTL_16GT`, including its register comment and earlier lane 5 shift/mask macros. This chunk only sees the final `LANE_5_USP_16GT_TX_PRESET_MASK`.
- Earlier EPF1 standard PCI/PCIe capability definitions are outside this chunk. The EPF1 section here is only the tail covering lane equalization, margining, and VF resizable BAR.
- Lines after 9857 complete `BIF_CFG_DEV0_EPF4_COMMAND` with the remaining command shifts and all command masks, then likely continue the rest of EPF4's PCI/PCIe capability map.
- Actual register offsets for all visible `BIF_CFG_DEV0_EPF*` tokens are not in this chunk; they must be resolved through `nbio_7_7_0_offset.h` or related generated address metadata.
- Runtime read/write semantics for each bitfield are unresolved here and must be checked in hardware documentation or the AMDGPU consumers that use these macros.


### chunk_3de9ce021ac2_0005 lines 9858-12358

# Chunk Research: chunk_3de9ce021ac2_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 9858-12358

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bit fields, mostly under `BIF_CFG_*` register names. The range starts inside `BIF_CFG_DEV0_EPF4_COMMAND`, so the first field definitions for that register are in the previous chunk, and it ends inside `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS`, leaving the final status masks and following AER registers in the next chunk.

The content is data-only: no functions, structs, enums, inline helpers, or executable C statements are defined here. The visible blocks cover four endpoint/function groups:

- Tail of `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`: `BIF_CFG_DEV0_EPF4_*` from command/status through PCIe capabilities, MSI/MSI-X, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI.
- Complete `nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp`: `BIF_CFG_DEV2_EPF3_*` standard PCI header fields plus a smaller PCIe capability/AER/enhanced-capability surface.
- Complete `nbio_nbif0_bif_cfg_dev2_epf4_bifcfgdecp`: same shape as DEV2/EPF3, but for EPF4.
- Beginning of `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`: standard PCI header, power-management, PCIe device/link capability, MSI/MSI-X, vendor-specific enhanced capability, and the beginning of AER uncorrectable-error status.

## APIs And Data Defined

The public API surface is a set of macro constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These macros are used by register helper macros such as `REG_GET_FIELD()` and `REG_SET_FIELD()` to extract or update fields after consumers read a register selected by the matching NBIO offset header.

This requested range contains 2,127 visible `#define` lines. By endpoint/function prefix, the visible macro count is approximately:

- `BIF_CFG_DEV0_EPF4_*`: 1,027 defines. This block is nearly complete for EPF4 but begins after the initial `VENDOR_ID`, `DEVICE_ID`, and first `COMMAND` shift definitions.
- `BIF_CFG_DEV2_EPF3_*`: 436 defines. This block covers an entire generated address block for DEV2/EPF3.
- `BIF_CFG_DEV2_EPF4_*`: 436 defines. This block mirrors the DEV2/EPF3 layout for DEV2/EPF4.
- `BIF_CFG_DEV0_EPF5_*`: 228 defines through `PCIE_UNCORR_ERR_STATUS__UNCORR_INT_ERR_STATUS_MASK`, with the rest of that register outside the chunk.

Major register families and fields visible in the chunk include:

- PCI config header fields: vendor/device IDs, command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, interrupt disable, error reporting enables), status bits, revision/class codes, header/BIST, BARs, adapter/subsystem IDs, ROM base, capability pointer, and interrupt line/pin metadata.
- PCI power-management capability fields: capability list links, PM capability flags, `POWER_STATE`, `PME_EN`, `PME_STATUS`, data select/scale, B2/B3 support, bus power enable, and PM data fields.
- PCIe capability fields: capability version/type, device capability/control/status, link capability/status, Gen2-related device/link status, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, ten-bit tags, end-to-end TLP prefix support, FRS, and emergency power reduction fields.
- MSI/MSI-X fields: MSI capability list, message control, 32-bit and 64-bit message address/data fields, extended message data, mask/pending bits, MSI-X table size/function mask/enable, and MSI-X table/PBA BIR and offsets.
- PCIe enhanced capabilities: vendor-specific enhanced capability headers and scratch registers, AER enhanced capability headers, AER uncorrectable/correctable status/mask/severity fields, advanced error capability/control, header logs, and TLP prefix logs.
- PCIe BAR, power budget, DPA, ACS, PASID, and ARI enhanced capabilities: BAR aperture/control fields, power-budget data attributes, DPA substate/status/control and per-substate power allocations, ACS capability/control bits, PASID capability/control bits, and ARI capability/control fields.

## Control Flow

There is no runtime control flow in this chunk. All content is compile-time preprocessor data.

The indirect consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h` header.
2. Driver code selects a register address using `reg...` constants from the offset header and reads or writes it using helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, `RREG32_PCIE_PORT()`, and `WREG32_PCIE_PORT()`.
3. Field operations use the masks and shifts from this header through token-pasting helpers, for example `REG_SET_FIELD(value, REGISTER, FIELD, new_value)` or `REG_GET_FIELD(value, REGISTER, FIELD)`.
4. For this chunk's specific `BIF_CFG_DEV*` config-space macros, consumers need the matching register offsets and any indexed/PCIE-port access path for the relevant device/function. This chunk supplies only bit layout, not the access mechanism.

Because of that pattern, an incorrect shift/mask does not change C control flow directly, but it can cause the driver to test or update the wrong hardware bit and therefore alter PCIe capability, interrupt, power-management, MSI/MSI-X, AER, ACS/PASID/ARI, or BAR programming behavior.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe hardware register state owned by the NBIO PCIe/BIF configuration logic.

State described by the visible macros includes:

- PCI command/status state such as IO, memory, bus-mastering, interrupt disable, SERR/parity handling, and abort/error status bits.
- PCIe device/link state such as payload and request sizes, relaxed ordering, no-snoop, error enables, link speed/width/training, slot clock configuration, equalization status, and extended format/TLP prefix capability state.
- Power-management state for D-states, PME enable/status, bus power enable, power-budget reporting, and DPA substate allocation/status.
- Interrupt delivery state for MSI and MSI-X address/data/mask/pending/table/PBA fields.
- Error-reporting state for AER uncorrectable/correctable status, masks, severities, header logs, TLP prefix logs, ECRC control, and multiple-header recording.
- Isolation/virtualization-related capability state such as ACS controls, PASID enable/permissions, ARI forwarding/function groups, and atomic operation controls.

For generated headers like this, the exact macro names are part of the build-time API. Consumers generally depend on token-pasting rather than manually typing every `__SHIFT`/`_MASK` symbol.

## Dependencies

- The direct known C consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes this header and the matching offset header.
- The paired register address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk is incomplete without those `reg...` or `mm...` address constants.
- Generic AMDGPU register access and field helpers provide the functional dependency: `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` style macros/functions.
- Default reset values for similar `BIF_CFG_DEV*` registers appear in NBIO default headers such as `nbio_7_0_default.h`; those are separate generated data and are not defined in this chunk.
- Hardware semantics come from PCI/PCIe configuration-space and AMD NBIO/BIF register definitions. This generated header encodes field positions but not policy for when a field should be read, written, masked, or treated as write-1-to-clear.

## Risks And Invariants

- The highest-risk invariant is exact generated bit layout. Changing a shift or mask can silently make consumers read or write the wrong bit in a PCIe configuration register.
- Shift and mask pairs must remain consistent. For a single-bit field, `MASK` should equal `1 << SHIFT`; for multi-bit fields, the mask width must match the hardware field width. The file does not enforce this mechanically.
- This chunk starts mid-register. `BIF_CFG_DEV0_EPF4_COMMAND__IO_ACCESS_EN__SHIFT`, `MEM_ACCESS_EN__SHIFT`, and `BUS_MASTER_EN__SHIFT` are in the previous chunk, while their masks are visible here. Chunk-local completeness checks must account for that boundary.
- This chunk ends mid-register. `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS` has additional masks after line 12358, and `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_MASK` starts immediately after. Chunk-local checks will falsely flag incomplete AER status coverage unless they account for the next chunk.
- DEV2/EPF3 and DEV2/EPF4 are very similar generated blocks. Copy/paste or generator drift between them can compile successfully while targeting the wrong endpoint function or omitting function-specific fields.
- DEV0/EPF4 and DEV0/EPF5 include a richer PCIe capability surface than DEV2/EPF3/EPF4 in this range, including Gen2 device/link fields and more complete AER masks/severities. Consumers should not assume every endpoint/function exposes identical symbols.
- AER status fields may have hardware-specific clear semantics. The header only defines positions; write policy must be verified in the driver or hardware specification before using masks to clear errors.
- The `L` suffix on masks makes them C long constants. This is consistent with generated AMD headers, but code should continue to store/manipulate these fields in appropriately sized unsigned register values.

## Unresolved Cross-Chunk References

- Lines before 9858 contain the start of `BIF_CFG_DEV0_EPF4_COMMAND` and earlier DEV0/EPF4 `VENDOR_ID` and `DEVICE_ID` definitions.
- Lines after 12358 contain the remaining `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS` masks, followed by EPF5 AER uncorrectable mask/severity, correctable error, header log, TLP prefix log, BAR, power budget, DPA, ACS, PASID, ARI, and later NBIO mask definitions.
- The offset header is required to map these field definitions to actual register addresses; this chunk only gives bit positions.
- Actual read/write call sites for most of these exact `BIF_CFG_DEV*` fields were not visible in this chunk. The chunk shows the macro API, while policy-level uses live in NBIO/PCIe driver code or may be reserved for generated-table consumers.
- The generator/source database for NBIO 7.7.0 register descriptions is not present in the chunk, so field omissions, repeated block shapes, and endpoint-specific differences must be validated against generated-source inputs or adjacent chunks.


### chunk_adba7e97b905_0006 lines 12359-14869

# Chunk Research: chunk_adba7e97b905_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 12359-14869

## Scope

This chunk is a generated C preprocessor register-field mask header slice for AMD NBIO 7.7.0 PCIe configuration-space blocks. It contains only `#define` constants and comment section markers; there are no functions, structs, inline helpers, runtime branches, or storage definitions in this line range.

The visible range begins in the middle of the `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS` field list, continues through the rest of `DEV0_EPF5` PCIe extended capability masks, then defines complete or mostly complete register-field masks for:

- `nbio_nbif0_bif_cfg_dev2_epf6_bifcfgdecp` / `BIF_CFG_DEV2_EPF6_*`
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` / `BIF_CFG_DEV0_EPF6_*`
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` / `BIF_CFG_DEV0_EPF7_*`
- The beginning of `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` / `BIF_CFG_DEV1_EPF0_*`, ending just after `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` starts

## APIs and Provided Symbols

The API surface is a macro namespace consumed by AMDGPU/NBIO register access code. Each register field is represented by paired constants:

- `...__FIELD__SHIFT`: bit offset for a field.
- `...__FIELD_MASK`: bit mask for the same field.

The chunk exposes PCI/PCIe configuration-space field macros for standard header fields, capability lists, power management, MSI/MSI-X, PCIe link/device controls, advanced error reporting, BAR enhanced capability, dynamic power allocation, ACS, PASID, and ARI. Consumers are expected to combine these macros with register address macros from companion headers, commonly by masking, shifting, and composing raw register values.

Important visible register groups include:

- `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_MASK`, `..._UNCORR_ERR_SEVERITY`, `..._CORR_ERR_STATUS`, `..._CORR_ERR_MASK`, `..._ADV_ERR_CAP_CNTL`, `..._HDR_LOG0..3`, and `..._TLP_PREFIX_LOG0..3` for AER status/control and logged TLP data.
- `BIF_CFG_DEV0_EPF5_PCIE_BAR1..6_CAP` and `..._BAR1..6_CNTL` with BAR sizing, index, total count, and supported upper-size fields.
- `BIF_CFG_DEV0_EPF5_PCIE_PWR_BUDGET_*`, `..._DPA_*`, `..._ACS_*`, `..._PASID_*`, and `..._ARI_*` extended capability fields.
- `BIF_CFG_DEV2_EPF6_*` standard PCI config header fields, MSI/MSI-X fields, vendor-specific PCIe extended capability fields, selected AER/correctable-error fields, BAR capabilities, power budget, DPA, ACS, PASID, and ARI fields.
- `BIF_CFG_DEV0_EPF6_*` standard PCI config header fields plus a broader PCIe capability set, including `STATUS`, `PMI_CAP_LIST`, `PMI_CAP`, USB-like `SBRN`, `FLADJ`, `DBESL_DBESLD`, `DEVICE_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, and `LINK_STATUS2`.
- `BIF_CFG_DEV0_EPF7_*` standard PCI config header fields plus MSI/MSI-X, vendor-specific PCIe extended capability, correctable-error status, header/TLP prefix logs, BAR capabilities, power budget, DPA, ACS, PASID, and ARI fields.
- `BIF_CFG_DEV1_EPF0_*` standard PCI config header fields through `PCIE_CAP_LIST`, with the following `PCIE_CAP` block outside this chunk.

## Control Flow

There is no executable control flow in this chunk. The practical "flow" is declarative and ordered by hardware register layout:

1. Continue the `DEV0_EPF5` AER and extended capability definitions from the previous chunk.
2. Start a new address block for `DEV2_EPF6`, moving from base PCI configuration header fields into PCIe capabilities, interrupt capabilities, AER/logging, and additional PCIe extended capabilities.
3. Start a new address block for `DEV0_EPF6`, with a larger endpoint-function register set than `DEV2_EPF6`, including PCIe capability version 2 fields.
4. Start a new address block for `DEV0_EPF7`, similar to `DEV2_EPF6` in shape and omitting the richer `DEVICE_CAP2`/`CNTL2` subset visible for `DEV0_EPF6`.
5. Start `DEV1_EPF0`, which continues in the next chunk.

Any runtime behavior is introduced only by downstream C code that reads or writes NBIO/PCIe registers using these constants.

## State and Data Model

The state modeled here is hardware state, not C memory state. Each macro describes a bit position or mask in a hardware register field:

- Standard PCI command/status-style state: I/O, memory, bus-master, SERR, interrupt disable, revision/class, BAR base addresses, subsystem IDs, ROM base address, interrupt pin/line, and latency/min-grant/max-latency fields.
- PCIe capability state: device capabilities, device control, link capabilities/status, payload/read-request sizing, relaxed ordering, no-snoop, extended tag, function-level reset, link width/speed/training, slot clock, and data-link active status.
- Interrupt state: MSI address/data/pending fields and MSI-X table/PBA/function mask fields.
- Error-reporting state: uncorrectable AER status/mask/severity fields, correctable error status/mask fields, advanced error capability/control bits, TLP header logs, and TLP prefix logs.
- Extended capabilities: vendor-specific scratch/header fields, BAR enhanced capability fields, power budget data, DPA substates and power allocation, ACS access control bits, PASID enable/capability bits, and ARI forwarding/function-group bits.

Most field widths are visible from masks. Examples include full 32-bit data/log fields (`0xFFFFFFFFL`), byte-sized config fields (`0xFFL`), 16-bit capability list fields, and individual status/control bits. Multi-bit fields include payload size, link width, power budget data, DPA latency values, BAR size fields, PASID width, ACS egress vector size, and PCIe Gen2 capability fields.

## Dependencies

This chunk depends on conventions and companion definitions outside the visible range:

- Register address/offset macros are expected in a matching `nbio_7_7_0_offset.h` or neighboring generated header; this chunk provides masks and shifts only.
- Consumers rely on Linux/AMDGPU register helper macros or open-coded bit manipulation to apply `MASK` and `SHIFT` constants.
- The namespace assumes NBIO hardware naming: `BIF_CFG_DEV<device>_EPF<function>_...`, where the endpoint-function address block is part of the generated register database.
- The previous chunk contains the start of `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS`; this chunk starts with only the final status masks for that block before moving to `..._UNCORR_ERR_MASK`.
- The next chunk contains the continuation of `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` and subsequent `DEV1_EPF0` PCIe capability fields.

No local include, macro guard, or type dependency appears inside this slice; those are file-level concerns outside this range.

## Risks and Maintenance Notes

- Because this file is generated hardware metadata, manual edits are high risk. A wrong mask or shift silently changes hardware register interpretation and can affect PCIe link setup, power management, error handling, interrupt setup, or virtualization/isolation features.
- The chunk mixes complete and partial logical blocks. `DEV0_EPF5` and `DEV1_EPF0` are both cut by chunk boundaries, so per-file synthesis must avoid treating this chunk as a standalone complete description of either address block.
- Similar-looking endpoint-function blocks are not identical. `DEV0_EPF6` includes `STATUS`, `PMI_CAP_LIST`, `PMI_CAP`, `DEVICE_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, and `LINK_STATUS2`, while `DEV2_EPF6` and `DEV0_EPF7` in this chunk expose a smaller set. Consumers should not assume all `EPF6` or `EPF7` macro families have the same registers.
- AER fields use repeated error names across status, mask, and severity registers. Confusing `..._STATUS_MASK`, `..._MASK_MASK`, and `..._SEVERITY_MASK` is easy because the field names and bit positions are intentionally parallel.
- Some macros end in doubled semantic terms such as `..._MASK_MASK` because the register field itself is named `*_MASK`; this is expected generated naming, not necessarily a typo.
- Constants use an `L` suffix. Downstream code should keep type promotion in mind when composing wider values or comparing against unsigned register reads.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS` is immediately before line 12359. This chunk only sees the tail end of that register's mask constants.
- The `DEV0_EPF5` address block starts before this chunk. Vendor-specific, base PCI, MSI/MSI-X, and earlier PCIe capability fields for `DEV0_EPF5` must be researched in prior chunks.
- `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` starts at the end of this chunk, but its paired `CAP_ID` and `NEXT_PTR` masks and all subsequent `DEV1_EPF0_PCIE_CAP`/device/link fields continue after line 14869.
- File-level include guards, generation provenance, and any shared macro helpers are outside this line range.


### chunk_6caf0605ce00_0007 lines 14870-17307

# Chunk Research: chunk_6caf0605ce00_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 14870-17307

## Scope

This chunk is a generated C preprocessor shift/mask segment for NBIO 7.7.0 PCIe configuration and root-port register fields. It contains only `#define` constants and register-name comments. There are no functions, structs, enums, executable statements, include directives, or include-guard boundaries in the requested range.

The range starts inside `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST`: its `CAP_ID` and `NEXT_PTR` shift macros and comment marker are on lines 14867-14869, before this chunk, while this chunk starts with the two masks on lines 14870-14871. The range ends inside `BIFPLR0_LANE_6_MARGINING_LANE_CNTL`: line 17308, just after the chunk, supplies the missing `LANE_6_MARGIN_PAYLOAD_MASK`.

Within the requested lines there are 2,157 `#define` lines: 1,078 `__SHIFT` constants and 1,079 `_MASK` constants. The count is uneven because the chunk begins with masks from a previous register group and ends before one mask in the final register group. There are 279 visible comment markers, including the `// addressBlock: nbio_pcie0_bifplr0_cfgdecp` transition at line 15386.

## APIs And Macro Surface

The public surface is the generated macro naming contract:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Consumers normally pair these field constants with the matching register offset names from `nbio_7_7_0_offset.h`, then use AMDGPU field helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `REG_FIELD_SHIFT`, and `REG_FIELD_MASK`.

Major visible macro families are:

- `BIF_CFG_DEV1_EPF0_*` endpoint-function fields from the tail of `PCIE_CAP_LIST` through PCIe capability, device control/capability, link capability/status, MSI/MSI-X, vendor-specific enhanced capability, VC resources, AER correctable status and logs, BAR capability, power budgeting, DPA, secondary PCIe, ACS, PASID, LTR, ARI, 16GT PHY capability, and margining enhanced capability.
- `BIFPLR0_*` root-port/config decode fields starting at `// addressBlock: nbio_pcie0_bifplr0_cfgdecp`, including conventional PCI bridge fields such as vendor/device IDs, command/status, class/revision, base addresses, bus numbering, I/O and memory windows, capability pointer, interrupt fields, bridge control, subsystem ID, and power management.
- `BIFPLR0_PCIE_*` capability families for PCIe device/link/slot/root controls and status, MSI, MSI mapping, vendor-specific capability, virtual channels, device serial number, AER, secondary PCIe and per-lane equalization, ACS, multicast, LTR, ARI, DPC, Root Port PIO, ESM, Data Link Feature, 16GT PHY, and lane margining.
- Repeated per-lane definitions for `BIFPLR0_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15, `BIFPLR0_LANE_0_EQUALIZATION_CNTL_16GT` through lane 15, and margining lane control/status pairs for lanes 0 through 5 plus the partial lane 6 control register at the end of the chunk.
- Large ESM capability bitmaps in `BIFPLR0_PCIE_ESM_CAP_1` through `BIFPLR0_PCIE_ESM_CAP_7`, with many one-bit capability fields for supported rates or ESM features.

## Control Flow

There is no runtime control flow in this header fragment. The implied driver and hardware flows are encoded by the field names:

1. PCI/PCIe enumeration uses identity, class, command/status, BAR, bus-number, I/O/memory-window, interrupt, capability-pointer, and capability-list fields.
2. Link setup and monitoring use PCIe capability, device/link/slot/root fields, link status, link bandwidth notification, equalization status, 16GT link fields, and per-lane equalization presets.
3. Interrupt setup uses MSI and MSI-X capability, address, data, table, PBA, pending, and mapping fields.
4. Power-management flows use PMI state/control fields, power-budgeting fields, DPA capability/status/control, DPA substate power allocation, and LTR capability fields.
5. Error-reporting flows use AER correctable and uncorrectable status/mask/severity fields, root error command/source fields, header and TLP prefix logs, DPC status/source fields, Root Port PIO status/mask/severity/system-error/exception fields, and ESM status/control/capability fields.
6. Capability-chain traversal is represented by repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields in standard and enhanced capability list registers.
7. Lane diagnostics and tuning are represented by lane-indexed equalization and margining fields. Software must select the lane-specific register offset and the lane-specific field macros together.

Incorrect shift or mask values would affect control flow indirectly by causing callers to read, clear, set, or interpret the wrong hardware bits.

## State Represented

The chunk describes hardware-visible state but creates no mutable software state:

- Endpoint function state for `BIF_CFG_DEV1_EPF0`, including PCIe capabilities, link status, interrupt capabilities, VC resources, AER/status logs, BAR sizing metadata, DPA, ACS, PASID, LTR, ARI, 16GT PHY, and margining enhanced capabilities.
- Root-port bridge/configuration state for `BIFPLR0`, including identity, command/status, bridge decode windows, bus numbering, interrupt lines, bridge control, subsystem IDs, PM capability/control, PCIe device/link/slot/root registers, MSI metadata, and virtual-channel controls.
- Error and diagnostic state, including AER correctable/uncorrectable status classes, AER masks and severities, header-log and TLP-prefix-log dwords, DPC status, Root Port PIO status/masks/severities/exceptions/logs, ESM status/control/capabilities, parity mismatch status, lane error status, and margining status.
- Link and lane state, including link speed/width/status, device/link control 2 fields, equalization completion/status bits, 16GT local/RTM parity mismatch status, 16GT transmit presets, and lane margining receiver/type/usage/payload controls and status.
- Capability metadata state, including standard and enhanced capability list links, vendor-specific headers, serial-number dwords, multicast address/control fields, data-link feature capability/status, and large ESM capability bitmaps.

## Dependencies

- The direct C preprocessor dependency is the AMDGPU generated register-header include context. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h`.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`. It supplies matching register offsets such as `regBIF_CFG_DEV1_EPF0_0_PCIE_CAP_LIST`, `regBIF_CFG_DEV1_EPF0_0_PCIE_CAP`, `cfgBIFPLR0_VENDOR_ID`, and `cfgBIFPLR0_LANE_6_MARGINING_LANE_CNTL`.
- Field extraction and update depend on token-pasting helper macros in AMDGPU headers, including `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_GET_FIELD`, and `REG_SET_FIELD` from `amdgpu.h`.
- Register access depends on the appropriate AMDGPU MMIO, PCIe, PCIe-port, or SOC15 access helper chosen by the runtime caller, such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `RREG32_PCIE_EXT`, and `WREG32_PCIE_EXT`.
- The semantic contract depends on PCI/PCIe specification behavior for standard config fields, MSI/MSI-X, PM, VC, AER, ACS, PASID, LTR, ARI, DPC, Root Port PIO, lane equalization, lane margining, and Data Link Feature capabilities.
- Similar generated NBIO headers, including `nbio_7_2_0_sh_mask.h`, `nbio_7_9_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h`, provide comparison points but are separate ASIC-version contracts.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Every `__SHIFT` macro must match its corresponding `_MASK` macro and the matching offset-header register name.
- The chunk boundaries split two register groups. A per-file or per-register summary must merge the preceding `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` shift lines and the following `BIFPLR0_LANE_6_MARGIN_PAYLOAD_MASK`.
- Macro names are untyped. A wrong prefix, lane number, endpoint-function name, capability family, or ASIC-generation header can compile while targeting the wrong field contract.
- Status, mask, severity, command, control, log, and capability registers often have parallel-looking field names but different access semantics. The header exposes bit positions only; it does not encode read-only, write-one-to-clear, sticky, hardware-owned, or side-effect behavior.
- Repeated lane groups are high-risk for mechanical edits. `PCIE_LANE_*_EQUALIZATION_CNTL`, `LANE_*_EQUALIZATION_CNTL_16GT`, and `LANE_*_MARGINING_*` differ mainly by lane number and suffix.
- AER and Root Port PIO families repeat status, mask, severity, system-error, exception, and log layouts. Confusing those suffixes could change error reporting, severity classification, or diagnostics.
- ESM capability groups expose many one-bit rate/feature fields and some large reserved-looking ranges. Presence of a generated mask does not prove software should write or rely on that field without hardware documentation.
- Mask widths vary across byte, word, and dword shaped PCI config fields. Consumers must use the companion offset and access path rather than infer access size from a mask literal alone.

## Unresolved Cross-Chunk References

- Previous lines are needed to complete `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` and to describe the earlier EPF0 conventional PCI and PM capability fields before line 14870.
- Next lines are needed to complete `BIFPLR0_LANE_6_MARGINING_LANE_CNTL`, continue `BIFPLR0_LANE_6_MARGINING_LANE_STATUS`, and cover the remaining margining lane registers after lane 6.
- The complete `BIFPLR0` address-block opening context and all numeric offsets live outside this chunk in the offset header and adjacent chunks.
- Runtime call sites that actively use these specific fields are outside this chunk. This report identifies the field contract but cannot determine which generated fields are actually programmed on supported hardware.
- Reset values, access permissions, reserved-bit requirements, write-one-to-clear behavior, and hardware side effects are not encoded in this shift/mask fragment and require default headers, offset headers, driver usage, or hardware documentation.


### chunk_365a1ff63651_0008 lines 17308-19746

# Chunk Research: chunk_365a1ff63651_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 17308-19746

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It defines C preprocessor constants for bit positions and bit masks in PCIe bridge/configuration registers under the `BIFPLR0` and `BIFPLR1` prefixes.

The range is data-only header content: no functions, structs, enums, inline helpers, loops, branches, or mutable storage are declared here. The visible source starts in the middle of `BIFPLR0_LANE_6_MARGINING_LANE_CNTL`, completes the remaining visible `BIFPLR0` PCIe margining, CCIX, and ESM/equalization groups, then switches at `// addressBlock: nbio_pcie0_bifplr1_cfgdecp` into `BIFPLR1` PCI/PCIe configuration-space field definitions. It ends inside `BIFPLR1_LANE_13_MARGINING_LANE_STATUS`, before that register's masks and before lanes 14-15.

## APIs And Data Defined

The exported API is a large set of macros named:

- `BIFPLR0_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR0_<REGISTER>__<FIELD>_MASK`
- `BIFPLR1_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR1_<REGISTER>__<FIELD>_MASK`

These are field-level companions to offset macros in `nbio_7_7_0_offset.h`. They are intended for register helpers that extract, set, or test a field by combining a mask with the matching shift.

Major visible register groups:

- `BIFPLR0_LANE_*_MARGINING_LANE_CNTL/STATUS` for PCIe lane margining fields on lanes 6-15. Each lane uses the same field layout: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload at bits 8-15.
- `BIFPLR0_PCIE_CCIX_*` capability/header/capability/status/control groups. These define CCIX/ESM metadata such as capability IDs, vendor IDs, capability length, ESM mode support, reach length, recalibration need, calibration time, request/optional capabilities, and ESM status.
- `BIFPLR0_ESM_LANE_*_EQUALIZATION_CNTL_20GT` and `_25GT` for lanes 0-15. Each lane has downstream/upstream TX preset fields using low and high nibbles.
- `BIFPLR0_PCIE_CCIX_TRANS_CAP`, exposing optimized TLP format support.
- `BIFPLR1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BAR, bus numbering, IO/memory/prefetchable window, interrupt, and bridge-control registers for a PCI bridge-like config block.
- `BIFPLR1` conventional capabilities including vendor capability, subsystem ID, power management, MSI, PCIe capability, device/link/slot/root controls and status, and PCIe 2.0 secondary controls.
- `BIFPLR1` enhanced capability headers and payloads for vendor-specific, virtual channel, serial number, AER, secondary PCIe, ACS, multicast, LTR, ARI, DPC, ESM, data-link feature, 16GT PHY, and margining blocks.
- Dense AER/DPC/RP-PIO error surfaces: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header and TLP-prefix logs, root error command/source ID, DPC capability/status/source ID, and RP-PIO status/mask/severity/system-error/exception plus logs.
- Dense `BIFPLR1_PCIE_ESM_CAP_1` through `CAP_7` rate support bitmaps, covering 8.0G through 28.0G in 0.1G steps across multiple 32-bit registers.
- `BIFPLR1_LANE_*_EQUALIZATION_CNTL_16GT` for lanes 0-15 and `BIFPLR1_LANE_*_MARGINING_LANE_CNTL/STATUS` for lanes 0-13 within this chunk.

## Control Flow

There is no runtime control flow in this chunk. All semantics are compile-time constants.

The consuming flow is indirect:

1. A C source, notably `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, includes `nbio_7_7_0_offset.h` and this matching `nbio_7_7_0_sh_mask.h`.
2. AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` combine a register name, a field name, the register offset macro, and the `__SHIFT`/`_MASK` macro pair.
3. The helper performs read-modify-write or extraction on the 16-bit/32-bit register value.

The chunk can therefore affect runtime behavior only through constants used by later register access code. If a field mask or shift is wrong, a consumer can set the wrong PCIe configuration bit, report the wrong error status, or misinterpret capability data.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware state in NBIO PCIe bridge/configuration registers.
- State affected by consumers includes PCI command/status bits, bridge IO/memory window setup, power-management state, MSI capability state, device/link/slot/root PCIe controls, VC resource controls, AER status/masking/severity, DPC/RP-PIO diagnostics, ESM data-rate capabilities and enablement, data-link-feature exchange state, 16GT equalization fields, and PCIe margining command/status fields.
- Many fields are status or log fields, not ordinary writable controls. Consumers must respect PCIe write-1-to-clear or read-only semantics where applicable; this header does not encode access type.
- The repeated lane fields imply state is per-lane and per-port prefix. `BIFPLR0` and `BIFPLR1` macros with the same suffix are not interchangeable because they refer to different address blocks/register offsets even when the bit layout matches.

## Dependencies

- Direct include consumer visible in this repository: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`.
- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk supplies only field positions and masks, not register addresses.
- The macros rely on AMDGPU's field helper convention where `REG_SET_FIELD(value, REGISTER, FIELD, new_value)` token-pastes `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- SOC15/NBIO register access helpers supply the actual MMIO/indexed-register read and write behavior.
- Closely related generated headers such as `nbio_7_2_0_sh_mask.h` contain comparable PCIe/CCIX/ESM field layouts, but this file is the NBIO 7.7.0 ASIC contract.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting consumers will fail to compile if a prefix, register name, field name, or `__SHIFT`/`_MASK` suffix changes.
- Mask/shift pairs must remain numerically consistent. For example, the lane margining layout uses masks `0x0007`, `0x0038`, `0x0040`, and `0xFF00` with shifts 0, 3, 6, and 8; changing one side silently corrupts field access.
- Repeated lane and capability blocks are easy to damage with copy/paste edits. A lane number embedded in the macro name must match the lane number embedded in the field name.
- Some fields are narrow 16-bit config-space style fields and others are full 32-bit enhanced capability fields. Consumers must not assume every mask is 32-bit-wide or every register has the same access path.
- AER and DPC status/mask/severity registers intentionally reuse very similar field names with different semantic roles. Tools that group only by suffix may confuse status bits with mask bits or severity bits.
- The visible chunk starts and ends on partial register groups. Local completeness checks must not treat the first visible `BIFPLR0_LANE_6_MARGINING_LANE_CNTL__LANE_6_MARGIN_PAYLOAD_MASK` or the final `BIFPLR1_LANE_13_MARGINING_LANE_STATUS` shift macros as standalone errors without considering adjacent chunks.
- This generated header does not document reset values, access permissions, write-clear behavior, or side effects. Those properties must come from hardware specs or driver code.

## Unresolved Cross-Chunk References

- Lines before 17308 contain the start of `BIFPLR0_LANE_6_MARGINING_LANE_CNTL` and earlier `BIFPLR0` config and margining definitions.
- Lines after 19746 contain the rest of `BIFPLR1_LANE_13_MARGINING_LANE_STATUS`, `BIFPLR1` margining lanes 14-15, and later NBIO register field groups.
- The offset definitions needed to map these masks to concrete register addresses are outside this chunk in `nbio_7_7_0_offset.h`.
- The actual driver code paths that program or read most of these PCIe config fields are outside this header; this slice only shows the compile-time field catalog.
- The generator/source database for the ASIC register map is not visible, so this chunk cannot validate whether gaps, reserved bits, capability order, and access types match the underlying hardware specification.


### chunk_84fac94a5ac0_0009 lines 19747-22188

# Chunk Research: chunk_84fac94a5ac0_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 19747-22188

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,162 `#define` entries grouped by 278 register-comment blocks. The generated macro convention is `REGISTER__FIELD__SHIFT` for low bit positions and `REGISTER__FIELD_MASK` for packed field masks. These constants are compile-time API surface for NBIO PCIe bridge and PCIe extended-capability programming; the matching register addresses live in `nbio_7_7_0_offset.h`.

## APIs And Data Defined

The first visible lines finish part of the `BIFPLR1` PCIe lane-margining and CCIX/ESM area:

- The chunk starts inside `BIFPLR1_LANE_13_MARGINING_LANE_STATUS`, exposing the remaining status shift/mask fields for lane 13 margining status.
- It then defines complete `BIFPLR1_LANE_14_MARGINING_LANE_CNTL`, `BIFPLR1_LANE_14_MARGINING_LANE_STATUS`, `BIFPLR1_LANE_15_MARGINING_LANE_CNTL`, and `BIFPLR1_LANE_15_MARGINING_LANE_STATUS` field macros. These use the repeated margining layout: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload at bits 8-15.
- It defines `BIFPLR1_PCIE_CCIX_CAP_LIST`, `BIFPLR1_PCIE_CCIX_HEADER_1`, `BIFPLR1_PCIE_CCIX_HEADER_2`, `BIFPLR1_PCIE_CCIX_CAP`, `BIFPLR1_PCIE_CCIX_ESM_REQD_CAP`, `BIFPLR1_PCIE_CCIX_ESM_OPTL_CAP`, and `BIFPLR1_PCIE_CCIX_ESM_STATUS` field macros. These describe CCIX capability list/header metadata, ESM support bits for 2.5/5/8/16/20/25 GT rates, optional capability reserved bits, current data rate, and calibration-complete status.
- It defines `BIFPLR1_ESM_LANE_0_EQUALIZATION_CNTL_20GT` through `BIFPLR1_ESM_LANE_15_EQUALIZATION_CNTL_20GT`, and `BIFPLR1_ESM_LANE_0_EQUALIZATION_CNTL_25GT` through `BIFPLR1_ESM_LANE_15_EQUALIZATION_CNTL_25GT`. Each lane register exposes downstream-port and upstream-port transmit preset fields in the low and high nibbles.
- It defines `BIFPLR1_PCIE_CCIX_TRANS_CAP` at the end of the `BIFPLR1` portion, with transaction-layer capability fields visible in this chunk.

Most of the range is the `addressBlock: nbio_pcie0_bifplr2_cfgdecp` block for `BIFPLR2`, which mirrors a PCI/PCIe bridge configuration space:

- Basic PCI bridge configuration and identity fields: vendor/device ID, command/status, revision/class/interface, cache line, latency, header, BIST, BARs, bus numbers, I/O and memory base/limit windows, prefetchable base/limit upper dwords, capability pointer, interrupt line/pin, external bridge control, vendor capability list, adapter/subsystem IDs, power-management capability and status/control.
- PCIe capability fields: PCIe capability list/header, device control/status, link capability/status, slot capability/control/status, root control/capability/status, device control/status 2, link status 2, slot capability/control/status 2, MSI and subsystem ID capability data, and MSI map capability fields.
- PCIe enhanced capabilities: vendor-specific enhanced capability, virtual-channel capability/control/status/resource fields for VC0 and VC1, device serial number, advanced error reporting status/mask/severity/capability/header-log/root-error/source-ID/TLP-prefix fields, secondary enhanced capability, lane error status, per-lane equalization control for lanes 0-15, ACS, multicast, LTR, ARI, and DPC/root-port PIO error handling fields.
- PCIe ESM capability fields: ESM capability list/header/status/control and capability bitmap registers `BIFPLR2_PCIE_ESM_CAP_1` through `BIFPLR2_PCIE_ESM_CAP_7`. These bitmaps enumerate supported ESM data-rate points from 8.0 GT through 28.0 GT in 0.1 GT increments, split across seven 32-bit capability registers.
- Data Link Feature and 16 GT PHY capability fields: DLF capability/status, 16 GT enhanced capability list, 16 GT link capability/status, parity mismatch status registers, and per-lane 16 GT equalization control for lanes 0-15.
- PCIe margining fields: margining enhanced capability list, port capability/status, and lane 0-15 margining control/status registers using the same receiver number, margin type, usage model, and payload layout as the `BIFPLR1` margining lane macros.
- `BIFPLR2` CCIX/ESM fields: CCIX capability list/header/capability/status/required/optional capability registers and the beginning of 20 GT ESM lane equalization controls.

The chunk ends after the complete `BIFPLR2_ESM_LANE_8_EQUALIZATION_CNTL_20GT` block; later 20 GT lane blocks are outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. The macros are passive compile-time constants.

The intended consuming flow is indirect:

1. NBIO 7.7 driver code includes `nbio_7_7_0_offset.h` for register addresses and `nbio_7_7_0_sh_mask.h` for field shifts/masks.
2. Register helpers such as AMDGPU `REG_SET_FIELD`/`REG_GET_FIELD` style macros combine `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants with read-modify-write values.
3. The assembled values are written to NBIO/PCIe configuration registers or used to decode register reads.

Within this range, the constants describe PCIe bridge configuration, capability discovery, link/equalization state, error reporting, ESM data-rate capability, CCIX capability metadata, and per-lane margining/equalization fields. Any branch decisions based on these fields occur in external driver code, not in this header.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state fields that may be read or programmed elsewhere:

- PCI command/status and bridge window registers affect bus mastering, memory/I/O decoding, interrupt behavior, bridge routing windows, and error status reporting.
- PCIe device/link/slot/root fields describe or control payload size, read request size, link width/speed/status, slot events, root error reporting, and second-generation capability bits.
- AER, DPC, and RP PIO fields describe error status, masks, severity, logs, source IDs, and system-error signaling.
- VC, ACS, MC, LTR, ARI, DLF, ESM, CCIX, 16 GT PHY, margining, and equalization fields expose optional PCIe or vendor-specific capability state.
- Per-lane equalization/margining constants map repeated lane-specific hardware state. Their instance suffixes are part of the API because consumers may select lane macros by generated names.

Incorrect values in this header do not corrupt local C memory; they misdescribe hardware bit layouts. The practical failure mode is that consumers preserve, clear, set, or decode the wrong NBIO/PCIe register bits.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and `nbio/nbio_7_7_0_sh_mask.h`, making this header part of the NBIO 7.7 implementation's register API.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` is the matching address header. This chunk only names bit positions and masks; it cannot identify absolute register addresses on its own.
- Common AMDGPU register helpers depend on the exact generated naming convention. Macro spelling is therefore an API contract, not just documentation.
- Similar macro families exist in other NBIO generations, including `nbio_7_2_0_sh_mask.h`, but the values here must be treated as ASIC-specific NBIO 7.7.0 data.
- The visible `BIFPLR1` and `BIFPLR2` blocks are paired with corresponding `cfgBIFPLR1_*` and `cfgBIFPLR2_*` offset macros in the offset header.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit shift or mask error can silently program an unrelated PCIe bridge or capability field.
- Macro names are stable API. Renaming a register or field macro can break token-pasting helpers or generated register access code even when the numeric value is unchanged.
- Repeated lane families must remain aligned. Margining control/status lanes 0-15, equalization lanes 0-15, and ESM lane presets must keep consistent lane suffixes and repeated field layouts.
- Repeated capability bitmap families must remain monotonic and correctly split across registers. The ESM data-rate bits progress through 0.1 GT increments across `BIFPLR2_PCIE_ESM_CAP_1` through `CAP_7`; copy/paste drift would compile but misadvertise link-rate capability.
- Some masks span whole registers, such as BAR/base/limit upper fields and reserved optional-capability fields. Consumers must not assume all masks are narrow feature bits.
- The chunk begins and ends mid generated file. Chunk-local completeness checks need to account for partial register families at both boundaries.
- This is generated hardware-description data. Manual edits risk diverging from the authoritative register database and from the paired offset header.

## Unresolved Cross-Chunk References

- Lines before 19747 contain the start of `BIFPLR1_LANE_13_MARGINING_LANE_STATUS`, including the receiver-number, margin-type, and usage-model status shift macros. This chunk starts at `LANE_13_MARGIN_PAYLOAD_STATUS__SHIFT` and the masks for the same register.
- Earlier lines also contain `BIFPLR1` PCIe bridge, ESM, 16 GT, and lane margining definitions for lanes before the visible lane 13/14/15 tail. Those are needed for a complete `BIFPLR1` map.
- Lines after 22188 continue the `BIFPLR2` 20 GT ESM lane equalization family with lanes 9-15, then continue into 25 GT equalization and later CCIX transaction-control definitions.
- The matching `cfgBIFPLR1_*` and `cfgBIFPLR2_*` offsets, base index macros, and address spaces are outside this chunk in `nbio_7_7_0_offset.h`.
- The actual runtime programming paths for PCIe bridge setup, link management, AER/DPC handling, margining, CCIX, and ESM are outside this chunk. This slice exposes the field metadata but not the policy for when fields are read or written.


### chunk_3cf2197acf5d_0010 lines 22189-24638

# Chunk Research: chunk_3cf2197acf5d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 22189-24638

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register shift/mask header. It contains only preprocessor constants: no functions, structs, storage definitions, or executable statements. The constants define bit shifts and masks for PCIe/NBIO configuration registers, mostly for the `BIFPLR3` port/register block, with truncated neighboring portions of `BIFPLR2` at the beginning and `BIFPLR4` at the end.

The line window contains 2160 `#define` entries. Naming follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Comments beginning with `//BIFPLR...` name the register whose fields follow.
- `// addressBlock: nbio_pcie0_bifplr3_cfgdecp` marks the start of the `BIFPLR3` address block at line 22310.

## APIs And Exports

The exported API is a set of C preprocessor macros consumed by AMDGPU/NBIO code that reads, writes, or decodes MMIO/config-space register fields. This chunk does not define access helpers; it supplies field metadata used by helpers elsewhere, typically by combining register offsets from companion headers with these shift/mask values.

Major exported macro groups visible in this chunk:

- `BIFPLR2_ESM_LANE_*_EQUALIZATION_CNTL_20GT/25GT` and `BIFPLR2_PCIE_CCIX_TRANS_CAP`: tail of the prior BIFPLR2 block, including 20 GT/s and 25 GT/s ESM lane TX preset fields.
- `BIFPLR3_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST, BAR/base/limit, bus-number, bridge-control, interrupt, vendor, subsystem, PMI, and PCIe capability fields.
- `BIFPLR3_DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_STATUS`, slot/root/device/link status 2 fields, including error-enablement, payload/read request sizing, link speed/width, ASPM, clock/power management, and hotplug-related status.
- `BIFPLR3_MSI_*`, `SSID_*`, and `MSI_MAP_*` fields for capability-list and interrupt address/map registers.
- `BIFPLR3_PCIE_VENDOR_SPECIFIC*`, VC, serial-number, AER, secondary PCIe, ACS, multicast, LTR, ARI, DPC, RP PIO, ESM, DLF, 16GT PHY, margining, and CCIX capability fields.
- Repeated per-lane groups for lanes 0-15: base PCIe equalization, 16GT equalization, margining control/status, and 20GT/25GT ESM equalization presets.
- `BIFPLR4_VENDOR_ID`, `BIFPLR4_DEVICE_ID`, and the beginning of `BIFPLR4_COMMAND`: start of the next address block, incomplete within this chunk.

No macro in this chunk invokes another macro, evaluates expressions with side effects, or depends on C type definitions.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. The chunk begins in the middle of the prior `BIFPLR2` lane-equalization series.
2. It completes BIFPLR2 25 GT/s ESM lane definitions and CCIX transaction capability.
3. It opens `nbio_pcie0_bifplr3_cfgdecp` and emits a long ordered list of `BIFPLR3` register field macros, roughly matching PCI/PCIe configuration-space capability layout followed by extended capabilities.
4. It closes the visible `BIFPLR3` material with CCIX/ESM 20 GT/s and 25 GT/s lane preset fields and `BIFPLR3_PCIE_CCIX_TRANS_CAP`.
5. It starts `nbio_pcie0_bifplr4_cfgdecp`, but the `BIFPLR4_COMMAND` group continues beyond line 24638.

Downstream control flow is external: driver code will use these constants in register read/modify/write sequences, feature discovery, link training setup, error handling, or debug/status reporting.

## State And Data Model

This header contributes no mutable software state. It models hardware register state by naming bitfields. Important state domains represented here include:

- PCI configuration identity and command/status state: vendor/device IDs, command enables, status/error bits, class/revision, BIST, BARs, bridge windows, bus numbering, and interrupt pins.
- Power management state: PMI capability, current power state, PME enable/status, data select/scale, B2/B3 and bus power support.
- PCIe link state: link capability/control/status fields, negotiated speed/width, training status, data-link active, ASPM/L0s/L1 limits, clocking, and bandwidth-management flags.
- Error state and reporting policy: AER uncorrectable/correctable status, masks, severities, ECRC capabilities/enables, root error command/source IDs, DPC status/source, RP PIO status/masks/severity/system-error/exception registers, and TLP/header/prefix log registers.
- Lane physical/link-training state: per-lane equalization presets/hints for base PCIe, 16GT, ESM 20GT, and ESM 25GT, plus per-lane margining control/status payloads.
- Extended capability state: vendor-specific, virtual channel, device serial number, ACS list header, multicast, LTR, ARI, DPC, ESM, data-link feature, 16GT PHY, PCIe margining, and CCIX/CCIX ESM.

Field masks vary between 8-bit, 16-bit, and 32-bit register views and use `L` suffixed hexadecimal constants.

## Dependencies

Direct dependencies are minimal:

- The file-level include guard and copyright/license header are outside this chunk but apply to it.
- The macro names are part of a generated register-header set and rely on companion headers for register addresses/offsets. This chunk alone defines field shifts/masks, not where registers live.
- Consumers must know whether a field is read-only, write-one-to-clear, reserved, sticky, side-effecting, or write-sensitive from hardware documentation or higher-level AMDGPU code; this header only supplies masks and offsets.
- The BIFPLR3 block appears structurally parallel to surrounding BIFPLR2 and BIFPLR4 blocks, so generated consistency across chunks matters.

## Risks

- Because these are generated hardware constants, a single wrong shift or mask can silently corrupt register programming or status interpretation. The dense repetitive lane groups make copy/generation errors hard to see in review.
- The chunk begins and ends mid-block. Any per-file merge must preserve neighboring chunks to avoid presenting incomplete `BIFPLR2` and `BIFPLR4` register coverage as complete.
- Several field groups represent error/status registers. Misusing masks for write-one-to-clear or sticky status bits in caller code can accidentally clear diagnostic state, even though the risk is not encoded in this header.
- Repeated names such as `...MASK__SHIFT` and `...MASK_MASK` in AER mask registers are generated from hardware field names and can look redundant. Consumers should not simplify names manually.
- Reserved or capability-list fields are exposed as plain masks; callers need hardware/version checks before assuming support.
- Width assumptions matter: many masks are 32-bit wide (`0xFFFFFFFFL`) while some groups are 8/16-bit views. Code that stores them in too-small integer types may truncate.

## Unresolved Cross-Chunk References

- Lines before 22189 contain the start of the `BIFPLR2` ESM lane 20GT series. This chunk starts after `BIFPLR2_ESM_LANE_8_EQUALIZATION_CNTL_20GT__...DSP...MASK`, so the complete lane-8 register group is split across chunks.
- The full BIFPLR2 address-block declaration and earlier BIFPLR2 PCIe capability context are outside this chunk.
- Lines after 24638 contain the rest of `BIFPLR4_COMMAND` and subsequent BIFPLR4 register groups. This chunk includes only the start of BIFPLR4.
- Companion address/register-offset definitions for these mask macros are outside this file or in other chunks of the generated ASIC register set.
- Any executable users that combine these masks with hardware access helpers are outside this header chunk; this report cannot determine which fields are actively used by AMDGPU paths.


### chunk_3f9ac3e23d15_0011 lines 24639-27082

# Chunk Research: chunk_3f9ac3e23d15_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 24639-27082

## Scope

This chunk is a generated register field shift/mask section for AMD NBIO 7.7.0 PCIe bridge logical root blocks. It starts in the middle of `BIFPLR4_COMMAND`, covers most of the `nbio_pcie1_bifplr4_cfgdecp`-style field definitions, then switches at line 26926 to `addressBlock: nbio_pcie1_bifplr5_cfgdecp` and begins the corresponding `BIFPLR5_*` PCI/PCIe configuration-space definitions. The file exports C preprocessor constants only; there are no functions, structs, inline helpers, storage definitions, or executable statements in this slice.

## APIs And Exported Surface

The exported API is the macro namespace consumed by AMDGPU/NBIO code when extracting or composing hardware register fields. Each register field has a `__SHIFT` macro and a matching `MASK` macro, using the generated naming pattern:

- `BIFPLR4_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR4_<REGISTER>__<FIELD>_MASK`
- `BIFPLR5_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR5_<REGISTER>__<FIELD>_MASK`

The `BIFPLR4` section exposes standard PCI bridge config fields and PCIe capability fields: command/status, revision/class/header/BIST, BARs, subordinate bus numbering, I/O and memory windows, capability pointers, subsystem IDs, PM capability/status, PCIe device/link/slot/root capability and status registers, MSI/SSID/MSI map, vendor-specific capabilities, virtual channel resources, device serial number, AER status/mask/severity/logging, secondary PCIe enhanced capability, ACS/MC/LTR/ARI/DPC/DLF/PHY16GT/margining/CCIX/ESM capability fields, and per-lane equalization/margining definitions.

The `BIFPLR5` section begins the same generated pattern for another bridge/root-port-like block. Within this chunk it includes vendor/device IDs, command/status, revision/class/header/BIST, BARs, subordinate bus numbering, I/O base/limit, secondary status, memory and prefetchable memory windows, upper prefetchable windows, and the first two shift fields of `BIFPLR5_IO_BASE_LIMIT_HI`.

Representative field groups:

- Lines 24639-24788 finish basic `BIFPLR4` PCI bridge config-space masks, including command bits, status bits, class/header/BIST fields, BARs, bus numbering, I/O and memory aperture fields, interrupts, and bridge extension control.
- Lines 24789-25025 define capability-list, power-management, PCIe device/link/slot/root capability and status masks.
- Lines 25026-25234 cover PCIe device/link/slot second-generation fields, MSI and SSID capability fields, vendor-specific capability headers, VC resource controls/status, and device serial number registers.
- Lines 25235-25435 define AER enhanced capability lists, uncorrectable/correctable error status, masks, severity controls, AER control, TLP header logs, root error command/source ID, and TLP prefix logs.
- Lines 25436-25665 cover secondary PCIe capability, lane error status, lane 0-15 base equalization controls, ACS, multicast capability/control/address/block/overlay BAR fields, and LTR fields.
- Lines 25666-25841 define ARI, DPC capability/status/source, root-port PIO status/mask/severity/system-error/exception fields, and PIO header/prefix logs.
- Lines 25842-26279 define ESM enhanced capability list, headers, status/control, and ESM capability bitmaps for advertised data-rate support from 2.5 GT/s through 28.0 GT/s.
- Lines 26280-26408 define Data Link Feature and PHY 16GT capabilities, 16GT link status/parity status, and per-lane 16GT downstream/upstream transmit preset fields.
- Lines 26409-26711 define PCIe margining capability/status and lane 0-15 margining control/status fields.
- Lines 26712-26924 define CCIX capability/header/status fields plus per-lane ESM equalization controls for 20GT and 25GT rates and CCIX optimized TLP format support.
- Lines 26926-27082 begin `BIFPLR5`, mirroring the early PCI bridge config register field masks from `BIFPLR4`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is limited to preprocessor symbol definition. Downstream control flow is external: driver code includes this header and uses the macros with register read/write helpers or field extraction helpers defined elsewhere. The order of definitions reflects hardware register layout, not call order.

## State And Data Model

The only state represented here is hardware register bit layout encoded as constants. The data model is a flat mapping from `(block, register, field)` to a bit offset and bit mask.

Important state categories visible in the chunk:

- PCI command/status state for I/O, memory, bus mastering, error reporting, interrupts, and conventional status flags.
- PCI bridge aperture state for BARs, subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable base/limit, and upper 32-bit window portions.
- PCIe capability state for device control/status, link capability/status, slot capability/control/status, root control/capability/status, and second-generation device/link/slot status.
- Interrupt and capability-chain state through MSI, MSI map, SSID, vendor-specific, VC, ACS, MC, LTR, ARI, DPC, DLF, PHY, margining, CCIX, and ESM enhanced capability headers.
- Error and logging state through AER uncorrectable/correctable status, mask, severity, root command/source, TLP header logs, TLP prefix logs, and root-port PIO logs.
- Per-lane link tuning state for 16 lanes, including PCIe equalization presets, 16GT presets, PCIe margining commands/status payloads, and CCIX/ESM 20GT/25GT presets.

The macros do not indicate access type, reset values, side effects, read-clear behavior, or register addresses. Those are expected to come from sibling offset/default headers and hardware documentation.

## Dependencies

This header slice depends only on the C preprocessor. It has no include statements in the chunk and no direct type or function dependencies. Practical consumers depend on matching register-offset definitions from related generated NBIO 7.7.0 headers, usually files in the same `asic_reg/nbio` family that define register addresses and possibly defaults.

The macro naming is tied to AMDGPU register access conventions. Call sites normally combine these `*_MASK` and `*__SHIFT` constants with register read/modify/write helpers, bitfield extraction helpers, or generated register tables. Correctness therefore depends on the corresponding address macros using the same `BIFPLR4`/`BIFPLR5` block semantics.

## Risks And Edge Cases

- The chunk starts at line 24639 after the `BIFPLR4_COMMAND` shift definitions and the first two command masks. A reviewer using only this chunk would miss `IO_ACCESS_EN` and `MEM_ACCESS_EN` masks and all command shift definitions for that register.
- The chunk ends at line 27082 in the middle of `BIFPLR5_IO_BASE_LIMIT_HI`; the two mask macros appear after the chunk. Any merged report must join the next chunk to avoid treating this register as shift-only.
- The generated names are long and repetitive. Copy/paste or generator drift risks are highest in per-lane groups where each lane should preserve identical field layout but lane-specific macro names.
- Some field names include doubled semantic suffixes such as `*_MASK__..._MASK` for mask-register fields. This is consistent with generated style but can be confused with the macro's own `_MASK` suffix in manual searches.
- `0xFFFFFFFFL` and other `L`-suffixed constants are preprocessor integer constants whose exact signedness can vary by platform ABI. In Linux kernel usage this is normally handled by unsigned register types and masks, but manual arithmetic should avoid sign-extension assumptions.
- The macros define bit positions and masks only. They do not encode whether fields are writable, write-1-to-clear, sticky, reserved, or hardware-owned. Downstream code must use hardware-specific access rules.
- Repeated capability-list fields expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` masks but do not verify that the linked capability chain is valid for a specific ASIC instance.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the opening of `BIFPLR4_COMMAND`, including its comment header, all `__SHIFT` definitions, and `IO_ACCESS_EN`/`MEM_ACCESS_EN` masks immediately preceding line 24639.
- Previous chunks: likely contain the start of the `BIFPLR4` address block and earlier `BIFPLR4_VENDOR_ID`/`BIFPLR4_DEVICE_ID` definitions, needed for a complete per-block summary.
- Next chunk: needed for the completion of `BIFPLR5_IO_BASE_LIMIT_HI` masks beginning at line 27083 and the rest of the `BIFPLR5` capability, AER, ESM, margining, and CCIX sections.
- Sibling generated headers: needed to map these masks to actual register offsets, defaults, instances, and access methods; this chunk only provides bitfield layouts.


### chunk_ae334c94236f_0012 lines 27083-29542

# Chunk Research: chunk_ae334c94236f_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 27083-29542

## Scope

This chunk is a generated-style slice of the NBIO 7.7.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, storage objects, include directives, conditionals, or executable statements are visible in this range.

The visible API surface is made of register-field metadata macros. `REGISTER__FIELD__SHIFT` gives the low bit position for a field, and `REGISTER__FIELD_MASK` gives the corresponding packed bit mask. This range contains 2,155 `#define` entries, including 1,081 shift definitions and 1,111 mask definitions, across 295 visible register or address-block comments.

## APIs And Data Defined

The chunk starts at the final mask definitions for `BIFPLR5_IO_BASE_LIMIT_HI`, then defines most of the `BIFPLR5` PCI/PCIe configuration and extended capability field map:

- Standard PCI configuration and bridge fields: capability pointer, interrupt line and pin, extended bridge control, vendor-specific capability list, subsystem IDs, PCI power-management capability and status/control, PCIe capability, device/link/slot/root control and status, MSI, SSID, and MSI mapping capability fields.
- PCIe virtual-channel and resource fields: VC enhanced capability list, port VC capabilities/control/status, and VC0/VC1 resource capability/control/status fields.
- PCIe AER fields: advanced error reporting capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command, error source ID, and TLP prefix logs.
- PCIe secondary, ACS, multicast, LTR, ARI, DPC, RP PIO, ESM, data-link feature, 16 GT/s PHY, margining, and CCIX capability fields.
- Repeated lane-specific fields for equalization and margining: lane 0 through lane 15 for PCIe secondary equalization, 16 GT/s equalization, margining control/status, and CCIX ESM 20 GT/s and 25 GT/s equalization presets.
- Indirect and scratch register fields after the `nbio_nbif0_bif_bx_*` address blocks: `BIF_BX_PF0_MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, `RSMU_INDEX`, `RSMU_DATA`, `BIF_BX0_PCIE_INDEX/DATA` and `INDEX2/DATA2`, SBIOS and BIOS scratch registers 0-15, RLC/VCE/UVD interrupt control fields, and GFX MMIO register CAM address/remap/control/completion fields.
- Strap fields in `nbio_nbif0_rcc_strap_BIFDEC1`: complete visible definitions for `RCC_STRAP0_RCC_BIF_STRAP0` and `RCC_STRAP0_RCC_BIF_STRAP1`, plus the first part of `RCC_STRAP0_RCC_BIF_STRAP2`.

The largest visible repeated groups are `BIFPLR5_PCIE_ESM_CAP_1` through `BIFPLR5_PCIE_ESM_CAP_7`, which expose bitmaps for ESM data-rate support ranges; `BIFPLR5_PCIE_UNCORR_ERR_*`, which repeat the same AER uncorrectable-error bit layout across status, mask, and severity registers; and the per-lane equalization/margining blocks.

## Control Flow

There is no local runtime control flow. The only ordering is generated register-map order:

1. Continue the `BIFPLR5` PCI bridge/config-space field block from the previous chunk.
2. Walk through PCIe base capabilities and extended capabilities.
3. Define repeated per-lane PCIe equalization and margining field layouts.
4. Enter later NBIO/BIF address blocks for indirect indexes, data ports, scratch registers, interrupts, CAM remapping, and strap registers.
5. End in the middle of the `RCC_STRAP0_RCC_BIF_STRAP2` field definitions.

Runtime control flow lives in AMDGPU NBIO consumers that include this header and combine these masks with register offsets. A typical consuming path reads a register with `RREG32_SOC15` or an indirect PCIe-port accessor, isolates a field with a mask/shift or `REG_GET_FIELD`, modifies it with `REG_SET_FIELD` or explicit bit operations, then writes it back with `WREG32_SOC15` or a matching write helper.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state surfaces that consumers can read or program:

- PCIe configuration state: interrupt routing, power management, device/link/slot/root controls and status, MSI/MSI mapping, virtual channels, LTR, ARI, DPC, ACS, multicast, data-link feature, PHY 16 GT/s, margining, ESM, and CCIX capability fields.
- Error and recovery state: AER correctable and uncorrectable status/masks/severity, root error command/source identifiers, DPC status/error source, RP PIO status/mask/severity/system-error/exception fields, and TLP/header log payloads.
- Low-level NBIO access and firmware communication state: BIF MMIO/RSMU indirect index/data ports, PCIE index/data windows, BIOS/SBIOS scratch registers, and RLC/VCE/UVD interrupt control bits.
- Address-remap/CAM state: GFX MMIOREG CAM address/remap entries 0-7, CAM enable bits, and completion payload registers.
- Strap-derived policy state: PCIe generation disable/kill bits, VGA/BIOS ROM and memory aperture straps, error-ignore straps, reset/link-down behavior, DLF/PHY/margining/slot-power straps, SWUS aperture configuration, and power-break/vlink timing straps.

Because these are compile-time constants, local failure modes are not memory-safety bugs in this file. The practical failure mode is silent hardware misprogramming if a consumer uses a wrong mask, mismatched shift, or macro from a neighboring ASIC family.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes `nbio/nbio_7_7_0_offset.h` and `nbio/nbio_7_7_0_sh_mask.h`. That file uses NBIO register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, and `REG_SET_FIELD`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, supplies the `reg...` address macros for fields defined here. This chunk alone does not include addresses or base indices.
- AMDGPU register-helper macros depend on exact macro spelling. Field helpers expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention and use token pasting to find these constants.
- Neighboring NBIO/NBIF generation headers contain similar names, for example `RCC_STRAP0_RCC_BIF_STRAP2` appears in `nbif_6_3_1_sh_mask.h` with a similar but not identical field set. Consumers must include the ASIC-specific header that matches the offset map.
- The hardware register database or generated source that produced this file is an external dependency. The local C header does not prove access type, reset value, write-one-to-clear semantics, or reserved-bit behavior.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit error in a `SHIFT` or `_MASK` macro can change PCIe link, error-reporting, strap, interrupt, or aperture behavior while still compiling cleanly.
- Shift and mask pairs must stay synchronized. Many fields have identical names across status, mask, severity, control, and lane-instance registers, so copy/paste or generation drift can be hard to detect by inspection.
- Repeated lane blocks must remain aligned by suffix. The lane 0-15 equalization and margining groups expose nearly identical field layouts; an instance-number error would direct consumers to the wrong lane.
- Some macros intentionally cover full 32-bit payloads, such as header logs, TLP prefix logs, scratch registers, CAM completion values, and reserved fields. Consumers must not assume every mask is a narrow field.
- Error registers include status, masking, severity, system-error, and exception surfaces. Confusing those register families can either hide real PCIe faults or escalate nonfatal conditions incorrectly.
- Strap fields can encode boot-time or fuse/ROM strap policy. Runtime writes to strap registers, when supported by hardware, need read-modify-write care to avoid disturbing unrelated strap bits.
- The chunk crosses generated address-block boundaries. Any chunk-local completeness checker must treat the `BIFPLR5` block, indirect BIF blocks, and `RCC_STRAP0` strap block as separate register-map regions.
- This generated-style header should remain synchronized with `nbio_7_7_0_offset.h`. A correct mask applied to an incorrect register offset is still a hardware programming bug.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `BIFPLR5_IO_BASE_LIMIT_HI` heading and its shift definitions. This chunk begins only with the two remaining masks for `IO_BASE_31_16` and `IO_LIMIT_31_16`.
- Earlier lines in the same file define the start of the `BIFPLR5` PCI configuration block, including vendor/device/class/header/base-address fields that precede this slice.
- The chunk ends at line 29542 after `RCC_STRAP0_RCC_BIF_STRAP2__STRAP_SWUS_SEC_LVL_OVRD_EN_MASK`. The remaining `RCC_STRAP0_RCC_BIF_STRAP2` masks continue immediately after the range, including masks for `STRAP_GMI_DNS_SDP_CLKREQ_TOGGLE_DIS`, `STRAP_ACS_MSKSEV_EP_HIDE_DIS`, `STRAP_CFG_PG_FW_INTERLOCK_EXIT_EN`, `RESERVED_BIF_STRAP2`, `STRAP_LTR_IN_ASPML1_DIS`, `STRAP_GFXAZ_POWERSTATE_INTERLOCK_EN`, `STRAP_PWRBRK_DEGLITCH_CYCLE`, `STRAP_PWRBRK_DEGLITCH_BYPASS`, and `STRAP_VLINK_PMETO_LDN_EXIT_BY_LNKRST_DIS`.
- Later chunks continue with `RCC_STRAP0_RCC_BIF_STRAP3` and subsequent strap registers. The full strap policy surface cannot be reconstructed from this chunk alone.
- The file-level license, include guard, earlier NBIO register groups, later register groups, and final `#endif` are outside this requested range.
- Absolute register addresses, base-index information, register access paths, and actual programming sequences are outside this shift/mask chunk and require the matching offset header plus consumer code such as `nbio_v7_7.c`.


### chunk_8414ba7e2443_0013 lines 29543-31998

# Chunk Research: chunk_8414ba7e2443_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 29543-31998

## Scope

This chunk is a generated AMD NBIO 7.7.0 register-field header segment. It contains only preprocessor constants: 2,135 `#define` entries, almost entirely paired `__SHIFT` and `_MASK` macros for register fields. There are no C functions, structs, enums, inline helpers, storage objects, or executable control flow in this range.

The chunk starts in the middle of `RCC_STRAP0_RCC_BIF_STRAP2` mask definitions and ends in the middle of `BIF_CFG_DEV0_RC0_DEVICE_CAP`; adjacent chunks are required for the complete definitions of those two registers.

## API Surface

The public API exposed by this chunk is the macro namespace consumed by AMDGPU/NBIO register access code. Callers use names of the form:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field mask.

Major register families visible here:

- `RCC_STRAP0_RCC_BIF_STRAP*`: BIF-wide strap bits for VLINK timers, ASPM/L1 behavior, power-brake timing, Gen5 enable/disable straps, and PHY 32 GT support.
- `RCC_STRAP0_RCC_DEV0_PORT_STRAP*`: downstream device/port straps for ARI, ACS, AER, DSN, ECRC, Gen2/Gen3/Gen4 capability, latency, payload width, MSI/MSI-X, LTR, OBFF, DPA, ATS/PRI/PASID/TPH, alternate protocol, modified TS, RTR, FLR, hot reset, ACS capability vectors, and SR-IOV/ATS-related fields.
- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP0_RCC_DEV0_EPF1_STRAP*`: endpoint-function straps for physical and virtual function capabilities, device IDs, subsystem IDs, MSI/MSI-X, AER, PASID, ATS, PRI, SR-IOV BAR aperture and VF layout, DPA, FLR, PME, and request retry behavior.
- `RCC_EP_DEV0_0_*`, `RCC_DWN_DEV0_0_*`, and `RCC_DWNP_DEV0_0_*`: endpoint/downstream PCIe control fields for error reporting, hidden config decode, RX/TX behavior, LTR, DPA substates, requester IDs, link speed straps, AER status/timer bits, and downstream link notifications.
- `RCC_DEV0_EPF0_0_*` and `RCC_DEV0_0_*`: RCC device-level controls for invalid SR-IOV access logging, doorbell aperture enable, config aperture sizing, BACO request disable, VDM support, margining parameters, GPUIOV region selection, host VM enable, console IOV mode, peer register/FB aperture mappings, bus/devfn lists, requester ID restore, LTR switch latency, and arbitration.
- `BIF_BX0_*`: BIF bridge block controls for indirect access, bus coherency, reset, MM-to-config access, interrupt behavior, CLKREQ/PERST/PX/power-break pads, feature gates, doorbell handling, frame-buffer access, BACO, address LUTs, HDP flush remap, BIF ring-buffer control, mailbox index, and GPUIOV config size.
- `BIF_BX_PF0_*`: physical-function BIF controls for BME status, atomic error logs, self-ring doorbell GPA aperture, HDP coherency flush/invalidate request and done bits per engine, pending transactions, LUT bypass, mailbox message buffers/control/interrupts, and VM/HV mailbox fields.
- `RCC_DEV0_EPF0_0_GFXMSIX_*`: four GFX MSI-X vector table entries plus pending bit array fields.
- `GDC0_*`: GDC/doorbell controls for SDP ports, MGCG/MGCG clock gating, doorbell ranges for SDMA/IH/VCN/RLC/CSDMA, ATDMA, doorbell fence control, S2A miscellaneous controls, NGDC power-gating controls, and PGMST control.
- `BIF_CFG_DEV0_RC0_*`: root-complex PCI/PCIe configuration-space fields for vendor/device IDs, command/status, revision/class, BARs, bus numbering, IO/memory/prefetch windows, bridge controls, power-management capability/status, PCIe capability header, and the beginning of device capability.

## Control Flow

There is no runtime control flow in this chunk. The generated macros encode bitfield layout data only. Runtime behavior occurs in other source files that combine these masks and shifts with register read/modify/write helpers.

The only structural ordering is declarative:

1. Register block comments identify address blocks, such as `nbio_nbif0_rcc_ep_dev0_BIFDEC1:1`, `nbio_nbif0_bif_bx_BIFDEC1:1`, and `nbio_nbif0_gdc_GDCDEC`.
2. Each register comment is followed by all visible field shift macros, then mask macros.
3. Several repeated register patterns describe arrays or per-engine bitmaps, such as DPA substate power allocation registers, GFX MSI-X vectors 0-3, `NBIF_GFX_ADDR_LUT_0` through `_15`, and HDP flush/invalidate bits for CP0-CP9, SDMA0-SDMA1, and reserved engines.

## State Model

This header declares symbolic views of hardware state; it does not own state. Important state categories represented by the fields include:

- Strap/configuration state: static or early-initialized PCIe feature straps, capabilities, link speed support, endpoint/downstream function capabilities, and SR-IOV layout.
- Error and interrupt state: AER timers and status bits, correctable/non-fatal/fatal/user/misc error interrupt enables/status, atomic unsupported-request logs, doorbell/RAS interrupt status/clear/disable fields, mailbox interrupt enables, and MSI-X pending bits.
- Power-management state: ASPM/L1/LDN timers, PME service timers, DPA substate power allocations, BACO enable/exit timers, clock request pads, power-break pads, GDC power-gating and clock-gating controls.
- Addressing and aperture state: config aperture base/size, XDMA lower/upper bounds, peer FB offsets, doorbell aperture bases/sizes, HDP flush addresses, BAR and bridge window fields, and address LUT entries.
- Virtualization state: GPUIOV region sizing, host VM enable, console IOV mode, VF offsets/strides, PF/VF doorbell/error controls, SR-IOV invalid-access status, BME status, VM/HV mailbox, and per-engine HDP flush/invalidate request bits.
- PCI/PCIe enumeration state: root complex config-space fields for command/status, class/revision, bus numbers, bridge IO/memory windows, PM capability, PCIe capability, and partial device capability.

## Dependencies

This chunk depends on the broader AMD generated register-header convention:

- Register address macros are expected to exist in a companion offset header, likely the matching `nbio_7_7_0_offset.h` or nearby generated NBIO headers.
- Accessor code is expected to use standard AMDGPU bitfield idioms such as applying `_MASK` and `__SHIFT` constants with register reads/writes, but those helpers are outside this chunk.
- Numeric values are hardware ABI data. The correctness contract is with NBIO 7.7.0 register specifications, not with local C logic.
- Address block comments connect these defines to specific NBIO decode blocks. The comments are not machine-enforced, so tooling that reconstructs register maps must parse macro names or companion manifests rather than relying only on comments.

## Risks

- Because this is generated hardware ABI data, any incorrect mask or shift can silently program the wrong hardware field. That is highest risk for control fields that affect reset, power, interrupts, error reporting, SR-IOV/IOV isolation, doorbell apertures, HDP coherency, and PCIe enumeration.
- The chunk contains many repeated patterns. Copy/generation drift in arrays such as MSI-X vectors, LUT entries, DPA substates, and per-engine HDP request/done bitmaps would be hard to detect by ordinary compilation because the macros still type-check as constants.
- Several fields intentionally expose reserved or `RSVD_ENG*` bits. Callers must not treat these as stable feature bits without matching hardware documentation.
- The first and last registers are partial in this line range. A merger that summarizes only this chunk could omit shift definitions for `RCC_STRAP0_RCC_BIF_STRAP2` or later mask/status fields for `BIF_CFG_DEV0_RC0_DEVICE_CAP`.
- Some field names encode policy inversions, such as `*_DIS`, `*_BYPASS`, `*_IGNORE_*`, and clear/status pairs. Register write code must preserve the polarity implied by the name and not assume set means enable.

## Unresolved Cross-Chunk References

- `RCC_STRAP0_RCC_BIF_STRAP2` starts before line 29543. This chunk only contains its trailing masks; the corresponding shifts and earlier masks are in the previous chunk.
- `BIF_CFG_DEV0_RC0_DEVICE_CAP` continues after line 31998. This chunk includes its shift macros and first mask only; the remaining masks and subsequent PCIe config registers are in the next chunk.
- Companion offset/address definitions are not visible in this header segment. Consumers need the matching register offset header to map these field macros to actual MMIO/config-space addresses.
- Runtime users of these macros are outside the chunk. The chunk alone cannot show which fields are actually read, written, preserved across read-modify-write, or treated as write-one-to-clear/status bits by driver code.


### chunk_740d08786749_0014 lines 31999-34416

# Chunk Research: chunk_740d08786749_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 31999-34416

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 register field shift/mask header. It begins in the tail of `BIF_CFG_DEV0_RC0_DEVICE_CAP`, continues through the rest of the visible `DEV0_RC0` PCIe root-complex capability and enhanced-capability field definitions, switches at line 33360 into `addressBlock: nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, and then defines the beginning and much of the PCIe capability space for `DEV1_RC0`.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, control statements, or storage definitions. Each register section is introduced by a `//BIF_CFG_...` comment and then provides paired `__SHIFT` and `_MASK` macros for fields inside that register.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `BIF_CFG_DEV0_RC0_<REGISTER>__<FIELD>__SHIFT`, `BIF_CFG_DEV0_RC0_<REGISTER>__<FIELD>_MASK`, and the analogous `BIF_CFG_DEV1_RC0_...` names.
- `__SHIFT` constants define the low bit position of a field. `_MASK` constants define the raw bit mask for that field. Consumers combine the two with AMD register-field helpers or local bit manipulation code.
- The first six lines are only the mask half of `BIF_CFG_DEV0_RC0_DEVICE_CAP`; the corresponding section header and shift macros are in the previous chunk.
- `DEV0_RC0` coverage in this range includes device/link/slot/root PCIe capability registers, PCIe capability 2 registers, MSI and SSID capability fields, vendor-specific extended capability fields, virtual-channel resource fields, device serial number fields, AER fields, PCIe 8.0 GT/s lane equalization fields for lanes 0-15, ACS fields, data-link feature fields, PCIe 16.0 GT/s PHY capability/control/status fields, 16 GT/s parity mismatch fields, and lane 0-15 margining control/status fields.
- At line 33360 the chunk starts the `DEV1_RC0` address block. Visible `DEV1_RC0` coverage includes PCI config header fields, command/status and bridge-window fields, power-management capability fields, PCIe device/link/slot/root capability fields, PCIe capability 2 fields, MSI and SSID fields, vendor-specific extended capability fields, VC resource fields, device serial number fields, AER status/mask/severity/log/root-error fields, secondary PCIe enhanced capability fields, PCIe link control 3 fields, lane error status, and lane equalization control for lanes 0-5.
- Large full-width data fields use `0xFFFFFFFFL`, including serial number dwords, AER header log dwords, and TLP prefix log dwords.
- Repeated register families intentionally reuse the same field layout across devices and lanes, for example `PCIE_LANE_N_EQUALIZATION_CNTL`, `LANE_N_EQUALIZATION_CNTL_16GT`, and `LANE_N_MARGINING_LANE_{CNTL,STATUS}`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence execution indirectly when included by AMDGPU/NBIO code that reads, writes, or updates NBIO PCIe configuration registers.

The typical consuming flow is:

1. A C source file includes this `*_sh_mask.h` header together with the matching NBIO 7.7.0 offset header.
2. Register access code uses a symbolic register offset and one or more field macros from this header.
3. A value is extracted with a mask and right shift, or prepared by left-shifting and masking a field value.
4. The final value is passed to MMIO or configuration-space read/write/update helpers.

Because this header contributes only field positions and masks, a bad macro changes the behavior of later hardware programming rather than adding local control paths in this file.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe hardware-visible state in NBIO/PCIe root-complex configuration space.
- Device control/status fields cover PCIe error enables, relaxed ordering, extended tags, no-snoop, payload size, read-request size, FLR and transaction status.
- Link and slot fields cover negotiated/current link speed and width, retraining, link disable, common clock configuration, link bandwidth notifications, ASPM/PM controls, hotplug/slot power controls, and data-link active state.
- MSI fields describe message enable/count, 64-bit address capability, per-vector masking, message address/data, and extended data registers.
- AER fields describe correctable and uncorrectable error status, masks, severity policy, ECRC capabilities/enables, header/TLP prefix logging, root error reporting enables, root error status, and source IDs.
- Equalization, 16 GT/s, data-link-feature, and margining fields describe PCIe link training, lane presets, lane error status, parity mismatch reports, SKP OS generation control, margining commands, timing/voltage status, sample reporting method, independent error sampler support, and per-lane payload/status values.

## Dependencies

- This header depends on the matching generated NBIO register offset header for addresses; this chunk defines bit positions and masks but no register offsets.
- Consumers are expected to use AMDGPU/NBIO register helper macros and MMIO/configuration-space accessors that combine offsets with these masks and shifts.
- The field names mirror PCI/PCIe architectural concepts such as PCI command/status registers, PCIe capability registers, MSI capability, Advanced Error Reporting, Access Control Services, Virtual Channels, Data Link Feature, 16 GT/s PHY, and PCIe lane margining.
- The `DEV0_RC0` and `DEV1_RC0` blocks are structurally similar, so code may be generated or token-pasted over a device/root-complex instance prefix.
- The surrounding generated file likely supplies the include guard and additional device/root-complex definitions outside this requested range.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. A wrong shift or mask can silently target the wrong bit in hardware configuration space.
- Shift/mask pairs must remain consistent. For example a field whose shift is `0x10` must have a mask aligned to bit 16; generated consistency checks should validate this across the full file, not just the chunk.
- Prefixes are part of the API. `DEV0_RC0` and `DEV1_RC0` macros may have identical field names and values, but swapping prefixes changes which hardware function or address block a consumer targets.
- Some masks intentionally span multiple bits, such as payload size, link width, physical slot number, VC arbitration table offsets, error message number, and lane margining payloads. Treating every field as boolean would be incorrect.
- Several status registers likely use write-one-to-clear or hardware-updated semantics in consumers, especially PCIe device status, slot status, AER status, lane error status, and root error status. The header does not encode access type, so driver code must know the register semantics elsewhere.
- The line range starts and ends inside register families. Chunk-local completeness checks will see incomplete sections at both boundaries.
- Because this is generated hardware interface data, manual edits carry high regression risk and should be avoided unless they match an authoritative register database update.

## Unresolved Cross-Chunk References

- The `BIF_CFG_DEV0_RC0_DEVICE_CAP` section starts before line 31999; this chunk only contains the final visible mask macros for that register.
- The previous chunk is needed to confirm all `DEVICE_CAP` shift macros and early masks for `DEV0_RC0`.
- The next chunk is needed for the remainder of `BIF_CFG_DEV1_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`, additional `DEV1_RC0` lane equalization registers, and any later `DEV1_RC0` enhanced capabilities.
- Register offsets for all fields are outside this chunk and must be resolved from the corresponding NBIO 7.7.0 offset header.
- Runtime semantics such as access type, reset values, write-one-to-clear behavior, and which driver paths program these fields are not represented in this mask header.


### chunk_0d14545f2c5c_0015 lines 34417-36877

# Chunk Research: chunk_0d14545f2c5c_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 34417-36877

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header region. It contains preprocessor constants only: each register field is exposed as a `#define` pair or set of pairs using the naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no C functions, structs, enums, storage definitions, or runtime branches in this slice. The effective API is the macro namespace consumed by AMDGPU/NBIO register access helpers elsewhere.

## Register API Surface

The slice starts in the middle of `BIF_CFG_DEV1_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`, then completes the tail of the `BIF_CFG_DEV1_RC0` PCIe extended-capability block:

- 8 GT/s per-lane equalization control for lanes 6-15, with downstream/upstream TX preset and RX preset hint fields.
- ACS extended capability/list, ACS capability, and ACS control fields for source validation, translation blocking, P2P redirect, upstream forwarding, egress control, and direct translated P2P.
- Data Link Feature capability/status fields, including local/remote DLF-supported bitsets and DLF exchange/valid bits.
- 16 GT/s PHY capability list, reserved link cap/control, link status, parity mismatch status, per-lane 16 GT/s equalization presets, and PCIe margining cap/status/control/status fields for lanes 0-15.

The main body of the chunk defines the full `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` address block for `BIF_CFG_DEV2_RC0`. It mirrors PCI/PCIe root-complex configuration-space layout:

- Conventional PCI identity/configuration: vendor/device ID, command/status, class/revision/interface, cache/latency/header/BIST, BARs, bridge bus numbers, IO/memory/prefetch windows, ROM base, interrupt line/pin, bridge control, and extended bridge control.
- Power-management capability and status/control fields.
- PCIe capability registers: device/link/slot/root capabilities, controls, and statuses, including link speed/width, ASPM, common clock, retrain, bandwidth notification, slot power/attention/presence, PME, error reporting, FLR, atomic ops, LTR/OBFF, 10-bit tags, end-to-end TLP prefixes, and emergency power reduction.
- MSI and SSID capabilities, MSI address/data registers, MSI map capability, and vendor-specific PCIe capability fields.
- Virtual Channel capability/control/status for port VC, VC0, and VC1 resources.
- Device serial number and Advanced Error Reporting capability fields, including uncorrectable status/mask/severity, correctable status/mask, AER capability/control, header log, root error command/status, error source ID, and TLP prefix logs.
- Secondary PCIe capability, Link Control 3, lane error status, 8 GT/s lane equalization controls for lanes 0-15, ACS/DLF/16 GT/s capabilities, 16 GT/s per-lane equalization, and PCIe margining controls/status for lanes 0-15.

The next address blocks expose BIF bridge/index and system registers:

- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF1 MM index/data/index-high fields, including index and write-enable bits.
- `nbio_nbif0_bif_bx_SYSDEC`: PCIE indirect index/data pairs, SBIOS scratch registers 0-3, BIOS scratch registers 0-15, RLC/VCE/UVD interrupt-control bits, and graphics MMIO register CAM address/remap/control/completion registers.

The chunk ends in the beginning of `nbio_nbif0_rcc_strap_BIFDEC1:1`:

- Complete `RCC_STRAP1_RCC_BIF_STRAP0` masks for strap pins and BIF behavior such as Gen3/Gen4 disable, VGA disable, BIOS ROM enable, PX capability, MSI payload behavior, error ignore controls, P2P passing, bus-number checking, big APU mode, and link-down reset.
- Partial `RCC_STRAP1_RCC_BIF_STRAP1` definitions through `STRAP_BIF_SLOT_POWER_SUPPORT_EN_MASK` at the chunk boundary.

## Control Flow

There is no executable control flow in this chunk. Consumers include this header and use the macros to construct read/modify/write masks against memory-mapped or config-space register addresses defined in companion `*_offset.h` headers. The only ordering visible here is generated register order by address block and register name.

Repeated per-lane groups are mechanically structured. For 8 GT/s equalization, each lane uses the same field layout: downstream TX preset at shift `0x0`, downstream RX preset hint at `0x4`, upstream TX preset at `0x8`, and upstream RX preset hint at `0xc`. For 16 GT/s equalization, each lane uses downstream-port and upstream-port TX preset nibbles. For margining, each lane has paired control/status registers with receiver number, margin type, usage model, and margin payload fields.

## State and Data Semantics

This file defines symbolic access to hardware state; it does not own that state. Important state classes visible in the chunk are:

- PCI/PCIe configuration state for DEV2 root-complex function 0, including bus numbering, bridge apertures, command bits, MSI routing, and capability-list links.
- Link training/equalization state for 8 GT/s and 16 GT/s operation, including link status, equalization phases, parity mismatch status, and per-lane preset controls.
- Error state and policy for PCIe AER, including correctable/uncorrectable status, masks, severity, root error command/status, and captured header/TLP-prefix logs.
- ACS, VC, DLF, and margining capability/control/status state.
- BIOS/SBIOS scratch state and indirect register access selectors/data registers.
- Interrupt state/control bits for RLC, VCE, and UVD command completion, hang recovery, FLR-needed conditions, VM-busy transitions, and UVD instance selection.
- Graphics MMIO register CAM mapping state through CAM address, remap address, enable, and completion-value masks.
- Strap-derived hardware configuration state in RCC strap registers.

Most masks are 8-, 16-, or 32-bit register subfields represented with `L`-suffixed integer constants. Several fields are full-width `0xFFFFFFFFL` pass-through masks for scratch, BAR, log, or reserved registers.

## Dependencies

The macros depend on the C preprocessor and on downstream code using matching register offsets and accessors. Their practical dependencies are:

- Companion generated NBIO address/offset headers for actual register addresses.
- AMDGPU/NBIO code that applies these masks with register read/write helpers.
- PCIe architectural semantics for capability, AER, ACS, VC, DLF, 8 GT/s/16 GT/s equalization, and lane margining fields.
- Hardware generation consistency: these constants are specific to `nbio_7_7_0` and should not be mixed with other ASIC register tables.

This chunk introduces no include dependencies and has no local compile-time guards of its own.

## Risks and Review Notes

- Because this is generated hardware ABI data, manual edits are high risk. A wrong shift or mask can silently program the wrong hardware field.
- The chunk begins and ends mid-register-family. `BIF_CFG_DEV1_RC0_PCIE_LANE_5_EQUALIZATION_CNTL` is incomplete at the start, and `RCC_STRAP1_RCC_BIF_STRAP1` is incomplete at the end. Any merged analysis must stitch those groups to adjacent chunks.
- DEV1 and DEV2 contain many repeated lane fields. Copy/paste or generator drift would be hard to spot by inspection; validation should compare against the authoritative register database, not only local pattern matching.
- Fields named `*_MASK_MASK`, especially in AER mask registers, are mechanically correct under the generator naming convention but visually easy to confuse with duplicated suffix errors.
- Some registers are declared `RESERVED` with full-width masks. Downstream code should not infer writable behavior from the presence of a mask alone.
- Strap fields describe reset/fuse/ROM-derived configuration and may be read-only or timing-sensitive depending on hardware. The header does not encode access permissions.

## Unresolved Cross-Chunk References

- Lines before 34417 contain the earlier DEV1 PCIe configuration and the start of `BIF_CFG_DEV1_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`; this chunk only includes the final three mask defines for lane 5 and then lanes 6-15.
- Lines after 36877 continue `RCC_STRAP1_RCC_BIF_STRAP1` and later strap registers; the complete strap1 mask set is not visible here.
- Register offsets, access permissions, reset values, and semantic enumerations are not present in this `*_sh_mask.h` chunk and must be resolved from companion generated headers or AMD register specifications.
- Runtime users of these macros are not visible in this slice; usage patterns such as whether fields are read-only, write-one-to-clear, latched, or protected require cross-reference into AMDGPU NBIO/PCIe code and hardware documentation.


### chunk_fdd5a32b3ebf_0016 lines 36878-39278

# Chunk Research: chunk_fdd5a32b3ebf_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 36878-39278

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It contains C preprocessor constants for register bitfield positions and bit masks, not executable C code. The range starts at the tail of `RCC_STRAP1_RCC_BIF_STRAP1` mask definitions, covers a large set of `RCC_STRAP1`, `RCC_EP_DEV0_1`, `RCC_DWN_DEV0_1`, `RCC_DWNP_DEV0_1`, `RCC_DEV0_1`, `BIF_BX1`, and `BIF_BX_PF1` bitfields, and ends mid-definition of `RCC_STRAP2_RCC_DEV0_PORT_STRAP2`.

The visible address blocks are:

- Existing `nbio_nbif0_rcc_strap_rcc_strap_internal` content for `RCC_STRAP1_*`, continuing from the previous chunk.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1` for endpoint-side PCIe control, interrupt, DPA, PME, TX/RX, error, and link-speed fields.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` for downstream-port PCIe fields.
- `nbio_nbif0_rcc_dev0_BIFDEC1` for RCC device-level error, BACO, reset, GPU IOV, bus, configuration aperture, XDMA, bus number, peer aperture, link, requester ID, LTR, and arbitration fields.
- `nbio_nbif0_bif_bx_BIFDEC1` for BIF/BX global fields including resets, interrupts, doorbells, BACO timers, address LUT entries, VF enable/status bitmaps, ring buffer registers, mailbox index, GPUIOV sizes, and pad controls.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1` for PF1 BME/atomic error logging, doorbell GPA aperture, HDP coherency flush/invalidate controls, GPU HDP request/done bitmaps, PF mailbox buffers/control/interrupts, and VMHV mailbox fields.
- A new `nbio_nbif0_rcc_strap_rcc_strap_internal` section for `RCC_STRAP2_*` begins near the end of the range.

## APIs And Data Defined

- The public API surface is 2,151 `#define` constants. They are named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Within this range there are 1,080 visible shift constants and 1,071 visible mask constants. The imbalance is caused by chunk boundaries: the chunk starts with mask-only tail lines from `RCC_STRAP1_RCC_BIF_STRAP1` and ends before all masks for `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` appear.
- Shift values encode the least-significant bit of each field. Mask values encode the field width and position, usually as 32-bit hex literals with `L` suffixes.
- The constants are compile-time register-field metadata used by AMDGPU/NBIO register access helpers and token-pasting macros. They do not define functions, structs, enums, storage, or inline helpers.

Major visible register-field families include:

- `RCC_STRAP1_RCC_BIF_STRAP2` through `RCC_STRAP1_RCC_BIF_STRAP6`: PCIe switch/upstream strap behavior, indirect access disable bits, link-down DMA-drop policy, ASPM/LTR and power-break timing, VLINK timers, software aperture control, emergency power reduction, and Gen5/32GT enable straps.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP*`: device 0 port capability straps for ARI/ACS/AER, device/subsystem IDs, payload and link-width support, modified TS and alternate protocol capabilities, ECRC/ECN/extended tags, latency fields, link bandwidth notifications, LTR/OBFF/PM/atomic support, equalization presets, slot power limits, interrupt/message configuration, reset timing, bus/device/function numbering, MSI/MSI-X/PASID/PRI/ACS capabilities, DLF, VC, and other PCIe capability fields.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*`: endpoint function strap fields for PF/VF-related capability exposure, BAR sizing/prefetchability, FLR, IDO, ATS/PASID/PRI, SR-IOV, MSI/MSI-X, requester IDs, link and latency behavior, and miscellaneous endpoint configuration.
- `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, and `RCC_DWNP_DEV0_1_*`: active PCIe endpoint/downstream control and status fields such as config-space access controls, BAR/page sizes, PME, DPA substates, LTR message fields, interrupt masks/status, ECRC, link-speed control, RX/TX control, error masks, and poison/error handling.
- `RCC_DEV0_1_*`: device-level NBIO/RCC fields for resets, BACO control, VM/GPUIOV address regions, console IOV offsets/strides, peer register and framebuffer apertures, config aperture sizing, XDMA addresses, feature gates, bus-number capture/list controls, dev/function lists, link control, LTR switch control, and memory-hub arbitration.
- `BIF_BX1_*`: bridge/interconnect fields for bus control, resets, interrupt routing, CLKREQ and pad controls, feature gating, doorbell routing/interrupt controls, VF MMIO/doorbell/framebuffer enable and status bitmaps, BACO timers, LUT controls and entries, remap flush controls, ring buffer base/pointers, mailbox index, GPUIOV config sizes, and PCIe pad control.
- `BIF_BX_PF1_*`: per-PF fields for BME/atomic error status and clear bits, self-ring doorbell GPA aperture, HDP coherency flush/invalidate control, engine-indexed GPU HDP flush/invalidate request and done bitmaps, transaction-pending status, LUT bypass, mailbox transmit/receive dwords, mailbox handshakes, mailbox interrupt enables, and compact VMHV mailbox data/valid/ack fields.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP0` through the beginning of `RCC_STRAP2_RCC_DEV0_PORT_STRAP2`: a second strap set begins with device 0 port identity/capability fields that mirror earlier `RCC_STRAP1` port straps.

## Control Flow

There is no runtime control flow in this chunk. The content is preprocessor data.

The typical consuming flow is indirect:

1. Driver code includes generated NBIO offset and shift/mask headers for the target ASIC generation.
2. Register accessor macros paste a register and field name into `*_MASK` and `*__SHIFT` symbols.
3. Helper code reads a 32-bit MMIO register value, applies the mask and shift to extract a field, or constructs an update value by shifting and masking.
4. The resulting register access affects PCIe/NBIO behavior such as strap-derived capability exposure, link controls, error handling, doorbells, HDP flush/invalidate requests, VF aperture enablement, and mailbox handshakes.

Because the macros are used by token-pasting register helpers, the exact names are part of the API. A field name typo can be as harmful as an incorrect numeric mask because consumers may fail to compile or silently use the wrong field if a similarly named macro exists.

## State And Data Effects

- The chunk itself owns no mutable state and performs no I/O.
- Its constants describe mutable hardware state exposed through NBIO/RCC/BIF registers.
- Strap fields describe configuration state that is usually latched from fuses, ROM straps, or hardware strap sources and then reflected to driver-visible registers.
- Endpoint/downstream control fields describe state for PCIe capabilities, link management, error masking, ECRC behavior, PME/DPA behavior, request IDs, and link-speed control.
- Device-level `RCC_DEV0_1_*` fields describe state for reset/BACO, GPU IOV, peer apertures, bus numbering, config aperture sizing, XDMA address windows, LTR, and arbitration.
- `BIF_BX1_VF_*` enable/status bitmaps expose per-VF state across up to 31 visible VF bits for register writes, doorbells, and framebuffer access.
- `BIF_BX_PF1_GPU_HDP_*` request/done fields expose per-engine flush/invalidate state for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engine bits up to bit 31.
- Mailbox fields describe handshaking state through data dwords, valid bits, ack bits, interrupt enables, and VMHV transmit/receive nibbles.

## Dependencies

- This header depends on the matching NBIO 7.7.0 offset header for register addresses. The constants here only describe fields within registers, not the register locations.
- Consumers depend on AMDGPU register helper macros that combine offset constants with these `*_MASK` and `*__SHIFT` constants for field extraction and update.
- The field naming convention depends on generated ASIC register databases. Register families and field names should be treated as hardware ABI, not hand-designed local names.
- The RCC strap constants depend on the surrounding strap groups outside this chunk for complete device strap coverage. `RCC_STRAP1_RCC_BIF_STRAP1` begins before the chunk, and `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` continues after it.
- Runtime meaning also depends on PCIe/NBIO hardware semantics documented outside this source file. For example, whether a field is read-only status, write-one-to-clear, strap-only, or normal R/W cannot be proven from masks alone.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit error in a mask or shift can redirect a field update to an adjacent PCIe/NBIO control bit.
- Every complete field should have a coherent pair: `__SHIFT` gives the low bit and `_MASK` should cover the same bit range. Chunk-local validation must allow incomplete pairs at the requested range boundaries.
- Repeated register shapes are intentional. Examples include VF enable/status bitmaps, HDP request/done bitmaps, DPA substate allocation registers, peer aperture high/low pairs, and LUT entries. Duplicate widths or values inside these families are not automatically suspicious.
- Several fields look like status/clear pairs, such as BME and atomic error log fields with `CLEAR_*` masks. Incorrect writes to these fields may clear hardware diagnostics or fail to clear sticky error state.
- Doorbell, VF, GPUIOV, and mailbox fields affect virtualization and host/GPU communication paths. Mask mistakes in these areas can expose or block guest access, route interrupts incorrectly, or break PF/VF coordination.
- Strap fields advertise PCIe capabilities such as ACS, AER, ATS, PASID, PRI, MSI-X, SR-IOV, link width, payload size, and power management. Incorrect definitions can make the driver interpret unsupported capabilities as present or hide supported ones.
- The generated suffix convention is inconsistent by design: shifts use `__FIELD__SHIFT`, masks use `__FIELD_MASK`. Consumers that synthesize names must preserve that convention exactly.

## Unresolved Cross-Chunk References

- Lines before 36878 contain the earlier `RCC_STRAP1_RCC_BIF_STRAP1` shift definitions and lower mask definitions. This chunk only sees its final five masks.
- Lines after 39278 contain the remaining masks for `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` and later `RCC_STRAP2` groups. The visible `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` field list is incomplete in this chunk.
- The include guard, top-of-file license, and earlier generated register families are outside this chunk, so full-header syntactic context is not visible here.
- The matching offset definitions for these register names are outside this chunk and must be consulted to resolve MMIO addresses.
- Driver call sites that read, write, or update these masks are outside this chunk. This report infers usage from generated AMDGPU register-header conventions, not from local executable code.
- Hardware access attributes such as read-only, write-one-to-clear, strap-latched, or reserved behavior cannot be verified from this shift/mask slice alone.


### chunk_fd8b960089aa_0017 lines 39279-41655

# Chunk Research: chunk_fd8b960089aa_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 39279-41655

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for RCC strap and RCC decode register fields. There are no functions, structs, calls, branches, loops, allocations, locks, or direct register reads/writes in this range.

The range starts in the middle of `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` mask definitions, covers the rest of the `nbio_nbif0_rcc_strap_rcc_strap_internal` address block visible here, and crosses at line 41641 into `nbio_nbif0_rcc_dev0_RCCPORTDEC`. It ends inside the `RCC_DEV0_2_RCC_BUS_CNTL` field definitions.

## Exported APIs and Macro Families

- The public API is the macro namespace. Each hardware field is represented as a shift macro and a mask macro, for example `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` through `RCC_STRAP2_RCC_DEV0_PORT_STRAP13` define Dev0 downstream/root-port strap fields. Visible fields include PCIe error reporting, extended format/tag support, VC count, Gen2/Gen3/Gen4/Gen5 capability and compliance, L0s/L1 latency encodings, link bandwidth notification, LTR, max payload, MSI, completion timeout, OBFF, equalization presets for 8/16/32 GT links, power-management support, atomic routing, ACS, MSI map, SSID, CRS, RTM presence detection, 10-bit tags, target link speed, port/bus/device/function numbering, power-budget data, vendor ID, modified TS/precode fields, and AER ECRC flags.
- `RCC_DEV1_PORT_STRAP0` through `RCC_DEV1_PORT_STRAP13` and `RCC_DEV2_PORT_STRAP0` through `RCC_DEV2_PORT_STRAP13` repeat the port-strap layout for Dev1 and Dev2, without the `RCC_STRAP2_` prefix in the register macro names. They expose the same categories of PCIe capability, identity, latency, equalization, ACS, atomic, power-budget, and target-speed strap state for additional RCC devices.
- `RCC_STRAP2_RCC_BIF_STRAP0` through `RCC_STRAP2_RCC_BIF_STRAP6` define broader BIF/NBIF strap fields. These cover Gen3/Gen4/Gen5 disable/kill pins, VGA and ROM straps, memory aperture sizing, PX capability, MSI first-BE behavior, error-ignore controls, PME compliance, fuse/ROM strap validity, write disable, margining readiness/software mode, SWUS aperture settings, HW/SW revision low bits, link-reset behavior, DLF/16GT/32GT enablement, power/interlock behavior, indirect-access disable controls, LTR/ASPM handling, power-brake timers, VLINK timers, SMN error response controls, emergency power reduction, and register protection disable.
- `RCC_STRAP2_RCC_DEV0_EPF0_STRAP0` through `RCC_STRAP2_RCC_DEV0_EPF0_STRAP18` define endpoint-function straps for Dev0 function 0. They include device/revision identity, function enable, legacy type, D1/D2 support, subsystem IDs, PASID/AER/ACS/VC/MSI/MSI-X/DPA capabilities, poisoned advisory nonfatal, power enable, function-level reset, PME support, interrupt pin, auxiliary power, aperture enable/prefetchability/type/size, class code, vendor ID, VF BAR sizing, GPU IOV BAR mapping and counts, and dummy function controls.
- `RCC_STRAP2_RCC_DEV0_EPF1_STRAP0` through `RCC_STRAP2_RCC_DEV0_EPF1_STRAP7` define the same endpoint-function strap categories for Dev0 function 1, including PASID, AER, ACS, MSI/MSI-X, DPA, VC, FLR, PME, interrupt pin, aperture controls, ATS, and virtual-function count.
- `RCC_DEV0_EPF2_STRAP*` through `RCC_DEV0_EPF7_STRAP*` define endpoint-function straps for Dev0 functions 2-7. The visible subsets vary by function, but they generally include identity, capability enables, interrupt/MSI/MSI-X, FLR/PME/aux-power, aperture enables and prefetchability, class code, vendor ID, and sparse placeholder comment blocks for unpopulated straps.
- `RCC_DEV1_EPF0_STRAP*` and `RCC_DEV1_EPF1_STRAP*` provide endpoint-function straps for Dev1 functions 0-1, while `RCC_DEV1_EPF2_STRAP*` through `RCC_DEV1_EPF5_STRAP*` appear as comment-only placeholders in this line range.
- `RCC_DEV2_EPF0_STRAP*` through `RCC_DEV2_EPF2_STRAP*` provide endpoint-function straps for Dev2 functions 0-2, with similar identity, PASID/AER/ACS/DPA/VC/MSI/MSI-X, power, FLR/PME, aperture, class-code, and vendor-ID fields.
- `RCC_DEV0_2_RCC_VDM_SUPPORT` begins the next address block and exposes VDM routing/support bits for MCTP, AMPTP, other VDM traffic, route-to-root-complex checks, and broadcast routing checks in RC mode.
- `RCC_DEV0_2_RCC_BUS_CNTL` starts at the end of the chunk. Only early shift definitions are fully visible in this range, including PMI I/O/memory/bus-master disable controls, upstream/downstream PMI disable variants, root error logging, host poisoned completion logging, downstream completion-abort/unsupported-request error signaling controls, and private payload/read-request sizing fields.

## Control Flow and Programming Model

This chunk has no executable control flow. The programming model is encoded by the naming convention:

- Driver code can compose a register value by shifting a field value by its `__SHIFT` constant and masking with the corresponding `_MASK` constant.
- Driver code can extract a field by masking a register value and shifting it back by the paired `__SHIFT` value.
- Port strap fields are likely consumed during early NBIO/RCC configuration or hardware initialization to advertise PCIe root/downstream-port capabilities, link-speed support, link latency, error handling, ACS/ARI/ATS/PASID-related behavior, and power-management features.
- Endpoint-function strap fields are likely consumed when constructing PCI configuration-space behavior for physical functions and virtualized endpoint functions.
- BIF strap fields define global NBIF/RCC behavior that affects link generation availability, aperture behavior, error filtering, power/link reset interlocks, register protection, and SMN response behavior.
- The `RCC_DEV0_2_*` decode registers imply a different runtime control surface from the strap block, but this chunk only reaches the first VDM support register and the beginning of bus-control fields.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible state categories include:

- PCIe capability strap state: Gen2/Gen3/Gen4/Gen5 support, target link speed, max link width, max payload, 8/16/32 GT equalization presets, no-equalization-needed support, transmitter precoding, modified TS support, L0s/L1 latency encodings, LTR, OBFF, DLF, 10-bit tags, RTM presence, CRS, VC, ARI, ATS, PASID, ACS, atomic operations, MSI/MSI-X, DPA, AER, ECRC, DSN, and PME.
- PCI identity strap state: device IDs, vendor IDs, subsystem IDs, class-code bytes, revision IDs, root-port bus/device/function numbering, endpoint-function enables, legacy device-type flags, interrupt pins, and auxiliary-power support.
- Power and aperture strap state: power-budget data bytes, D1/D2 support, power enable, power management support, slot/power support, emergency power reduction, power-brake debounce/status timers, aperture enables, aperture prefetchability/type/size fields, SWUS aperture behavior, VF BAR sizing, and IOV BAR mapping/count controls.
- Error and isolation state: poisoned advisory nonfatal behavior, completion abort/unsupported-request controls, SMN error-status mask enables, internal error enable, ECRC generation/checking, ACS subfeatures, endpoint/message/payload/TC error-ignore controls, register protection disable, and root/host error logging controls in the partially visible bus-control register.
- Virtualization and function topology state: per-device and per-function strap families for Dev0-Dev2, multiple endpoint functions per device, VF count/bar sizing controls, dummy function enables, MSI map, SSID, and GPU IOV aperture mapping.
- VDM/RCC decode state at the chunk tail: MCTP/AMPTP/other VDM support and route-check behavior for Dev0_2, plus the first bus-control disable/logging/sizing fields.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and AMD's generated ASIC register naming convention. It must be paired with companion NBIO 7.7.0 offset/base-index headers that define the actual register addresses for the named strap and RCCPORTDEC registers.

Expected consumers are AMDGPU NBIO, PCIe, SR-IOV/virtualization, power-management, and register-access code that combine register offsets with these masks and shifts. This chunk does not define reset defaults, legal enumerated values, access permissions, write-one-to-clear behavior, fuse/ROM strap precedence, lock ordering, power sequencing, polling timeouts, or whether a field is read-only, write-only, sticky, side-effecting, PF-only, VF-visible, or sampled only at reset.

## Risks

- The chunk starts mid-register. Only the tail of `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` is visible; earlier shift definitions and the register comment are in the previous chunk.
- The chunk ends mid-register. `RCC_DEV0_2_RCC_BUS_CNTL` has only shift definitions through `PRIV_MAX_READ_REQUEST_SIZE`; its masks and any later fields continue after line 41655.
- The address-block transition at line 41641 is important. The preceding `RCC_STRAP2_*` and `RCC_DEV*_STRAP*` macros describe strap bit layouts, while the following `RCC_DEV0_2_*` macros describe RCCPORTDEC runtime/decode registers.
- Similar register families are repeated across Dev0, Dev1, Dev2, and endpoint functions F0-F7, but not every function exposes an identical subset. Code generation or manual use that assumes uniform function layouts can reference nonexistent or semantically different fields.
- Some names differ by prefix even when the layout is parallel, for example `RCC_STRAP2_RCC_DEV0_PORT_STRAP*` versus `RCC_DEV1_PORT_STRAP*` and `RCC_DEV2_PORT_STRAP*`. Consumers must use the exact ASIC-specific macro name for the target register.
- Many fields control PCIe capability advertisement, link speed/equalization, BAR/aperture decode, SR-IOV/IOV topology, ACS/PASID/ATS, MSI/MSI-X, and error reporting. Incorrect masks or shifts can corrupt adjacent fields and produce link-training failures, wrong PCI configuration-space exposure, broken VF aperture sizing, or misreported isolation/error capabilities.
- High-bit masks such as `0x80000000L` and wide masks such as `0xFFFF0000L` are `L`-suffixed constants. Downstream code should treat them as unsigned register bitfields to avoid signedness surprises on platforms where `long` handling matters.
- Placeholder comment-only blocks, especially for some Dev1 endpoint functions, indicate absent generated fields in this range. A merged report should distinguish intentionally empty generated blocks from missing research coverage.

## Unresolved Cross-Chunk References

- Lines before 39279 are required to reconstruct the full `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` block and the start of the `nbio_nbif0_rcc_strap_rcc_strap_internal` address block.
- Lines after 41655 are required to complete `RCC_DEV0_2_RCC_BUS_CNTL` masks and any remaining fields in the `nbio_nbif0_rcc_dev0_RCCPORTDEC` address block.
- Companion NBIO 7.7.0 offset/base-index headers are required to map these shift/mask macros to concrete register offsets and instances.
- Driver sources outside this generated header are required to determine which strap fields are read by software versus sampled by hardware only, valid value encodings, reset defaults, fuse/ROM override precedence, PF/VF visibility, and required sequencing for link, power, SR-IOV, ACS/PASID/ATS, AER, VDM, and RCC bus-control programming.


### chunk_634793c9949a_0018 lines 41656-44060

# Chunk Research: chunk_634793c9949a_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 41656-44060

## Scope

This chunk is a generated-style C preprocessor API surface for NBIO 7.7.0 register bitfields. It contains no executable functions, structs, or inline helpers. The public interface is a long sequence of `#define` constants using the common AMD register naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the least significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the masked bit range for the same field.
- Comment lines mark register names and `addressBlock` group boundaries.

The chunk starts in the middle of `RCC_DEV0_2_RCC_BUS_CNTL`, after its register comment and first two shift definitions. It ends in the middle of `SMN_MST_EP_CNTL5`, before the remaining shift and mask definitions.

## APIs And Register Groups

### RCC DEV0/DEV1/DEV2 Root Complex Control

The chunk covers most of the `RCC_DEV0_2` control block and full analogous `RCC_DEV1` and `RCC_DEV2` blocks:

- `RCC_*_RCC_BUS_CNTL`: PMI disable bits for IO, memory, and bus mastering in upstream/downstream directions; root error logging; poisoned completion logging; downstream primary/secondary completion abort and unsupported request error handling; private max payload and max read request size fields.
- `RCC_*_RCC_FEATURES_CONTROL_MISC`: CRS return, ATC PASID unsupported request behavior, ignore controls for translated memory/page/invalidation unsupported requests, MSI/MSI-X pending clearing behavior, BME pending packet checks, PSN payload checking, ECRC device error reporting, and host poison flag chain checking.
- `RCC_*_RCC_DEV0_LINK_CNTL` and `RCC_*_RCC_CMN_LINK_CNTL`: link down entry/exit, PME blocking in L0s/L1/link-down, L1 idle DMA checking, and virtual link L1 LTR timing.
- `RCC_*_RCC_EP_REQUESTERID_RESTORE`: endpoint requester ID bus/device restore fields.
- `RCC_*_RCC_LTR_LSWITCH_CNTL`: link switch latency value.
- `RCC_*_RCC_MH_ARB_CNTL`: multi-host arbitration mode and fixed priority.
- `RCC_*_RCC_MARGIN_PARAM_CNTL0/1`: PCIe margining capabilities, timing/voltage step counts, offsets, sampling rates, lane count, and sample count.
- `RCC_DEV1_RCC_VDM_SUPPORT` and `RCC_DEV2_RCC_VDM_SUPPORT`: VDM support bits for MCTP, AMPTP, other VDMs, and root-complex-mode route checks. The analogous `RCC_DEV0_2_RCC_VDM_SUPPORT` block begins before this chunk.

The DEV1 and DEV2 blocks are structurally parallel to DEV0, with mostly identical field semantics under device-specific macro prefixes.

### Endpoint PCIe Blocks

Address blocks `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_ep_dev1_RCCPORTDEC`, and `nbio_nbif0_rcc_ep_dev2_RCCPORTDEC` expose endpoint-side PCIe field definitions:

- Scratch and reserved registers: full 32-bit scratch/reserved masks.
- `EP_PCIE_CNTL`, `EP_PCIE_RX_CNTL`, and `EP_PCIE_RX_CNTL2`: unsupported request reporting/ignore controls, malformed atomic operation handling, LTR invalid PASID behavior, posted request relaxed ordering, PME TLP source selection, error completion filters, poison filtering, and completion handling.
- `EP_PCIE_INT_CNTL` and `EP_PCIE_INT_STATUS`: interrupt enable/status bits for correctable, non-fatal, fatal, user-detected, miscellaneous, and power-state-change events.
- `EP_PCIE_CFG_CNTL`: hidden register decode enables for base and Gen2 through Gen5 configuration spaces.
- `EP_PCIE_TX_LTR_CNTL`: latency tolerance reporting short/long values, requirements, scale fields, and LTR message disabling.
- DPA capability/control blocks: DPA transition latency unit, substate maxima, PME support, latency indicator, enable, initialization, and per-substate power allocation registers 0-7.
- `EP_PCIE_TX_CNTL` and `EP_PCIE_TX_REQUESTER_ID`: completion timeout behavior, completion error status forcing, fallback retry behavior, SCR address translation, and requester ID bus/device/function fields.
- `EP_PCIE_ERR_CNTL`: ECRC error enable/reporting, advanced error reporting, advisory non-fatal controls, malformed TLP severity, poisoned completion severity, unsupported request severity, and ECRC generation/checking.
- `EP_PCIE_LC_SPEED_CNTL`: speed-change management, Gen2/Gen3/Gen4/Gen5 enable bits, and hardware autonomous speed disable.

These macros are intended for driver code that reads or writes endpoint PCIe configuration/control registers through the companion address definitions in adjacent headers or earlier portions of this file.

### Downstream And Downstream-Port PCIe Blocks

For each device 0-2, the chunk contains downstream (`RCC_DWN_DEV*`) and downstream-port (`RCC_DWNP_DEV*`) field sets:

- `DN_PCIE_CNTL`, `DN_PCIE_RX_CNTL2`, `DN_PCIE_BUS_CNTL`, and `DN_PCIE_CFG_CNTL`: downstream unsupported request/malformed atomic controls, invalid PASID ignore, completion abort logging, immediate PMI disable, and hidden register decode enables.
- `DN_PCIE_STRAP_F0`, `DN_PCIE_STRAP_MISC`, and `DN_PCIE_STRAP_MISC2`: strap fields for FLR, atomics, PASID, page request interface, SR-IOV, atomic Egress Blocking, and firmware-loaded LTR support.
- `PCIE_ERR_CNTL`: downstream-port ECRC/advisory non-fatal/advanced error reporting and unsupported request reporting controls.
- `PCIE_RX_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_CNTL2`, `PCIEP_STRAP_MISC`, and `LTR_MSG_INFO_FROM_EP`: relaxed ordering, completion error reporting, no-snoop, CPL error filtering, speed-change/Gen enable controls, lane inversion, surprise-down support, and LTR message information propagated from the endpoint.

### BIF Miscellaneous And NBIF Control Blocks

The `nbio_nbif0_bif_misc_bif_misc_regblk` address block starts at line 42957 and defines BIF/NBIF masks:

- `NBIF_STRAP_BIOS_CNTL`, `MISC_SCRATCH`, `INTR_LINE_POLARITY`, and `INTR_LINE_ENABLE`: BIOS trap, scratch, interrupt polarity, and per-source interrupt enable bits.
- `OUTSTANDING_VC_ALLOC`: outstanding request tracking across VC0, VCN, ISP, PCIE, ACP, GFX, MMHUB, SDP, GSI, and DCEIF paths.
- `BIFC_MISC_CTRL0/1`: miscellaneous BIF fabric controls, including VC enablement, clock gating, timeout, ordering, stall, parity/ECC-related settings, MSI mapping, FC_INIT behavior, force-on fields, arbitration and atomic/stall options.
- `BIFC_BME_ERR_LOG_LB`, `BIFC_RCCBIH_BME_ERR_LOG0/1`: error log fields for BME/request context, including address low bits, PF/function IDs, requester IDs, valid bits, and status or command details.
- `BIFC_LC_TIMER_CTRL`: LC timer low/high fields.
- `BIFC_DMA_ATTR_OVERRIDE_DEV{0,1,2}_F{0_1,2_3,4_5,6_7}`: per-device/per-function DMA attribute override fields for virtual function IDs, physical function IDs, priority/source/client IDs, PASID/PASID validity, and read/write command fields.
- `BIFC_DMA_ATTR_CNTL2_DEV0/1/2`: doorbell/DMA and KIQ ID fields per device.
- `BME_DUMMY_CNTL_0/1`: dummy request size/count/attribute and address controls.
- `BIFC_THT_CNTL`, `BIFC_HSTARB_CNTL`, and `BIFC_GSI_CNTL`: throttling counters, host arbitration mode, GSI VRAM/SDP active-mask and function mapping fields.
- `BIFC_PCIEFUNC_CNTL` and `BIFC_PASID_CHECK_DIS`: per-function PCIe/PASID checking disable bits across device/function combinations.
- `BIFC_SDP_CNTL_0/1/2`, `BIFC_PASID_STS`, and `BIFC_ATHUB_ACT_CNTL`: SDP request class controls, outstanding limits, disconnect hysteresis, PASID status, and ATHUB outstanding activity counters/masks.
- `BIFC_PERF_CNTL_0/1` plus `BIFC_PERF_CNT_*_L32BIT`: enable/reset/select controls and low 32-bit counter value fields for MMIO read/write and DMA read/write performance counters.
- `NBIF_REGIF_ERRSET_CTRL`: control for setting errors on dropped non-PF MMREG requests.
- `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, and `NBIF_HST_MISC_CTRL`: NBIF power-gating master/slave hysteresis, power-gating enable/idleness/FW-exit controls, deep-sleep and clock permission fields, reference-clock timing, endpoint-D3-only behavior, exit override, and host outstanding limits.

### SMN Master Controls

Near the end of the chunk, SMN master endpoint controls define per-device/per-PF masks:

- `SMN_MST_EP_CNTL3`: zero byte-enable write enable bits for EP devices 0-2, PF0-PF7.
- `SMN_MST_EP_CNTL4`: zero byte-enable read enable bits for EP devices 0-2, PF0-PF7.
- `SMN_MST_CNTL1`: disable all-ones data on SMN error responses for upstream and downstream device paths.
- `SMN_MST_EP_CNTL5`: starts per-device/per-PF disable bits for all-ones SMN error response data, but this chunk includes only shifts through `EP_DEV1_PF3`.

## Control Flow

There is no runtime control flow in this chunk. Its behavior is entirely compile-time macro substitution. Driver code elsewhere will combine these constants with register accessors, commonly by shifting values with `__SHIFT`, masking with `_MASK`, and composing read-modify-write sequences.

The ordering of definitions still matters for research context: comments segment the header into address blocks and registers, and paired shift/mask definitions allow downstream code to avoid hard-coded bit positions. No conditional compilation is present in this line range.

## State Model

The state represented here is hardware register state, not C program state. Important state categories visible in this chunk include:

- PCIe root-complex, endpoint, downstream, and downstream-port control state for devices 0, 1, and 2.
- Error reporting and interrupt state for PCIe correctable/non-fatal/fatal/misc/power events, ECRC, malformed TLP, poisoned completion, unsupported request, and BME/SMN error-response paths.
- Link-management and power-management state, including PME blocking, link down entry/exit, LTR timing, DPA substates, Gen2-Gen5 enable controls, NBIF power gating, and clock/deep-sleep permissions.
- DMA and transaction attribute state for per-device/per-function overrides, PASID validity, PF/VF ID selection, command attributes, outstanding limits, and performance counters.
- Per-device/per-PF feature disable/enable state for PASID checks, zero byte-enable SMN reads/writes, and SMN error response data behavior.

Because the file only provides masks and shifts, it does not declare reset values, access permissions, side effects, or synchronization requirements.

## Dependencies

This chunk depends on the surrounding generated register header conventions:

- It must be included by C/C++ source through the full `nbio_7_7_0_sh_mask.h` header, not as an isolated fragment.
- Correct use depends on companion register offset/address definitions, likely in the matching NBIO 7.7.0 offset/header files.
- The macros depend on C preprocessor semantics and integer literal widths. Masks use `L` suffixes such as `0xFFFFFFFFL`, so consumers should avoid assumptions that all masks are signed 32-bit `int`.
- Driver-side helpers elsewhere are responsible for masking, shifting, read-modify-write ordering, locking, and MMIO/SMN access mechanics.

## Risks

- Boundary split: `RCC_DEV0_2_RCC_BUS_CNTL` starts before line 41656, so a report or parser limited to this chunk would miss its register comment and first two shift fields (`PMI_IO_DIS` and `PMI_MEM_DIS`) unless it consults the previous chunk.
- Boundary split: `SMN_MST_EP_CNTL5` continues after line 44060, so this chunk lacks the remaining `EP_DEV1_PF4` through `EP_DEV2_PF7` shifts and all masks for that register.
- Macro-only generated headers are easy to misuse with stale or mismatched address headers. A valid field mask does not guarantee the field exists at the same address on a different ASIC revision.
- Bitfield naming is highly repetitive across devices and functions. Copy/paste or automated substitutions can silently select the wrong device prefix, especially around `RCC_DEV0_2`, `RCC_EP_DEV0_2`, `RCC_DWN_DEV0_2`, and `RCC_DWNP_DEV0_2`.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` can produce signedness surprises on platforms where `long` width/sign handling differs from driver expectations, though Linux build targets usually make this manageable.
- The header provides no validation for mutually exclusive or hardware-sequenced fields. Controls for PCIe link speed, power gating, interrupts, error reporting, and SMN response behavior may require ordering constraints documented outside this file.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `RCC_DEV0_2_RCC_VDM_SUPPORT` and the beginning of `RCC_DEV0_2_RCC_BUS_CNTL`, including the register comment and first fields immediately before line 41656.
- Next chunk: needed to complete `SMN_MST_EP_CNTL5` after line 44060, including the rest of the per-PF shifts and mask definitions.
- Companion address/offset headers: required to map these shift/mask APIs to actual register addresses; this chunk only names register fields.
- Runtime users: not visible here. Cross-referencing driver source is required to identify which of these fields are actively programmed, which are read-only/status-only, and which are unused generated definitions.


### chunk_b07d902c4a16_0019 lines 44061-46370

# Chunk Research: chunk_b07d902c4a16_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 44061-46370

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice. It contains preprocessor constants only: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros, plus generated `//REGISTER` and `// addressBlock` comments. There are no functions, structs, enums, storage objects, include directives, preprocessor conditionals, or executable statements in this range.

The requested range contains 2,192 `#define` macros and 116 generated comments. It begins in the middle of `SMN_MST_EP_CNTL5`, with trailing shift and mask definitions for `SMN_ERRRSP_DATA_ALLF_DIS_EP_DEV*_*` fields. It then covers BIF self-ring interrupt/vector controls, NBIF strap/pending/power-break controls, GMI weighted-round-robin and pool-credit fields, atomic/PASID/DMA/BME error logging, endpoint urgent/pending masks, virtual-wire change/reset/trigger controls, NBIF clock-gating/deepsleep controls, SMN master controls, SDP virtual-wire controls, reset controller registers, function-level-reset and D3hot-to-D0 reset controls, interrupt status/mask registers, and D-state value registers. It ends at the comment for `DEV1_PF0_D3HOTD0_RST_CTRL`; that register's field macros are outside the requested range.

## APIs And Data Defined

The public API surface is the generated register bitfield namespace consumed by AMDGPU register helpers. For each field, `__SHIFT` gives the bit offset and `_MASK` gives the already-positioned mask. Callers normally use these via token-pasting helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `REG_FIELD_SHIFT`, and `REG_FIELD_MASK`, combined with matching register offsets from `nbio_7_7_0_offset.h`.

Major visible macro groups:

- `SMN_MST_EP_CNTL5`: trailing per-device/per-PF masks for disabling all-ones SMN error-response data on endpoint devices 0-2 and PFs 0-7.
- Self-ring and interrupt selection controls: `BIF_SELFRING_BUFFER_VID`, `BIF_SELFRING_VECTOR_CNTL`, `NBIF_INTX_DSTATE_MISC_CNTL`, `EP*_INTR_URGENT_CAP`, and `EP_PEND_BLOCK_MSK`.
- Miscellaneous NBIF policy controls: `NBIF_STRAP_WRITE_CTRL`, `NBIF_PENDING_MISC_CNTL`, `NBIF_PWRBRK_REQUEST`, `NBIF_MGCG_CTRL_LCLK`, and `NBIF_DS_CTRL_LCLK`.
- GMI arbitration and credits: `BIF_GMI_WRR_WEIGHT`, `BIF_GMI_WRR_WEIGHT2`, `BIF_GMI_WRR_WEIGHT3`, `BIFC_*_POOLCRED_ALLOC`, and performance counter high-half registers.
- Error logs and clear bits: `BIF_ATOMIC_ERR_LOG_DEV0_F0` through `DEV2_F6`, `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, `BIF_PASID_ERR_CLR`, and `BIFC_BME_ERR_LOG_HB`.
- Virtual-wire controls: low and high `NBIF_SMN_VWR_VCHG_*`, `NBIF_SMN_VWR_WTRIG_CNTL*`, `NBIF_SMN_VWR_VCHG_DIS_CTRL_1*`, and `NBIF_SDP_VWR_VCHG_*` groups.
- SMN master controls: `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1`, and `SMN_MST_EP_CNTL2`, including response disable bits, unsupported-request handling, and per-device/per-PF error response policy.
- Reset address block `nbio_nbif0_bif_rst_bif_rst_regblk`: `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`, per-PF `DEV0_PF*_FLR_RST_CTRL`, per-PF `DEV0_PF*_D3HOTD0_RST_CTRL`, and partial `DEV1_PF0/1_FLR_RST_CTRL`.
- Interrupt and D-state status/mask groups: `BIF_INST_RESET_INTR_STS`, `BIF_PF_FLR_INTR_STS`, `BIF_D3HOTD0_INTR_STS`, `BIF_POWER_INTR_STS`, `BIF_PF_DSTATE_INTR_STS`, and matching `*_INTR_MASK` registers, plus `BIF_PF_FLR_RST` and `BIF_DEV*_PF*_DSTATE_VALUE`.

## Control Flow

There is no local runtime control flow. The declaration order is generated hardware metadata order:

1. Finish the already-open `SMN_MST_EP_CNTL5` group.
2. Emit NBIF/BIF controls for self-ring interrupts, straps, pending checks, GMI scheduling, error logging, virtual-wire signaling, clock gating, and SMN/SDP bridge behavior.
3. Enter `addressBlock: nbio_nbif0_bif_rst_bif_rst_regblk` and emit reset, interrupt, FLR, D3hot-to-D0, and D-state field maps.
4. Stop at the start comment for `DEV1_PF0_D3HOTD0_RST_CTRL`.

Runtime flow is external: NBIO 7.7 driver code includes this header with the sibling offset header, selects an NBIO register address, reads or constructs a 32-bit register value, uses the shift/mask macros to get or set fields, and writes back through AMDGPU MMIO/SMN helpers where appropriate.

## State And Data Effects

This chunk has no direct state effects. It does not read or write memory-mapped I/O, mutate driver structures, allocate memory, or acquire locks.

The macros indirectly describe hardware state and writable policy bits:

- Error-reporting state for SMN endpoint response behavior, atomic operation unsupported-request causes, DMA MP4 response errors, PASID lookup/log fields, BME error logging, and clear bits for logged conditions.
- Interrupt routing/masking state for self-ring vector control, endpoint urgent interrupt capabilities, reset/FLR/D3hot/power/D-state interrupt status, and corresponding interrupt masks.
- Power and low-power state controls for strap write-once behavior, pending-check disable bits, power-break requests, LCLK medium-grain clock gating, deepsleep enable/delay fields, D-state target/ack values, and D3hot-to-D0 reset configuration.
- Interconnect and arbitration state for GMI request weights, large request modes, pool credit allocation, BDF controls, wakeup hysteresis, early wakeup, and MMIO/DMA performance counters.
- Reset state for hard reset, self soft reset, graphics-driver VPU reset, per-PF FLR reset controls, reset misc controls, and function-level-reset trigger bits.
- Virtual-wire signaling state for NBIF SMN/SDP virtual-wire value-change disable, reset, trigger, and write-trigger controls, including low and high register halves.

Because the header does not encode access type, reset values, legal enum values, or side-effect rules, consumers must know which fields are read-only status, write-one-to-clear, sticky, mask, trigger, or normal read/write controls.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes this header and `nbio/nbio_7_7_0_offset.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies the matching register address and base-index macros. This chunk only supplies field positions and masks.
- Generic AMDGPU register helpers such as `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, `REG_GET_FIELD`, and MMIO/SMN access helpers provide the token-pasting and register access semantics these names are designed for.
- Sibling generated NBIO 7.7.0 headers, including default and SMN headers in the same directory, may provide reset/default or alternate address-space metadata for nearby code paths.
- PCIe/NBIO hardware semantics are an external dependency. Field names expose FLR, D3hot-to-D0 reset, PASID, BME, atomic operation, virtual-wire, GMI, SMN, and interrupt concepts, but this chunk does not document timing requirements or access permissions.

## Risks And Invariants

- The primary invariant is exact hardware-register-map fidelity. A one-bit shift or mask error can silently target the wrong reset, interrupt, power-management, or error-reporting bit.
- Shift/mask pairs must remain synchronized. Many groups repeat the same shape across devices, PFs, lanes, halves, or status/mask registers; generator drift in one repeated instance would compile but affect the wrong hardware function.
- Boundary risk: the chunk begins inside `SMN_MST_EP_CNTL5`; several shift definitions for device 0 and early device 1 PF fields are before line 44061, while their masks are visible here.
- Boundary risk: the chunk ends at `//DEV1_PF0_D3HOTD0_RST_CTRL`; no field macros for that register are included here, so any group-level checker must treat it as a next-chunk reference.
- Several field names include words like `MASK`, `DIS`, `CLR`, `RST`, and `TRIG` as part of the hardware field name. String tooling must distinguish semantic field names from the generated `_MASK` macro suffix.
- Reset and interrupt registers are side-effect sensitive. Status bits, mask bits, FLR triggers, D3hot-to-D0 reset controls, and clear bits are not interchangeable even when they share repeated device/PF naming.
- High-bit masks such as `0x80000000L` and multi-bit high fields with an `L` suffix should be treated as 32-bit register constants; signed arithmetic or host-width assumptions in ad hoc tooling would be brittle.
- Manual edits are high risk because this generated-style header must stay synchronized with the offset header, hardware register database, and neighboring NBIO generation variants.

## Unresolved Cross-Chunk References

- The start of `SMN_MST_EP_CNTL5` is in the previous chunk, including its register comment and earlier shift definitions.
- Register offsets and base indices for every group named here are unresolved in this chunk and must be read from `nbio_7_7_0_offset.h`.
- Reset defaults, access permissions, write-one-to-clear behavior, legal field values, and hardware sequencing requirements are not represented in this shift/mask header.
- Runtime code paths that actually read, write, clear, or poll these fields are outside this chunk; this slice only establishes compile-time bitfield constants.
- The `DEV1_PF0_D3HOTD0_RST_CTRL` field definitions begin after line 46370 and must be covered by the next chunk.


### chunk_3631048a2e0a_0020 lines 46371-48843

# Chunk Research: chunk_3631048a2e0a_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 46371-48843

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It contains C preprocessor constants only. Each visible `#define` exposes either a register-field bit offset through a `__SHIFT` macro or a field bit coverage through a `_MASK` macro. There are no functions, structs, enums, storage declarations, inline helpers, or executable statements in this range.

The slice starts immediately after the `//DEV1_PF0_D3HOTD0_RST_CTRL` register comment from the previous line and includes the field definitions for that register. It then covers device/function reset and D-state fields for DEV1/DEV2, BIF port D-state fields, BIF RAS controls/status, SION decoder credit/throttle controls, and a large part of the PCIe configuration-space field map for `BIF_CFG_DEV0_EPF0_0`. The range ends inside `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS`, after only the first status-field shift macro for that register.

## APIs And Data Defined

- Defines 2,119 visible register-field macros: 1,060 `__SHIFT` macros and 1,059 `_MASK` macros. The shift/mask imbalance is caused by chunk boundary cuts through logical register groups.
- Uses the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, with register grouping comments such as `//DEV2_PF0_FLR_RST_CTRL` and address-block comments such as `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`.
- Defines DEV1/DEV2 reset and power-state fields:
  - `DEV1_PF0_D3HOTD0_RST_CTRL` and `DEV1_PF1_D3HOTD0_RST_CTRL` low-bit PF config/privilege reset controls.
  - `DEV2_PF0_FLR_RST_CTRL` through `DEV2_PF6_FLR_RST_CTRL` FLR reset controls, including PF config bits, FLR grace mode/timeout, and dummy response status fields.
  - `BIF_DEV2_PF0_DSTATE_VALUE` through `BIF_DEV2_PF6_DSTATE_VALUE` target, reset-needed, and ack D-state values.
  - `DEV2_PF0_D3HOTD0_RST_CTRL` through `DEV2_PF6_D3HOTD0_RST_CTRL`.
  - `BIF_PORT0_DSTATE_VALUE`, `BIF_PORT1_DSTATE_VALUE`, and `BIF_PORT2_DSTATE_VALUE`.
- Defines the `nbio_nbif0_bif_ras_bif_ras_regblk` group:
  - `BIFL_RAS_CENTRAL_CNTL` and `BIFL_RAS_CENTRAL_STATUS`.
  - `BIFL_RAS_LEAF0_CTRL` through `BIFL_RAS_LEAF2_CTRL`.
  - `BIFL_RAS_LEAF0_STATUS` through `BIFL_RAS_LEAF2_STATUS`.
  - `BIFL_IOHUB_RAS_IH_CNTL` and `BIFL_RAS_VWR_FROM_IOHUB`.
- Defines the `nbio_nbif0_nbif_sion_SIONDEC` group for SION credit and slot allocation:
  - Repeated CL0, CL1, and CL2 `RdRsp`, `WrRsp`, and `Req` burst target/time slot registers.
  - Repeated request, data, read-response, and write-response pool credit allocation registers.
  - `SION_CNTL_REG0` and `SION_CNTL_REG1` control fields.
- Defines much of `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, mapping PCI/PCIe config-space fields for endpoint function `BIF_CFG_DEV0_EPF0_0`:
  - Standard config header fields: vendor/device IDs, command/status, revision/class codes, cache line, latency, header, BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, adapter IDs, and vendor capability list fields.
  - Power management capability and status/control fields.
  - PCIe capability, device/link capability/control/status fields, including PCIe capability 2, link control/status 2, MSI, MSI-X, vendor-specific enhanced capability, virtual channel resources, device serial number, advanced error reporting, BAR enhanced capability, power budgeting, DPA, secondary PCIe extended capability, lane equalization, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, data link feature, 16GT PHY fields, and margining fields.
  - Per-lane equalization fields for lanes 0-15 and 16GT equalization fields for lanes 0-15.
  - Margining control/status fields for lanes 0-11, a complete lane 12 margining control group, and the first shift macro for lane 12 margining status.

## Control Flow

There is no direct control flow in this chunk. The constants become part of the compile-time register-field API for AMDGPU NBIO 7.7.0 code.

The implied runtime flow is external to this header:

1. AMDGPU NBIO/BIF code includes this generated shift/mask header together with matching register offset headers.
2. Register helper macros combine an MMIO or configuration register address with these shift and mask constants.
3. Reset, power management, RAS, SION, PCIe capability, virtualization, AER, and lane/link-management code composes field values by shifting them by the `__SHIFT` macro and masking them with the paired `_MASK`.
4. Status paths decode hardware state by applying the same masks and shifts to values read from NBIO/BIF registers or PCIe config-space images.

## State And Data Effects

- This chunk declares no software state and performs no mutation by itself.
- The constants indirectly describe hardware-visible state when used by consumers. Wrong constants can affect NBIO reset handling, PCIe configuration reporting, RAS signaling, SR-IOV exposure, error-reporting bits, lane equalization, and PCIe margining behavior.
- DEV/PF reset groups describe bit positions for PF reset enable/sticky/privilege controls, FLR grace behavior, FLR timeout, and host/DMA dummy response status.
- D-state groups expose target, acknowledge, and D3hot-to-D0 reset-required fields for per-PF and per-port power transitions.
- RAS groups expose central and leaf interrupt/message selection, interrupt enablement, message ID, hardware assertion, and status-valid/result flags.
- SION groups expose credit/slot allocator state for request, read-response, write-response, and data paths across client lanes CL0-CL2.
- PCIe config groups expose both writable controls and read/report fields. Examples include command bits, device/link control knobs, error masks/severity/status fields, MSI/MSI-X table metadata, SR-IOV VF counts and BARs, ACS/ATS/PASID controls, and per-lane equalization/margining request/status payloads.
- Many masks use 16-bit or 32-bit packed fields. Several groups pack unrelated subfields into one register, so callers must preserve neighboring bits when writing through read-modify-write helpers.

## Dependencies

- Depends on the companion NBIO 7.7.0 register offset/address definitions, especially the matching generated offset headers for `nbio_7_7_0`. This file gives field positions only, not register addresses.
- Depends on AMDGPU register helper macros that expect the exact generated macro names. Renaming or reshaping a macro can break token-pasting register access code even when the numeric value is unchanged.
- Depends on the hardware register database that generated these values. The chunk does not define reset values, legal enum meanings, access permissions, write-one-to-clear behavior, timing requirements, or programming sequences.
- Depends on PCI/PCIe architectural interpretation for many `BIF_CFG_DEV0_EPF0_0_*` fields. The header names mirror config-space concepts but do not explain their semantic values.
- Depends on adjacent generated chunks for complete logical groups at both boundaries: the opening `DEV1_PF0_D3HOTD0_RST_CTRL` comment is outside this range, and the ending lane 12 margining status group continues after this range.

## Risks And Invariants

- Manual edits are high risk because these constants are hardware ABI data. A typo can compile cleanly while programming or decoding the wrong hardware bits.
- Complete fields should normally have both a `__SHIFT` macro and a `_MASK` macro. This range has boundary exceptions because it starts after a register comment and ends after the first shift of `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS`.
- Repeated DEV2 PF groups must remain structurally synchronized unless the hardware specification intentionally diverges them. `PF0` through `PF6` FLR, D-state, and D3hot-to-D0 groups use repeated layouts.
- SION CL0/CL1/CL2 credit and timeslot groups are repeated allocator tables. Mixing a client-lane index or response/request path can create traffic throttling or credit accounting errors.
- RAS status/control fields are operationally sensitive. Incorrect masks can route or suppress error interrupts, misdecode fatal/nonfatal/correctable results, or report invalid leaf status.
- PCIe config fields are externally visible to the OS, firmware, hypervisors, and devices. Incorrect capability, SR-IOV, AER, ACS, ATS, PASID, MSI, or MSI-X masks can cause enumeration, virtualization, isolation, or error-handling failures.
- Lane equalization and margining fields are width-sensitive and highly repeated. Wrong per-lane macro names or masks can target the wrong lane, corrupt training/margining control payloads, or misread lane status.
- The `L` suffixes make constants C long literals. Consumers should avoid signedness and width assumptions when composing masks that use upper bits such as `0x80000000L` or multi-bit high-byte fields.

## Unresolved Cross-Chunk References

- Line 46370 contains the `//DEV1_PF0_D3HOTD0_RST_CTRL` register comment immediately before this range. This chunk includes the group body but not its visible group header.
- Earlier chunks contain the preceding DEV1 FLR reset and DEV1 D-state definitions needed to reconstruct the full DEV1 reset/power-control area around this slice.
- Lines after 48843 contain the rest of `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS`, including the remaining shift macros and the paired masks for lane 12 margining status.
- Later chunks likely continue lane margining status/control groups for lanes beyond 12, so this chunk alone cannot prove the full margining capability surface or all lane repetitions.
- Companion offset headers and any generated address macros are outside the requested range, so this report cannot map the visible field definitions to exact MMIO or config-space addresses.
- Driver call sites that apply these macros are outside this chunk. Exact sequencing for FLR, D3hot-to-D0 reset, RAS interrupt handling, SION credit programming, PCIe capability exposure, SR-IOV setup, AER handling, lane equalization, and margining remains cross-file context.
- Legal values for fields such as D-state target/ack values, FLR grace timeout encodings, RAS message IDs/results, SION allocation quantities, PCIe link speeds/widths, device/link control encodings, SR-IOV controls, and margining request/status payloads are not defined in this chunk and must be resolved from PCIe specifications, AMD hardware documentation, or higher-level driver code.


### chunk_42d2b2b3bf9c_0021 lines 48844-51310

# Chunk Research: chunk_42d2b2b3bf9c_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 48844-51310

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, storage definitions, or executable control flow. The exported surface is a large set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for NBIO/BIF PCI configuration registers.

The chunk defines or continues register-field macros for three adjacent PCI function areas:

- Tail of `BIF_CFG_DEV0_EPF0_0`, starting in the middle of lane 12 margining status and continuing through lanes 13-15, VF resizable BAR capability/control, and GPU IOV vendor-specific fields.
- Full visible `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, covering PCI config header, power management, PCIe capabilities, MSI/MSI-X, AER, BAR, DPA, ACS/ATS/PASID/PRI-like page request, SR-IOV, 16GT PHY/equalization, lane margining, and VF resizable BAR registers.
- Beginning of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, covering standard PCI config header fields through `BIF_CFG_DEV0_EPF2_0_PCIE_CAP`.

## APIs and Macro Families

The API exposed by this chunk is the macro namespace itself. Consumers include this header to build register field values or decode register values using names of the form:

- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`

Important visible groups:

- EPF0 lane margining status/control tail: `LANE_12_MARGINING_LANE_STATUS` begins before this chunk, then `LANE_13_MARGINING_LANE_CNTL/STATUS`, `LANE_14_MARGINING_LANE_CNTL/STATUS`, and `LANE_15_MARGINING_LANE_CNTL/STATUS`. Each lane uses receiver number, margin type, usage model, and margin payload fields.
- EPF0 VF resizable BAR capability/control: `PCIE_VF_RESIZE_BAR_ENH_CAP_LIST`, `PCIE_VF_RESIZE_BAR1_CAP/CNTL` through `BAR6_CAP/CNTL`. These define capability IDs, version/next pointers, supported sizes, VF BAR index, VF BAR total count, selected size, and upper supported-size bits.
- EPF0 GPUIOV vendor-specific capability: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV`, `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV`, SR-IOV shadow/reset control, HVVM mailbox words, context/total frame-buffer fields, per-VF frame-buffer registers for VF0-VF15, and scheduler data words for UVD, VCE, and GFX.
- EPF1 standard PCI config: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/cache/latency/header/BIST, six base address registers, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, max latency, vendor capability, and power management capability/status-control.
- EPF1 PCIe core capability blocks: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- EPF1 interrupt capabilities: MSI and MSI-X list/control, message address/data, mask, pending, table, and PBA fields.
- EPF1 advanced/error and extended capabilities: vendor-specific capability, device serial number, AER uncorrectable/correctable status/mask/severity, advanced error capability/control, header logs, TLP prefix logs, resizable BARs, power budget, dynamic power allocation, secondary PCIe capability, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, data-link feature, 16GT PHY, lane equalization, and lane margining.
- EPF2 partial PCI config: standard identity/command/status/header/base-address/power-management fields, `SBRN`, `FLADJ`, `DBESL_DBESLD`, `PCIE_CAP_LIST`, and the first PCIe capability fields.

## Control Flow

There is no runtime control flow in this chunk. Compilation-time behavior is limited to preprocessor symbol substitution. Any behavioral effect occurs only when driver code uses these macros to construct masks, shift values, or decode register reads.

The ordering in the file is hardware-register order rather than program order. Comments mark register blocks and address-block boundaries:

- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` starts at line 49257.
- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` starts at line 51100.

## State

This chunk declares no software state. It describes hardware state layout: each macro maps a named register field to a fixed bit position or mask. The relevant hardware-state domains are PCIe endpoint-function configuration, error reporting, virtualization/SR-IOV state, interrupt capability state, link training/status, per-lane equalization/margining status, and GPU IOV partition/mailbox/scheduler fields.

The macros are plain integer constants, mostly using hexadecimal literals with an `L` suffix for masks. Correctness depends on the field names, masks, and shifts staying synchronized with the NBIO 7.7.0 hardware register specification and with any matching register-offset header.

## Dependencies

Visible dependencies are implicit:

- The header depends on C preprocessor inclusion by AMDGPU/NBIO code or by generated register access helpers; it does not include other headers in this line range.
- The names are expected to pair with corresponding register-address or offset definitions elsewhere in the ASIC register headers, likely for the same `BIF_CFG_DEV0_EPF*_0_*` register names.
- Driver call sites typically combine `_MASK` and `__SHIFT` definitions with register read/modify/write helpers or field extraction/set helpers. This chunk alone does not show those helpers.
- Similar macro names appear in other NBIO generation headers for different hardware versions, indicating this namespace is generated per ASIC family and must not be mixed across incompatible NBIO versions.

## Risks and Edge Cases

- Boundary incompleteness: line 48844 starts in the middle of `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS`; the first field and the register comment are in the previous chunk. A merged report must join this with the previous chunk before claiming complete lane-12 coverage.
- Boundary incompleteness: line 51310 ends at `BIF_CFG_DEV0_EPF2_0_PCIE_CAP__INT_MESSAGE_NUM_MASK`; the next EPF2 PCIe capability fields continue in the following chunk.
- Hardware risk: these constants are hardware ABI data. A one-bit error in a mask or shift can write the wrong PCIe capability/control bit, potentially affecting bus mastering, memory access, FLR, MSI/MSI-X, AER reporting, SR-IOV/VF setup, ACS/ATS/PASID behavior, link control, or lane training/margining.
- Namespace risk: EPF0, EPF1, and EPF2 blocks contain repeated register concepts with only function-number differences. Manual edits or copy/paste changes can easily target the wrong endpoint-function prefix.
- Width risk: several fields use full-width masks such as `0xFFFFFFFFL`, while others use narrow byte/word masks. Consumer code should preserve register width assumptions and avoid sign/width truncation if values are promoted through signed types.
- Capability-chain risk: `CAP_ID`, `CAP_VER`, and `NEXT_PTR` definitions describe PCI/PCIe capability chains. Incorrect masks or shifts can break capability discovery or emulation for virtual functions.
- Virtualization risk: GPUIOV, SR-IOV, VF resizable BAR, per-VF frame-buffer, and mailbox fields are security-sensitive because they describe partitioning and host/guest communication surfaces.

## Unresolved Cross-Chunk References

- Previous chunk: completes the start of `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS` and likely earlier EPF0 margining lanes. This chunk begins after the receiver-number status shift for lane 12.
- Previous chunk: likely contains the earlier EPF0 PCIe capability and margining context needed to explain why only lanes 12-15 and later EPF0 virtualization blocks appear here.
- Following chunk: continues EPF2 after `BIF_CFG_DEV0_EPF2_0_PCIE_CAP`, likely with EPF2 device/link capability/control/status and other extended PCIe registers.
- Whole-file merge: should reconcile the repeated per-function structure across EPF0, EPF1, EPF2, and later endpoint-function blocks, and should connect these shift/mask macros to the matching offset header and AMDGPU register-access call sites.


### chunk_b3c81bd42afe_0022 lines 51311-53744

# Chunk Research: chunk_b3c81bd42afe_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 51311-53744

## Scope

This chunk is a generated-style slice of the NBIO 7.7.0 shift/mask header. It defines preprocessor constants for AMD PCIe/BIF configuration-space register fields. Every visible API is a `#define` ending in either `__SHIFT` or `_MASK`; there are no functions, structs, enums, global variables, include directives, or executable statements in this range.

The range contains 2,146 `#define` lines, 282 visible register comment markers, and 2 `addressBlock` markers. It starts at `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP`, covers the remainder of the endpoint function 2 PCIe capability block, complete endpoint function 3 field definitions, and begins endpoint function 4 definitions through the shift fields for `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK`.

## APIs And Data Defined

The API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field in a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register groups visible in this chunk:

- `BIF_CFG_DEV0_EPF2_0`: PCIe capability tail from `DEVICE_CAP` through `PCIE_ARI_CNTL`. This includes device/link capability and control/status fields, MSI/MSI-X registers, vendor-specific capability fields, Advanced Error Reporting registers, BAR enhanced capability registers, power-budgeting registers, Dynamic Power Allocation registers, ACS, PASID, and ARI capability/control fields.
- `BIF_CFG_DEV0_EPF3_0`: complete endpoint-function configuration block under `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`. It starts with base PCI config header fields such as vendor/device IDs, command/status, class/revision, BARs, ROM base, interrupt pins/lines, PM capability registers, and PCIe capability registers, then continues through MSI/MSI-X, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, and ARI definitions.
- `BIF_CFG_DEV0_EPF4_0`: partial endpoint-function configuration block under `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`. It mirrors the EPF3 base header, PM, PCIe capability, MSI/MSI-X, vendor-specific, and AER status/severity/correctable-error status definitions, ending inside `PCIE_CORR_ERR_MASK`.

Notable field families include PCI command/status bits, memory and I/O BAR attributes, capability-list `CAP_ID` and `NEXT_PTR`, power-management state and PME fields, link speed/width/ASPM fields, FLR and atomic-operation controls, completion-timeout controls, MSI address/data/mask/pending fields, MSI-X table/PBA offsets, AER uncorrectable/correctable status/mask/severity fields, header and TLP prefix logs, ACS/PASID/ARI controls, and DPA substate power allocation fields.

## Control Flow

There is no runtime control flow in this chunk. The content is a flat sequence of macro definitions with no `#if`, `#ifdef`, macro functions, or include-time branching inside the requested range.

The meaningful order is register-map order:

1. Continue EPF2 after earlier PCIe capability-list/capability definitions, starting with `DEVICE_CAP`.
2. Finish the EPF2 PCIe extended capability area through ARI.
3. Start a new generated address block for EPF3 and define its complete config-space field set.
4. Start a new generated address block for EPF4 and define its config-space field set until the chunk boundary cuts through the AER correctable-error mask register.

Runtime sequencing, register access, read-modify-write ordering, polling, and interrupt handling are implemented by consumers of these macros, not by this header slice.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware registers, allocate memory, mutate driver state, acquire locks, or emit code.

The constants indirectly affect hardware state when included by AMDGPU/NBIO code and paired with register offsets and register helper macros. In particular:

- PCI config header fields describe values that identify and expose endpoint functions, BAR layouts, class codes, command/status bits, and interrupt routing.
- PCIe capability fields describe negotiated and programmable endpoint behavior, including payload size, read request size, error reporting enables, link training controls, ASPM/power-management fields, link speed/width status, FLR, LTR, OBFF, ten-bit tags, DRS, and completion timeout behavior.
- MSI/MSI-X fields describe interrupt capability control, message addresses/data, masking, pending state, MSI-X table size, function mask, enable bit, table BIR/offset, and PBA BIR/offset.
- AER and related fields describe uncorrectable/correctable error status, masks, severity, first-error pointer, ECRC controls, header logs, TLP prefix logs, and error types such as DLP, surprise down, poisoned TLP, completion timeout, unsupported request, ACS violation, malformed TLP, and replay timeout.
- DPA, ACS, PASID, and ARI fields describe optional PCIe extended capabilities used for power allocation, access-control services, process address-space IDs, and alternative routing-ID interpretation.

Read-only, write-one-to-clear, sticky, reset, or side-effect semantics are not encoded in these macro definitions; those semantics must come from hardware documentation or the code that consumes these constants.

## Dependencies

Visible and inferred dependencies:

- The matching NBIO 7.7.0 offset/base-index header is required to pair these shift/mask definitions with actual register addresses.
- AMDGPU register helper macros rely on the `__SHIFT` and `_MASK` naming convention to extract fields and build masked writes.
- The definitions depend on the PCI/PCIe configuration-space layout and AMD NBIO-generated register database for endpoint functions EPF2, EPF3, and EPF4.
- Consumers must select the correct endpoint-function prefix (`EPF2`, `EPF3`, or `EPF4`) and ASIC-generation header; the repeated field names differ mainly by prefix.
- Capability-list fields depend on surrounding offset definitions and adjacent chunks to reconstruct the full PCI/PCIe capability chain.

## Risks And Invariants

- Boundary risk: the chunk begins at `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP`; the immediately preceding EPF2 PCIe capability-list and `PCIE_CAP` fields are outside this range.
- Boundary risk: the chunk ends inside `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK`, after the shift definitions and before the corresponding mask definitions.
- Within complete register blocks, each field is expected to have matching `__SHIFT` and `_MASK` constants. The final EPF4 register in this chunk intentionally violates that local completeness because of the line boundary.
- EPF2, EPF3, and EPF4 blocks are highly repetitive. Copying a macro from the wrong endpoint function can silently target the wrong PCI function while retaining the same field name and bit layout.
- Many fields are multi-bit masks, including BAR sizes/types, link speed/width, payload sizes, completion timeout values, MSI table offsets, power allocation values, PASID width, and AER first-error pointer. Consumers must shift and mask together to avoid corrupting adjacent bits.
- AER status and mask fields include similarly named `STATUS`, `MASK`, and `SEVERITY` registers. Mixing these can cause missed errors, stuck status, or incorrect fatal/non-fatal classification.
- MSI and MSI-X fields include enable/mask bits and address/data payloads. Incorrect field use can break interrupt delivery or mask interrupts unexpectedly.
- Header names are global preprocessor symbols. Including incompatible ASIC shift/mask headers in the same translation unit risks macro redefinition or use of a layout from the wrong generation.

## Unresolved Cross-Chunk References

- Earlier EPF2 definitions, including its base PCI config header, PM fields, `PCIE_CAP_LIST`, and `PCIE_CAP`, are outside this chunk.
- Later EPF4 definitions, including the `_MASK` constants for `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK` and subsequent AER/BAR/power/DPA/ACS/PASID/ARI fields, are outside this chunk.
- File-level license text, include guards, earlier NBIO register families, later register families, and the final `#endif` are outside the requested range.
- Register offset macros, base-index macros, generated address metadata beyond the visible comments, access helper macros, and all call sites that read or write these fields are not visible here.
- Hardware reset values, access permissions, side effects, interrupt clear semantics, capability presence rules, and required programming sequences require adjacent generated headers, consumer code, or hardware documentation beyond this macro-only slice.


### chunk_f90d3496b801_0023 lines 53745-56213

# Chunk Research: chunk_f90d3496b801_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 53745-56213

## Scope

This chunk is a generated NBIO 7.7.0 shift/mask header slice for PCI configuration-space register fields under `BIF_CFG_DEV0`. It contains only C preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks. There are no functions, types, enums, inline helpers, or executable statements.

The range starts in the middle of `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK`, after that register's shift definitions and at the mask definitions for correctable PCIe errors. It then covers the remainder of the EPF4 PCIe extended capability tail, complete EPF5 and EPF6 field definitions, and the beginning of EPF7. The range ends in the middle of `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP`, after the first seven shift definitions and before the remaining shifts and all masks for that register.

The visible block contains 2,131 `#define` lines and 332 comment lines. The defines are almost exactly paired as shifts and masks: 1,065 visible `__SHIFT` constants and 1,066 visible `_MASK` constants. The one extra mask is caused by the chunk starting after the EPF4 correctable-error-mask shifts.

## APIs And Data Defined

- The public API is the macro namespace `BIF_CFG_DEV0_EPF{4,5,6,7}_0_*__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF{4,5,6,7}_0_*__<FIELD>_MASK`.
- These macros describe bitfield layout for NBIO PCI/PCIe endpoint-function configuration registers. Consumers combine them with matching offset macros from `nbio_7_7_0_offset.h` and register access helpers such as `REG_GET_FIELD` or `REG_SET_FIELD`.
- Numeric constants use hexadecimal bit positions such as `0x0`, `0x8`, `0x10`, and masks with an `L` suffix such as `0x00000001L`, `0xFFFF0000L`, and `0xFFFFFFFFL`.
- The EPF4 tail covers advanced PCIe capabilities after correctable error masking: advanced error capability/control, header logs, TLP prefix logs, BAR enhanced capability and BAR1-BAR6 controls, power budget capability, dynamic power allocation, ACS, PASID, and ARI.
- EPF5 and EPF6 are complete repeated endpoint-function blocks in this range. Each includes standard PCI config fields, PCI power management, PCIe capability, device/link capability and control, MSI/MSI-X, vendor-specific enhanced capability, PCIe advanced error reporting, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI.
- EPF7 begins with the standard PCI config and early PCIe capability fields: vendor/device ID, command/status, revision/class/header/BIST, BARs, subsystem IDs, ROM/capability pointers, interrupt/min/max fields, vendor capability, power management, SBRN/FLADJ/DBESL, PCIe capability list/capability, and the first part of device capability.

Notable repeated register-field patterns include:

- Standard PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class fields, cache/latency/header/BIST, base-address registers, subsystem IDs, ROM base, interrupt line/pin, and grant/latency fields.
- PCI power management: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL`, with fields for power state, PME enable/status, data select/scale, and PMI data.
- PCIe core capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and version-2 capability/control/status variants.
- Interrupt message capability: MSI list/control/address/data/mask/pending registers and MSI-X list/control/table/PBA registers.
- PCIe AER: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, and TLP prefix logs.
- PCIe extended capabilities: vendor-specific, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI.

## Control Flow

There is no local runtime control flow. The file is compile-time metadata for hardware register access.

The normal consuming flow is:

1. NBIO 7.7.0 code includes `nbio_7_7_0_offset.h` and this shift/mask header.
2. Code selects a register offset macro such as `regBIF_CFG_DEV0_EPF5_0_PCIE_CAP`.
3. Code uses a field macro pair such as `BIF_CFG_DEV0_EPF5_0_PCIE_CAP__DEVICE_TYPE__SHIFT` and `BIF_CFG_DEV0_EPF5_0_PCIE_CAP__DEVICE_TYPE_MASK` through AMD register helper macros.
4. The helper masks, shifts, reads, or updates the field in an MMIO or PCIe configuration-space register.

This chunk can therefore alter driver behavior only indirectly. If a shift or mask is wrong, later register reads may decode the wrong field and later writes may modify the wrong bits, affecting PCIe capability reporting, link control/status handling, interrupt setup, AER policy, BAR sizing/control, power-budget reporting, DPA state, ACS/PASID/ARI features, or endpoint-function configuration.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for NBIO endpoint functions EPF4 through EPF7.
- EPF5 and EPF6 use complete blocks of field constants in this chunk, so their visible state model includes standard PCI config state, PCIe link/device state, MSI/MSI-X state, AER state, BAR enhanced capability state, power and DPA state, ACS security/isolation state, PASID state, and ARI forwarding/state.
- EPF4 state is only partially visible: the chunk starts at the mask half of `PCIE_CORR_ERR_MASK`, then continues through later extended capability state.
- EPF7 state is only partially visible: the chunk includes early standard/PM/PCIe fields and starts `DEVICE_CAP`, but its remaining `DEVICE_CAP` fields and subsequent PCIe device/link/AER/extended capability blocks are outside the range.
- Repeated fields such as `CAP_ID`, `CAP_VER`, `NEXT_PTR`, `VERSION`, `POWER_STATE`, `PME_STATUS`, `MAX_PAYLOAD_SUPPORT`, and BAR size/index fields are part of PCI/PCIe config-space interpretation and should stay aligned with PCIe spec bit locations and the matching generated offset header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and this header. In the visible local tree, direct C inclusion is centralized there.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies the matching `regBIF_CFG_DEV0_EPF*_0_*` register offsets and `_BASE_IDX` constants. The offset header shows EPF5 at address block `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` with base address `0x10145000`, EPF6 at `0x10146000`, and EPF7 at `0x10147000`.
- AMD register helpers/macros outside this chunk, including `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, `REG_GET_FIELD`, and `REG_SET_FIELD`, are the expected consumers of these shifts and masks.
- The chunk depends on generated naming conventions: register comments name the register group, while each define encodes register name, field name, and whether it is a shift or mask.
- Related NBIO generated headers for other ASIC revisions, such as `nbio_7_2_0_sh_mask.h`, carry similar EPF field layouts and can be used as comparison material, but this file remains the NBIO 7.7.0 contract.

## Risks And Invariants

- Field-name and suffix spelling are API. Token-pasting helper macros and direct references require exact names such as `__SHIFT` for shifts and `_MASK` for masks.
- Shift/mask pairs must remain semantically aligned. A mask can compile with the wrong shift, but field extraction or update will silently become wrong.
- The range starts and ends inside register definitions. Chunk-local pair counting is misleading unless neighboring chunks are considered: EPF4 `PCIE_CORR_ERR_MASK` shifts are before line 53745, and EPF7 `DEVICE_CAP` remaining shifts/masks are after line 56213.
- EPF5 and EPF6 are highly repetitive and nearly isomorphic. Copy/paste or generator drift between endpoint functions could compile while targeting the wrong function's register field namespace.
- Shared offsets in the matching offset header are intentional for subfields of the same PCI config dword, for example vendor/device ID, command/status, class-code bytes, interrupt line/pin/min/max, and capability list/control pairs. Duplicate offsets should not be treated as errors without checking field masks.
- Full-width masks such as `0xFFFFFFFFL` for header/TLP log and BAR/base-address fields must remain unsigned-width compatible with their consuming register type.
- Security and virtualization-related fields, especially ACS, PASID, ARI, and AER masks/severity bits, are sensitive. Incorrect field definitions can misreport isolation capabilities or configure the wrong error-handling policy.
- Generated headers should generally be regenerated from the ASIC register database rather than manually edited, because field layout mistakes are hard to detect with ordinary build tests.

## Unresolved Cross-Chunk References

- Lines before 53745 contain the register comment and all `__SHIFT` definitions for `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK`; this chunk only sees the corresponding `_MASK` constants.
- Earlier EPF4 standard PCI, PCIe device/link, MSI/MSI-X, vendor-specific, AER status/severity, and the beginning of correctable-error definitions are outside this chunk.
- Lines after 56213 complete `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP` with `CAPTURED_SLOT_POWER_SCALE`, `FLR_CAPABLE`, and all `DEVICE_CAP` masks, then continue the rest of EPF7's PCIe capability and extended capability blocks.
- Absolute register-address behavior cannot be validated from this shift/mask chunk alone; it requires the matching `nbio_7_7_0_offset.h` offsets/base indexes and the SOC15/NBIO base address machinery.
- Actual runtime use of these EPF4-EPF7 field macros is not visible in this chunk. The local tree directly includes the header from `amdgpu/nbio_v7_7.c`, but no direct C references to the EPF-specific names were found in the main AMD driver source directories searched.
- The generator or original ASIC register database is not present in the chunk, so the authoritative reason for EPF-specific repetition, reserved gaps, and capability-list ordering remains external.


### chunk_509c161d96c4_0024 lines 56214-58654

# Chunk Research: chunk_509c161d96c4_0024

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`, lines 56214-58654.

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header segment. It contains 2,132 `#define` macros over 2,441 lines. The exposed API is entirely preprocessor constants, with no functions, structs, enums, storage, or executable C control flow.

The macros follow the generated naming pattern:

- `BIF_CFG_<device/function/register>__<field>__SHIFT`
- `BIF_CFG_<device/function/register>__<field>_MASK`

Consumers use these constants with register read/modify/write helpers from other AMDGPU code to extract, clear, and encode bitfields in PCIe/NBIO configuration registers.

## Register Families Covered

The chunk begins in the middle of `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP`, carrying only the trailing fields visible in this range: captured slot power scale and FLR capability plus several `DEVICE_CAP` masks.

It then covers the remainder of the `DEV0_EPF7_0` PCIe capability/configuration area:

- PCIe device control/status and link capability/control/status registers, including payload size, read request size, error enables, FLR initiation, ASPM/link power management, retraining, bandwidth notification, and link status fields.
- PCIe capability 2/control 2/status 2/link 2 fields, including completion timeout, ARI, atomics, IDO, LTR, OBFF, 10-bit tags, emergency power reduction, target link speed, link equalization, speed disable, compliance preset/de-emphasis, and autonomous speed disable fields.
- MSI and MSI-X capability registers: capability list IDs, next pointers, MSI enable and multiple-message fields, 64-bit and per-vector mask support, message address/data fields, mask and pending vectors, MSI-X table/PBA offsets and BAR indicators.
- Vendor-specific enhanced capability registers.
- Advanced Error Reporting registers, including uncorrectable status/mask/severity, correctable status/mask, AER capability/control, header logs, and TLP prefix logs.
- PCIe BAR enhanced capability registers for BAR1 through BAR6, including BAR implemented flags, size-supported fields, resize controls, and BAR index fields.
- Power budget, dynamic power allocation, ACS, PASID, and ARI enhanced capability registers.

At line 56974 the address block changes to `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`. The chunk then defines the `DEV1_EPF0_0` register bitfields from the beginning of that endpoint/function configuration space:

- Standard PCI configuration header fields: vendor/device ID, command, status, revision/class code fields, cache line, latency, header type, BIST, BAR1-BAR6, CardBus CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor, power management, USB-related `SBRN`, `FLADJ`, and `DBESL_DBESLD` capability fields.
- PCIe capability registers analogous to `DEV0_EPF7_0`: device/link capability, control, status, second-generation capability/control/status, MSI/MSI-X, vendor-specific enhanced capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, LTR, ARI, data link feature, and 16 GT/s PHY capability fields.
- Virtual Channel registers for port VC capability/control/status and VC0/VC1 resource capability/control/status.
- Secondary PCIe extended capability fields: link control 3, lane error status, and lane equalization control for lanes 0-15.
- 16 GT/s lane equalization and parity mismatch status fields for lanes 0-15.
- PCIe margining capability fields: port capability/status and per-lane margining control/status for lanes 0-15.

The chunk ends just after the next address block begins, `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, with complete `VENDOR_ID` and `DEVICE_ID` shift/mask pairs and only the first visible `COMMAND` field shift (`IO_ACCESS_EN__SHIFT`).

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register order, grouped by comments naming each register and address block. Semantically, the data flow in users of this header is:

1. Include this header together with matching offset headers and AMDGPU register access helpers.
2. Read a hardware register or prepare a register value.
3. Use a `*_MASK` to isolate or clear a field.
4. Use a matching `*_SHIFT` to decode or encode that field.

The correctness of downstream control flow depends on each `SHIFT` matching its companion `MASK` and the matching register address from other generated headers.

## State And Side Effects

This file defines compile-time constants only. It does not allocate state or directly mutate hardware. The represented state is external hardware/PCIe configuration state in NBIO BIF configuration registers.

Important visible state classes include:

- Error state and policy: correctable/uncorrectable/fatal error status, masks, severities, AER logging, ECRC generation/checking, and TLP prefix logging.
- Link state and policy: negotiated/current speed and width, retraining, link disable, equalization, 16 GT/s status, lane errors, lane margining, and DRS/autonomous bandwidth fields.
- Capability advertisement and enablement: FLR, MSI/MSI-X, ARI, ACS, PASID, LTR, OBFF, atomics, 10-bit tags, DPA, power budget, data link features, and vendor-specific capabilities.
- Address/resource state: BAR size support and resize controls, ROM base enable/address, MSI/MSI-X table and PBA BAR/offset fields.

## Dependencies

Visible dependencies are naming and generation contracts rather than C symbols:

- Register offsets and base addresses are not defined here; consumers must pair these masks with the corresponding `nbio_7_7_0_offset.h` or similar generated address headers.
- Field access depends on AMDGPU/NBIO helper macros or functions elsewhere, typically using `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or generated register accessor patterns.
- The bit layouts mirror PCI/PCIe capability structures, so semantic interpretation also depends on PCIe specification concepts such as MSI/MSI-X, AER, ACS, PASID, ARI, LTR, VC, DPA, DLF, 16 GT/s PHY, and lane margining.
- The `DEV0_EPF7_0`, `DEV1_EPF0_0`, and `DEV1_EPF1_0` prefixes encode hardware endpoint/function instances; code must use the prefix matching the actual NBIO device/function being accessed.

## Risks

- Boundary risk: the chunk starts inside `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP`, so a merged report must combine this with the previous chunk to describe the full `DEVICE_CAP` register.
- Boundary risk: the chunk ends inside `BIF_CFG_DEV1_EPF1_0_COMMAND`; only `IO_ACCESS_EN__SHIFT` is visible, while the rest of the command field shifts/masks are in the next chunk.
- Copy/paste risk is high because many capability blocks repeat across endpoint/function prefixes. A consumer using a `DEV0_EPF7_0` mask with a `DEV1_EPF0_0` offset, or mixing lane numbers, could silently manipulate the wrong field.
- Width risk: many masks use `L` suffixes and include 32-bit high bits such as `0x80000000L`; code should use unsigned 32-bit register types consistently to avoid signedness surprises.
- Register access risk: status fields such as PCIe/AER error bits may have write-one-to-clear or hardware-updated behavior in the actual register, but this header only exposes masks. Correct access semantics must come from the register specification and calling code.
- Capability enable risk: fields for FLR, link retrain/disable, ARI, ACS, PASID, MSI/MSI-X, DPA, and equalization can affect device visibility, interrupt routing, isolation, power, or link stability when written by consumers.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the beginning of `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP` and likely the address block context for `DEV0_EPF7_0`.
- The following chunk is needed for the rest of `BIF_CFG_DEV1_EPF1_0_COMMAND` and the continuation of the `DEV1_EPF1_0` address block.
- Offset definitions for all registers in this range are outside this `_sh_mask.h` chunk and must be resolved from companion generated offset headers.
- Any driver behavior using these macros is outside this chunk; no call sites or register access sequences are visible here.


### chunk_62041355e3f4_0025 lines 58655-61100

# Chunk Research: chunk_62041355e3f4_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 58655-61100

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 shift/mask header. It contains preprocessor constants only: register-field `__SHIFT` values and positioned `_MASK` values for PCI/PCIe configuration-space fields under the NBIO BIF config blocks. There are no C functions, structs, enums, inline helpers, storage definitions, includes, conditionals, or executable statements in this line range.

The requested range contains 2,132 `#define` entries: 1,066 shift constants and 1,066 mask constants. The chunk starts inside the `BIF_CFG_DEV1_EPF1_0_COMMAND` register definition and ends inside the `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS` register definition.

## APIs And Macro Surface

The exported API is the macro namespace itself. Driver code that includes this header can use each register-field pair to build or decode register values:

- `BIF_CFG_DEV1_EPF1_0_<REG>__<FIELD>__SHIFT` gives the low bit position for a field in DEV1 endpoint function 1 config space.
- `BIF_CFG_DEV1_EPF1_0_<REG>__<FIELD>_MASK` gives the already-positioned bit mask for that field.
- `BIF_CFG_DEV2_EPF0_0_<REG>__<FIELD>__SHIFT` and `_MASK` provide the same service for DEV2 endpoint function 0 config space.

Visible `DEV1_EPF1` register groups include:

- Standard PCI header fields from the tail of `COMMAND` through status, revision, class, cache line, latency, header, BIST, BAR1-BAR6, CIS pointer, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min grant, max latency, vendor capability, and writeable adapter ID aliases.
- Power-management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, plus USB-related `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- Core PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capabilities: MSI and MSI-X capability list, control, address/data, mask, pending, table, and PBA fields.
- PCIe enhanced capabilities: vendor-specific, Advanced Error Reporting, BAR enhanced capability, power budget, Dynamic Power Allocation, Access Control Services, PASID, and ARI fields.

Visible `DEV2_EPF0` register groups include:

- Standard PCI header and PCIe core capability fields similar to the DEV1_EPF1 block, beginning with `VENDOR_ID`, `DEVICE_ID`, and the complete `COMMAND` block.
- MSI/MSI-X, vendor-specific enhanced capability, Virtual Channel capability and resource registers, Advanced Error Reporting, BAR enhanced capability, power budget, and Dynamic Power Allocation fields.
- Secondary PCIe, link-control 3, lane error status, 8.0 GT/s per-lane equalization control for lanes 0-15, ACS, PASID, Latency Tolerance Reporting, ARI, Data Link Feature, and 16.0 GT/s PHY enhanced capability fields.
- 16.0 GT/s status and training fields: link status, parity mismatch status, and lane 0-15 downstream/upstream transmit preset controls.
- PCIe margining enhanced capability fields: port capability/status and lane margining control/status blocks for lanes 0-5, with the final lane 5 status mask set incomplete at the range boundary.

Representative field categories include PCI command enables, status/error bits, class/revision identifiers, BAR payloads, capability IDs and next pointers, power state and PME controls, PCIe device/link capability and control bits, MSI/MSI-X metadata, AER correctable/uncorrectable error bits, ACS/PASID/ARI enablement, VC resource configuration, DPA substate power allocation, lane equalization presets, 16 GT/s link equalization status, data-link feature support, and PCIe margining lane payload/status fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative file order:

1. Complete most of `BIF_CFG_DEV1_EPF1_0_COMMAND` after the first shift macro that appears in the previous chunk.
2. Enumerate the remainder of the DEV1_EPF1 PCI/PCIe configuration-space field masks and shifts through ARI control.
3. Enter the visible `addressBlock: nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` marker.
4. Enumerate DEV2_EPF0 standard PCI, PCIe, MSI/MSI-X, VC, AER, BAR, power, DPA, secondary PCIe, lane equalization, ACS/PASID/LTR/ARI/DLF, 16 GT/s PHY, and margining fields.
5. Stop in the middle of the DEV2_EPF0 lane 5 margining status register.

Actual control flow lives in external AMDGPU code that includes this header, reads or writes the corresponding hardware registers, and applies these masks and shifts through register access helpers.

## State And Data Semantics

The chunk defines no software-owned mutable state. It describes hardware register layout: which bits in PCIe configuration-space registers represent particular control, capability, and status fields.

Important state represented by the macros:

- Device identity and enumeration state: vendor/device IDs, class/subclass/prog-if, revision IDs, header type, BARs, capability pointers, subsystem IDs, and interrupt routing fields.
- PCI command/status state: I/O and memory access enables, bus mastering, SERR/parity handling, interrupt disable, capability-list presence, abort/error status, and parity-error detection.
- Power-management state: D-state selection, PME enable/status, data select/scale, auxiliary current, D1/D2 support, bus power enable, and PM data.
- PCIe device/link state: max payload/read request size, relaxed ordering, no-snoop, error-reporting enables, phantom functions, extended tags, link speed/width, ASPM/L0s/L1 controls, common clock, retraining, bandwidth management, target link speed, equalization requests, and link status flags.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- Resource and isolation state: BAR enhanced controls, ACS capability/control, PASID capability/control, ARI capability/control, VC resource capability/control/status, and LTR latency values.
- Interrupt state: MSI/MSI-X enablement, multi-message capability/enable fields, 64-bit addressing, per-vector masking, MSI payloads, MSI-X table/PBA metadata, and pending/mask bits.
- Link training and signal-integrity state: 8 GT/s lane equalization presets, 16 GT/s equalization completion/phases/request bits, parity mismatch status, 16 GT/s lane transmit presets, and PCIe margining port/lane control and status payloads.

The macros use a mix of 8-bit, 16-bit, and 32-bit-looking masks, all expressed as C integer literals with an `L` suffix. Some masks cover full registers, for example BAR payloads and log words. Others cover single-bit flags or packed multi-bit numeric fields that callers must shift and mask correctly.

## Dependencies

Direct dependencies are limited to the C preprocessor and the generated AMD register naming convention. This file segment provides field positions only; it does not define register addresses or access methods.

Expected companion dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, which provides matching `regBIF_CFG_*` address macros and base index constants.
- AMDGPU/NBIO/PCIe register access helpers that read, write, or read-modify-write MMIO or PCI configuration-space registers.
- Bitfield helper idioms used elsewhere in AMDGPU, where callers combine `_MASK` and `__SHIFT` constants to insert or extract field values.
- Hardware documentation or generated metadata outside this chunk for reset values, read/write permissions, write-one-to-clear behavior, side effects, legal enumerated values, and required sequencing.

No local include dependency, function dependency, or data dependency is introduced by the chunk itself.

## Risks And Edge Cases

- This is hardware ABI data. A wrong shift or mask can make external code program the wrong PCIe config bits, affecting enumeration, BAR decoding, bus mastering, interrupts, power management, AER, ACS/PASID/ARI isolation, lane equalization, or margining.
- The chunk begins and ends inside register definitions. Auditing only this range can miss fields required to treat `BIF_CFG_DEV1_EPF1_0_COMMAND` and `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS` as complete registers.
- Status fields and control fields are interleaved in the same header style. Callers must know from the hardware spec whether a field is read-only, writeable, write-one-to-clear, sticky, strap-derived, or side-effecting.
- Reserved-looking or full-register masks are not evidence that every bit is safe to write. Read-modify-write code should preserve unrelated and reserved bits unless the hardware programming guide says otherwise.
- PCIe capability lists contain `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields, but this chunk does not validate capability-chain topology. Incorrect offsets or stale companion address macros would break config-space traversal.
- Repeated per-lane blocks for lanes 0-15 and margining lanes are mechanically regular. Manual edits are easy to misapply to the wrong lane or to desynchronize shift/mask pairs.
- Multi-bit fields such as link width, target link speed, max payload size, VC arbitration tables, PASID width, LTR latency, equalization presets, and margining payloads require legal encoded values from outside this header.

## Unresolved Cross-Chunk References

- Line 58655 starts after `BIF_CFG_DEV1_EPF1_0_COMMAND__IO_ACCESS_EN__SHIFT` at line 58654. The register comment and that first shift macro are in the previous chunk, while this chunk contains the rest of the `COMMAND` shifts and all visible `COMMAND` masks.
- The preceding DEV1_EPF1 `VENDOR_ID` and `DEVICE_ID` blocks are outside this range, so this chunk does not contain the full DEV1_EPF1 config-space map from its beginning.
- The DEV2_EPF0 address block begins at line 59625, but this chunk does not include any higher-level description of why DEV2_EPF0 differs from DEV1_EPF1; that must come from adjacent generated address/header metadata or driver call sites.
- Line 61100 ends before `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS__LANE_5_MARGIN_PAYLOAD_STATUS_MASK` at line 61101. The next chunk completes lane 5 status and continues with lane 6 and later margining blocks.
- Register addresses, base indices, reset defaults, access widths, side-effect semantics, and the driver paths that consume these constants are outside this line range and must be resolved from companion offset headers, call sites, or hardware documentation.


### chunk_7cb6c97e9e75_0026 lines 61101-63554

# Chunk Research: chunk_7cb6c97e9e75_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 61101-63554

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice. It contains PCI/PCIe configuration-space bitfield constants only: 2,145 `#define` lines, with 1,077 `__SHIFT` definitions and 1,068 `_MASK` definitions. There are no functions, structs, enums, executable statements, include directives, or conditional compilation blocks in the requested range.

The range starts at the final mask for `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS`, then completes the remaining visible EPF0 lane margining definitions for lanes 6-15. It then covers full generated mask/shift blocks for `BIF_CFG_DEV2_EPF1_0_*` and `BIF_CFG_DEV2_EPF2_0_*` endpoint-function PCI configuration spaces. The last section starts the `nbio_pcie0_bifplr0_cfgdecp` address block and runs through the early bridge/root-port `BIFPLR0_0_*` PCIe capability fields, ending mid-register in `BIFPLR0_0_LINK_CAP`.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU register helpers. Each field is normally represented by:

- `REGISTER__FIELD__SHIFT`: low bit index for `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned bit mask for `FIELD`.

Representative groups in this range include:

- `BIF_CFG_DEV2_EPF0_0_LANE_6_MARGINING_LANE_CNTL__LANE_6_RECEIVER_NUMBER__SHIFT` and corresponding masks for lane margining command fields.
- `BIF_CFG_DEV2_EPF1_0_COMMAND__BUS_MASTER_EN_MASK`, `BIF_CFG_DEV2_EPF1_0_STATUS__CAP_LIST_MASK`, and the conventional PCI endpoint header fields for EPF1.
- `BIF_CFG_DEV2_EPF1_0_PCIE_UNCORR_ERR_STATUS__COMPLETION_TIMEOUT_STATUS_MASK`, AER status/mask/severity fields, correctable-error fields, and log fields.
- `BIF_CFG_DEV2_EPF2_0_MSI_MSG_CNTL__MSI_EN_MASK`, MSI/MSI-X table and pending-bit fields, and matching 64-bit message-data variants.
- `BIF_CFG_DEV2_EPF1_0_PCIE_ACS_*`, `PCIE_PASID_*`, and `PCIE_ARI_*` extended-capability fields, repeated for EPF2.
- `BIFPLR0_0_COMMAND`, `BIFPLR0_0_SECONDARY_STATUS`, `BIFPLR0_0_MEM_BASE_LIMIT`, `BIFPLR0_0_PREF_BASE_LIMIT`, `BIFPLR0_0_PMI_*`, `BIFPLR0_0_DEVICE_*`, and the visible prefix of `BIFPLR0_0_LINK_CAP`.

These names are part of a token-pasting contract. Helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and related AMDGPU register-access macros construct these symbols from register and field tokens, so both the spelling and numeric values are externally significant.

## Register Families Covered

The first visible family finishes EPF0 PCIe margining metadata:

- One carry-in line for lane 5 margining status payload mask.
- Lanes 6-15 margining control and status pairs.
- Per-lane fields are repeated with a stable layout: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and margin payload/status payload at bits 8-15.

The EPF1 and EPF2 families are near-identical endpoint-function configuration blocks:

- Conventional PCI config header fields: vendor/device IDs, command/status, revision/class code, cache line, latency, header type, BIST, six BARs, CardBus CIS pointer, subsystem IDs, ROM base, capability pointer, interrupts, min grant, and max latency.
- Vendor and power-management capability fields: vendor capability list, adapter ID, PMI capability, PME support, power state, PME enable/status, data select/scale, and power-management data.
- PCIe capability fields: device/link capabilities, controls, statuses, second-generation device/link fields, completion timeout controls, OBFF, atomic operation controls, LTR, emergency power reduction, DRS, and equalization/compliance status.
- MSI and MSI-X fields: capability list metadata, enable/multiple-message controls, address/data registers, masks, pending bits, table offsets, PBA offsets, function mask, and table size.
- Vendor-specific PCIe extended capability fields and advanced error reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, TLP prefix logs, and ECRC controls.
- BAR enhanced capability/control fields for BAR1-BAR6, power-budgeting fields, dynamic power allocation capability/status/control and per-substate allocations.
- Access Control Services, PASID, and ARI extended capability/control fields.

The final visible BIFPLR0 block is a PCIe/root-port or bridge-like config block:

- Conventional header and bridge-window fields: bus numbering, IO base/limit, secondary status, memory base/limit, prefetchable memory base/limit and upper dwords, IO high dword, ROM base, interrupt line/pin, and external bridge control.
- Capability prefix fields: vendor capability list, PMI capability/status/control, PCIe capability, device capability/control/status, and the beginning of link capability.

## Control Flow

There is no local runtime control flow. The file is compile-time metadata arranged as comment-delimited register groups followed by shift definitions and mask definitions.

The consuming flow is indirect:

1. NBIO 7.7.0 code includes this header together with the matching offset header.
2. Driver code selects a register offset such as `regBIF_CFG_DEV2_EPF1_0_VENDOR_ID`, `regBIF_CFG_DEV2_EPF2_0_VENDOR_ID`, or `regBIFPLR0_0_LINK_CAP`.
3. Register helpers read, update, or decode a 16-bit or 32-bit hardware config value by applying the `__SHIFT` and `_MASK` constants from this file.
4. Hardware-visible PCIe configuration, status, interrupt, error-reporting, power-management, or capability state changes occur outside this header.

No ordering rules, polling loops, reset sequencing, side-effect handling, or write-one-to-clear behavior is expressed here.

## State And Semantics

The chunk defines hardware register layout, not software state. Each macro describes where a named field lives in a PCI/NBIO configuration word.

State represented by these fields includes:

- PCI command enables, status/error bits, class-code identity, BAR layout, ROM enable/base, subsystem IDs, interrupt routing, and capability-list linkage.
- PCIe device/link capability, control, and status state, including payload/read-request sizing, relaxed ordering, no-snoop, error reporting enables, completion timeout control, LTR, OBFF, atomic operation support, emergency power reduction, link speed/width, ASPM, clock power management, bandwidth notifications, and equalization status.
- MSI/MSI-X message routing state, table/PBA offsets, mask/pending bits, enable bits, and 64-bit message variants.
- AER state for uncorrectable and correctable error classes, masks, severities, ECRC generation/check controls, header logs, and TLP prefix logs.
- Power-management state through PMI and DPA fields, including PME support/status, D-state control, power budget data, and DPA substates.
- Security/virtualization capability fields such as ACS source validation, translation blocking, request/completion redirect, upstream forwarding, egress control, direct translated P2P, PASID enable/execution/privileged mode, and ARI forwarding/function group fields.
- Bridge/root-port window state in the BIFPLR0 prefix, including IO, memory, and prefetchable memory base/limit fields.

The masks are already shifted into register position. Consumers must either use the established field helpers or apply the mask/shift pairing consistently. The constants do not encode access type: a field may be read-only capability, read/write control, sticky status, write-one-to-clear status, reserved, or hardware-defined side-effect state.

## Dependencies

- Direct include consumer in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h`.
- Matching offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`. Visible examples include `regBIF_CFG_DEV2_EPF0_0_LANE_6_MARGINING_LANE_CNTL` at `0x1411c`, `regBIF_CFG_DEV2_EPF1_0_VENDOR_ID` at `0x14400`, `regBIF_CFG_DEV2_EPF2_0_VENDOR_ID` at `0x14800`, and `regBIFPLR0_0_LINK_CAP` at `0x400019`, all with base index 5 in that offset header.
- AMDGPU register helper infrastructure supplies the token-pasting and MMIO/config-space access patterns, including `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` usages visible in `nbio_v7_7.c`.
- Correct operation depends on using the same generated ASIC database for offsets and masks. This file alone does not provide register addresses, default values, access permissions, or reset values.
- Similar NBIO/NBIF versions have corresponding generated shift/mask headers. They are useful for comparison but should not be treated as interchangeable because device/function/register namespaces and bit definitions can diverge by ASIC version.

## Risks And Invariants

- Every macro is a hardware ABI constant. A one-bit error in a shift or mask can compile cleanly while corrupting adjacent PCIe configuration fields.
- The repeated EPF1 and EPF2 blocks are structurally similar. Copy/paste or generator mistakes can be hard to detect because the names and masks look plausible across both endpoint functions.
- Lane margining definitions are index-sensitive. Lanes 6-15 share the same layout but different lane-numbered symbols; using a lane 7 mask with a lane 6 register token would be a semantic bug even if the numeric layout matches.
- Capability-list fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` define linked PCI/PCIe capability chains. Incorrect masks or offsets can break capability discovery or cause consumers to parse the wrong structure.
- AER status, mask, and severity fields have nearly identical names with different semantics. Consumers must not treat status bits, mask bits, and severity bits as interchangeable.
- Full-width masks such as `0xFFFFFFFFL` appear for BARs, MSI addresses, header logs, TLP prefix logs, and similar payload fields. They are not evidence that all bits are always writable.
- Reserved fields are explicitly named in some registers. These masks describe bit positions but do not license arbitrary writes to reserved hardware bits.
- The chunk has artificial boundaries. The first line is a carry-in mask from a register that started earlier, and the ending `BIFPLR0_0_LINK_CAP` group is incomplete inside this range.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `BIF_CFG_DEV2_EPF0_0_LANE_5_MARGINING_LANE_STATUS` comment and its shift definitions. This range only includes `LANE_5_MARGIN_PAYLOAD_STATUS_MASK` at line 61101.
- Earlier EPF0 lane margining definitions for lanes 0-5 are outside this range. A merged report should combine them with the lane 6-15 definitions here to describe the complete EPF0 margining set.
- The next chunk is needed for the rest of `BIFPLR0_0_LINK_CAP`. This range ends after `ASPM_OPTIONALITY_COMPLIANCE__SHIFT`; the `PORT_NUMBER__SHIFT` and all `BIFPLR0_0_LINK_CAP` masks continue after line 63554.
- Later BIFPLR0 capability, AER, link, lane, and extended capability fields are outside this chunk, so this report covers only the beginning of the `nbio_pcie0_bifplr0_cfgdecp` address block.
- Runtime access permissions, write-one-to-clear behavior, reset values, reserved-bit requirements, and side effects must be resolved from hardware documentation or consumer code. This generated header only supplies field positions and masks.


### chunk_b6913277c936_0027 lines 63555-65973

# Chunk Research: chunk_b6913277c936_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 63555-65973

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header for AMD GPU PCIe/NBIO registers. It contains C preprocessor `#define` constants only: each visible register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range.

The range starts inside the `BIFPLR0_0_LINK_CAP` field block, continues through most of the `addressBlock: nbio_pcie0_bifplr0_cfgdecp` PCIe capability and enhanced-capability field definitions, then transitions at line 65865 into `addressBlock: nbio_pcie0_bifplr1_cfgdecp`. It ends inside the `BIFPLR1_0_SECONDARY_STATUS` field block.

## APIs And Data Defined

The public API surface is the generated macro namespace itself. Consumers include this header and use constants named like `BIFPLR0_0_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR0_0_<REGISTER>__<FIELD>_MASK` to extract, insert, or update bitfields in NBIO PCIe configuration registers. The same pattern begins for `BIFPLR1_0_*` near the end of the chunk.

Major visible `BIFPLR0_0` field groups include:

- PCIe base capability fields for link, slot, root, Device Capabilities 2, Device Control 2, Device Status 2, Link Capabilities 2, Link Control 2, Link Status 2, and minimal Slot Cap/Control/Status 2 reserved fields.
- MSI, SSID, MSI map, and vendor-specific capability-list/header fields.
- Virtual Channel capability/resource fields for VC0 and VC1, including TC/VC maps, arbitration capability/table-offset fields, resource controls, and negotiation status bits.
- Device serial-number fields and Advanced Error Reporting fields: uncorrectable status/mask/severity, correctable status/mask, AER capability/control, TLP header/prefix logs, root error command/status, and source ID fields.
- Secondary PCIe enhanced capability fields, Link Control 3, lane error status, and per-lane equalization controls for lanes 0-15.
- Access Control Services capability/control fields, including source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, and enhanced capability/E2E TLP prefix related bits.
- Multicast capability/control/address/receive/block/overlay BAR fields.
- L1 PM substate capability/control fields, including ASPM/PCI-PM L1.1/L1.2 support, common-mode restore time, T_POWER_ON scale/value, and LTR L1.2 threshold fields.
- Downstream Port Containment fields and Root Port PIO error fields: DPC capabilities, control/status, source ID, PIO status/mask/severity/system-error/exception fields, and PIO header/prefix logs.
- Extended Speed Mode fields: ESM capability-list/header/status/control, large bitmaps of supported ESM data rates from 8.0 GT/s through 28.0 GT/s, and per-lane 20GT/25GT equalization preset fields for lanes 0-15.
- Data Link Feature, 16GT PHY, PCIe lane margining, CCIX, CCIX transaction, and 32GT link capability/control/status fields.

The final part defines the beginning of `BIFPLR1_0` bridge-style PCI configuration field macros: vendor/device IDs, command/status, revision/interface/class fields, cache line/latency/header/BIST, subordinate-bus numbering, I/O base/limit, and the start of secondary-status bits.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through code that reads or writes PCIe/NBIO configuration registers:

1. Driver code includes this generated `*_sh_mask.h` file along with generated offset headers for the same ASIC.
2. Register helper macros use the `__SHIFT` and `_MASK` constants to encode field values, mask off existing bits, or decode register values returned by MMIO/PCIe config-space reads.
3. Higher-level PCIe/NBIO logic can branch on decoded fields such as link speed/width, equalization status, AER/DPC error status, ACS capability, DLF support, margining readiness, CCIX capability, or BIFPLR1 bridge command/status fields.

The chunk therefore supplies the bit-layout contract used by executable code elsewhere. A wrong shift or mask compiles cleanly but can make later driver logic observe the wrong capability bit, clear the wrong sticky status bit, or program the wrong control field.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state fields for later consumers.

State represented by the visible macros includes:

- PCIe link capability, control, and status state, including negotiated speed/width, retraining, common clock configuration, ASPM/L1 exit latency, target link speed, link equalization, de-emphasis, compliance/SOS controls, and 16GT/32GT-specific status.
- Hot-plug slot capability/control/status state and root PME/error reporting state.
- PCIe error reporting state across AER, DPC, root-port PIO, TLP header logs, TLP prefix logs, source IDs, severity masks, and interrupt/report enable bits.
- Capability-chain metadata state through repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields on enhanced capability list headers.
- PCIe services/capabilities state for MSI, SSID, MSI mapping, vendor-specific capability data, VC resources, ACS, multicast, L1 PM substates, DLF, margining, CCIX, and CCIX transaction mode.
- Per-lane PHY training and test state for 16GT equalization, 20GT/25GT ESM equalization presets, and margining control/status on lanes 0-15.
- The beginning of BIFPLR1 bridge configuration state, including command enables, error/status flags, class code bytes, bus numbering, I/O window limits, and secondary-status error flags.

Many status fields are likely write-one-to-clear or read-sensitive in hardware, but this header does not encode access semantics. It only names bit positions and masks.

## Dependencies

- This chunk depends on the rest of `nbio_7_7_0_sh_mask.h` for a complete ASIC macro API. The line range is not a standalone header and has no local include guard.
- The matching offset/address definitions for these register names are expected in the companion NBIO 7.7.0 offset header under the same `asic_reg/nbio` generated family. This chunk provides field layouts, not register addresses.
- Consumers depend on AMDGPU/NBIO register access helpers and common bitfield helpers that apply masks and shifts. Those helpers are outside this chunk.
- The macro names must match generated register-list code and token-pasting conventions. Register base names such as `BIFPLR0_0_PCIE_UNCORR_ERR_STATUS` and `BIFPLR1_0_COMMAND` are part of the compile-time API.
- PCIe semantics are inherited from the hardware register specification: capability-list headers, AER, VC, ACS, DPC, L1 PM substates, DLF, lane margining, CCIX, and bridge configuration fields all rely on external PCIe/NBIO definitions not present in this chunk.

## Risks And Invariants

- Exact shift/mask pairing is the core invariant. For each field, the `__SHIFT` value must correspond to the low bit of the matching `_MASK`; changing either side silently corrupts field encode/decode.
- Numeric suffixes and lane numbers are significant. Repeated lane blocks for lanes 0-15 at 16GT, 20GT, 25GT, and margining have nearly identical masks; copy or generation errors can target the wrong lane while still compiling.
- Several fields intentionally use reserved or sparse bit ranges. Validators should not assume masks are contiguous from bit 0 or that unused gaps imply missing fields.
- Repeated enhanced capability headers have the same `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layout with different register prefixes. Prefix identity is still important because token-pasting consumers select fields by register name.
- Error-status, error-mask, and error-severity blocks share similar field names but have different semantic roles. Mixing macros between these groups would be a serious behavioral bug even when bit positions match.
- Some fields have names ending in `MASK` within a register whose macro suffix also ends in `_MASK`, for example `BIFPLR0_0_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. This double `MASK` spelling is generated API and should not be "cleaned up."
- Boundary-local completeness checks will be misleading: the chunk begins after the first `BIFPLR0_0_LINK_CAP` shift definitions and ends before all `BIFPLR1_0_SECONDARY_STATUS` mask definitions plus following BIFPLR1 blocks.
- Manual edits to this file are high risk because generated headers are broad hardware contracts. Even whitespace-preserving renames can break code that references exact macro identifiers.

## Unresolved Cross-Chunk References

- Lines before 63555 contain the start of `BIFPLR0_0_LINK_CAP` and earlier BIFPLR0 fields such as Device Status. This chunk only shows the tail of `LINK_CAP` and cannot verify that all its shifts and masks are complete.
- Lines after 65973 contain the remainder of `BIFPLR1_0_SECONDARY_STATUS`, additional BIFPLR1 bridge window/base/limit fields, later BIFPLR1 PCIe capability fields, and the eventual close of the generated header.
- Register offsets and base indices are not visible here; the companion offset header is required to map these field masks to actual MMIO/config-space addresses.
- The driver code paths that consume these macros are outside the chunk, so actual access ordering, locking, polling, interrupt handling, and write-one-to-clear behavior cannot be confirmed from this range alone.
- The generator input or hardware database for NBIO 7.7.0 is not present, so the authoritative reason for reserved fields, sparse masks, capability-list ordering, and ESM data-rate coverage remains external.


### chunk_3e084904022d_0028 lines 65974-68383

# Chunk Research: chunk_3e084904022d_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 65974-68383

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice for the `BIFPLR1_0` PCIe/NBIO register namespace. It contains 2,166 `#define` constants and 244 `//REGISTER` grouping comments. There are no C functions, structs, enums, executable statements, include directives, or local conditionals in this range.

The range starts in the middle of `BIFPLR1_0_SECONDARY_STATUS`: the first visible lines are the later shift definitions and all mask definitions for that register. It ends in the middle of `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT`, with only the first shift definition for that final register visible. The complete chunk is therefore field metadata rather than a self-contained software module.

## APIs And Data Defined

The public API exposed by this chunk is a large set of preprocessor symbols consumed by AMD register helper macros. Each field is represented by paired constants:

- `BIFPLR1_0_<REGISTER>__<FIELD>__SHIFT`: the bit position of the field.
- `BIFPLR1_0_<REGISTER>__<FIELD>_MASK`: the already-positioned bit mask.

The visible register groups cover several PCI/PCIe configuration and extended-capability families:

- PCI bridge configuration and legacy capability metadata: memory and prefetchable memory base/limit windows, upper prefetchable address dwords, high IO base/limit, capability pointer, ROM base address, interrupt line/pin, external bridge control, vendor capability list, adapter/subsystem ID, and power-management capability/status-control fields.
- Core PCIe capability metadata: capability list, PCIe capability, device/link/slot/root capability, control, and status registers, including second-generation capability/control/status registers such as completion timeout, ARI, atomic operations, IDO, LTR, OBFF, lane equalization, and speed-vector fields.
- MSI and subsystem capabilities: MSI capability list/control/address/data registers, SSID capability, and MSI map capability fields.
- PCIe extended capabilities: vendor-specific extended capability, virtual channel capability/resource control/status, device serial number, AER, secondary PCIe capability, ACS, multicast, L1 PM substates, downstream port containment, data-link feature, PHY 16GT, margining, CCIX, and ESM capability blocks.
- Error reporting and diagnostics: AER uncorrectable/correctable error status, mask, and severity fields; advanced error capability/control; header and TLP prefix log dwords; root error command/status; error source IDs; DPC status/error source; RP PIO status/mask/severity/system-error/exception maps and logs.
- Per-lane link training and signal-integrity metadata: PCIe lane equalization control for lanes 0-15, 16GT lane equalization control for lanes 0-15, margining lane control/status for lanes 0-15, 20GT ESM lane equalization control for lanes 0-15, and the start of 25GT ESM lane equalization control for lanes 0-5.
- ESM/CCIX speed and equalization metadata: PCIe ESM headers/status/control, ESM capability bitmaps for fine-grained data rates, CCIX capability and required/optional ESM support, CCIX ESM status/control, link reach, retimer, calibration, timeout, and per-lane downstream/upstream TX preset fields.

The values are hexadecimal integer literals with `L` suffixes. Field widths range from single-bit flags to full 32-bit payload/log registers using `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The only local structure is the ordering of preprocessor definitions under generated grouping comments.

The implied external control flow is in AMD GPU/NBIO code that includes this header:

1. Driver code selects a BIFPLR1_0 register address from a companion address or offset header.
2. A register helper macro token-pastes a register and field name into the `__SHIFT` and `_MASK` symbols defined here.
3. The helper reads, writes, or read-modify-writes the PCIe/NBIO register.
4. Hardware state changes or status bits are observed according to the selected PCIe capability, error-reporting, power-management, lane-training, margining, ESM, or CCIX field.

This chunk does not encode ordering rules, polling loops, write-one-to-clear behavior, locking, delays, reset sequencing, or capability discovery logic.

## State And Semantics

The constants have no storage and mutate no software state. They describe hardware register fields whose state is owned by the NBIO/PCIe block.

Visible fields map to several kinds of hardware state:

- Address-window and enumeration state: bridge memory, prefetchable memory, IO ranges, ROM enable/base, bus-facing capability pointers, interrupt routing, and subsystem IDs.
- PCIe link and device policy: payload size, read request size, relaxed ordering, no-snoop, extended tags, completion timeouts, ARI, atomic operation controls, LTR, OBFF, equalization controls, target link speed, ASPM/L1 substates, and slot/root controls.
- Error and containment state: correctable/uncorrectable AER status, masks, severity, root error command/status, DPC trigger/status bits, RP PIO error class maps, system-error routing, exception routing, source IDs, and diagnostic TLP/header logs.
- Virtualization and routing capabilities: virtual channel arbitration/resource controls, ACS capability/control fields, multicast address/receive/block/overlay BAR fields, and MSI/MSI-map data.
- Link training and physical-layer state: lane error status, per-lane equalization presets/cursors, 16GT parity mismatch status, margining receiver/type/usage/payload control and status, ESM-supported data-rate bitmaps, ESM enable/calibration/status, retimer/link-reach fields, and 20GT/25GT lane TX preset metadata.

The masks and shifts are a contract with register helper code. A shift/mask mismatch or a wrong register token can compile cleanly while extracting or overwriting adjacent hardware bits.

## Dependencies

This chunk depends on the rest of the generated NBIO register set for complete use:

- `nbio_7_7_0_offset.h` supplies matching register addresses or offsets; this `_sh_mask` header only provides field positions and masks.
- Nearby generated NBIO headers such as default and SMN/address headers provide reset defaults or alternate address spaces outside this chunk.
- AMD register helper macros elsewhere in the driver use token-pasting conventions like `REG_SET_FIELD`, `REG_GET_FIELD`, or related helpers that expect names in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` form.
- The semantic meaning of each field comes from PCI/PCIe, AER, ACS, DPC, L1 PM Substates, Lane Margining, Data Link Feature, CCIX/ESM, and AMD NBIO hardware specifications. This header does not state access permissions, sticky-bit behavior, or reset values.

No local dependency is introduced in the requested range; there are no includes or macro definitions other than the field constants themselves.

## Risks And Invariants

- The chunk boundaries split register groups. `BIFPLR1_0_SECONDARY_STATUS` begins before this chunk, and `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT` continues after it.
- Many groups repeat mechanically across lanes 0-15. A copied lane number, speed suffix, or upstream/downstream preset token error would be hard to catch by compilation alone.
- `*_STATUS`, `*_MASK`, `*_SEVERITY`, `*_SYSERROR`, and `*_EXCEPTION` groups often use identical bit positions with different semantics. Consumer code must choose the correct group for observing, masking, classifying, escalating, or exempting an error.
- AER, DPC, RP PIO, margining, ESM, and CCIX fields likely have side effects, sticky bits, or sequencing requirements not visible here. Treating each mask as an independent read/write toggle is unsafe without the consumer-side protocol.
- Reserved or capability-advertisement fields must not be repurposed casually. Some fields report hardware support, while similarly named control fields request behavior.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be applied to unsigned register values. Signed `long` interpretation would be a bug in consumer arithmetic even though these literals are intended as bit patterns.
- Generated headers are brittle under manual edits. Reordering is usually low risk for the preprocessor, but changing values, suffixes, names, or paired shift/mask alignment can silently break hardware programming.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `BIFPLR1_0_SECONDARY_STATUS` comment and its first visible shift definitions: `PCI_66_CAP`, `FAST_BACK_CAPABLE`, and `MASTER_DATA_PARITY_ERROR`.
- The next chunk is needed for the remaining `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT` shift/mask definitions and the rest of the 25GT lane equalization series.
- Earlier file ranges are needed to identify the include guard, generation banner, initial BIFPLR1_0 register groups, and any namespace context before line 65974.
- Companion offset/default/SMN headers are required to map these field names to physical or indexed register addresses and reset values.
- Runtime users of these fields are outside this chunk, so access method, sequencing, locking, read/write permissions, sticky-bit clearing rules, and error-handling policy cannot be proven from this slice alone.


### chunk_3ab351bada09_0029 lines 68384-70796

# Chunk Research: chunk_3ab351bada09_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 68384-70796

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, executable statements, or include-guard boundaries are visible in this requested range.

The range starts inside the `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT` field group, continues through the tail of the `BIFPLR1_0` PCIe equalization/CCIX/32GT link fields, then enters `addressBlock: nbio_pcie0_bifplr2_cfgdecp` at line 68488. Most of the chunk defines `BIFPLR2_0_*` PCI/PCIe configuration-space field shifts and masks. It ends inside `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL`, after only the first two shift macros for that register are visible.

## APIs And Data Defined

- The public surface is 2,169 `#define` constants for register bitfields, split into 1,085 `__SHIFT` constants and 1,084 `_MASK` constants. The one-count difference is due to chunk boundaries splitting field groups.
- Macro names follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, for use with token-pasting register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
- The `BIFPLR1_0` portion covers PCIe lane equalization at 25 GT/s for lanes 5-15, CCIX transaction capability/control fields, and 32 GT/s link capability/control/status fields.
- The `BIFPLR2_0` portion begins with conventional PCI bridge/header fields: vendor/device IDs, command/status, revision/class/prog interface, cache/latency/header/BIST, bus numbering, I/O and memory window limits, ROM base, interrupt line/pin, bridge control, and vendor/PM capability list fields.
- PCIe base capability macros cover device, link, slot, root, and PCIe 2.0 fields, including payload/read-request sizes, error reporting enables, link speed/width/status, retrain/disable/common-clock controls, slot power/attention/hot-plug fields, root error reporting, atomic/TPH/LTR/OBFF-related capability bits, and link speed target/status bits.
- MSI, SSID, MSI map, vendor-specific, virtual-channel, and device-serial-number capability fields are present.
- Advanced Error Reporting fields include uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status/source IDs, and TLP prefix logs.
- Secondary PCIe extended capabilities cover link control 3, lane error status, per-lane equalization controls for lanes 0-15, ACS capability/control, multicast capability/control/address/receive/block/overlay BAR fields, L1 PM substate capability/control, DPC capability/control/status/error source, and root-port PIO status/mask/severity/system-error/exception/log fields.
- ESM fields are a major visible block: ESM capability list/header/status/control and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, with dense per-speed capability bits from 8.0G through higher link-rate encodings.
- Later fields cover Data Link Feature capability/status, 16 GT/s PHY/link capability/control/status and parity mismatch registers, per-lane 16 GT/s equalization controls for lanes 0-15, and PCIe margining capability/status plus per-lane margining control/status for lanes 0-13 and the start of lane 14.

## Control Flow

There is no direct runtime control flow in this chunk. The generated constants participate in control flow only when C code includes this header and uses the masks/shifts to read, compose, or update NBIO/PCIe configuration registers.

The usual consuming flow is:

1. NBIO 7.7.0 code includes both `nbio_7_7_0_offset.h` and this `nbio_7_7_0_sh_mask.h` header.
2. A consumer selects a register offset macro such as `regBIFPLR2_0_PCIE_ESM_CAP_1` from the offset header.
3. Field helpers paste the register and field tokens to locate this chunk's `__SHIFT` and `_MASK` macros.
4. MMIO/config-space helpers read or write the register using `RREG32_*`, `WREG32_*`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, or SOC15 address helpers.

Incorrect masks or shifts can therefore change later hardware behavior by causing software to test the wrong bit, clear the wrong status flag, or write a field at the wrong bit position.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define compile-time bit positions and masks for NBIO PCIe bridge/root-port state.
- State affected by consumers includes PCI command/status bits, bridge I/O and memory apertures, PCIe link training/equalization state, power-management capability and status fields, MSI routing fields, AER/DPC error reporting and logging, virtual-channel resources, ACS controls, multicast controls, L1 substate controls, data-link feature state, ESM capability reporting, 16 GT/s link state, and lane margining state.
- Many masks are single-bit flags, while others represent packed multi-bit fields such as link width/speed, payload size, bus numbers, capability IDs/versions/next pointers, error source IDs, and margining payloads.
- The `BIFPLR2_0` mask/shift macros must stay aligned with the matching `regBIFPLR2_0_*` offsets in `nbio_7_7_0_offset.h`; this header does not define register addresses by itself.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header with the matching `nbio_7_7_0_offset.h` for NBIO 7.7.0 register access.
- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; it supplies register offsets and base indexes such as the `regBIFPLR2_0_*` entries for ESM, DLF, 16 GT/s, and margining registers.
- Consumers depend on AMDGPU/SOC15 register helpers and field macros, including `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `REG_SET_FIELD`, and related mask/shift token-pasting helpers.
- Closely related generated headers such as `nbio_7_0_sh_mask.h` and `nbio_7_2_0_sh_mask.h` contain similar `BIFPLR2_0` definitions, but this file is the ASIC-specific contract for NBIO 7.7.0.
- Hardware semantics come from the PCI/PCIe capability layout and AMD's NBIO register database; only the generated symbolic bit layout is visible here.

## Risks And Invariants

- Exact generated-register fidelity is the main invariant. A one-bit shift or mask error can silently corrupt PCIe capability reporting, link control, error handling, DPC behavior, or lane margining.
- Mask/shift pairs must remain paired by field name. Chunk-local validation must account for the split `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT` group at the start and the split `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL` group at the end.
- Token spelling is part of the API. Renaming a register or field token can break `REG_SET_FIELD`/`REG_GET_FIELD` style macro expansion even if the numeric value is unchanged.
- Some address-level aliases are intentional in the matching offset header, especially for capability/status or lane groups packed into shared DWORDs. Duplicate offsets in the offset header should not automatically be treated as errors when these field masks occupy different bit positions.
- Per-lane blocks are repetitive and easy to miscopy. Lane number, field name, shift, and mask must remain synchronized across equalization and margining controls/status registers.
- Dense ESM capability masks use many adjacent single-bit speed encodings; off-by-one errors would advertise the wrong supported rate or training behavior.
- Multi-bit masks such as capability `NEXT_PTR`, link width/speed, error source IDs, DPC trigger/reason fields, and margining payloads must be used with their matching shifts before comparison or assignment.
- This generated header is not self-validating. Compile success only proves macro names exist; it does not prove the bit layout matches hardware.

## Unresolved Cross-Chunk References

- Lines before 68384 contain the beginning of `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT`, including at least the missing DSP 25 GT/s preset shift macro.
- Lines after 70796 contain the rest of `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL`, the corresponding masks, subsequent lane 14 status and lane 15 margining definitions, later NBIO blocks, and the file's eventual closing guard.
- The matching `regBIFPLR1_0_*` and `regBIFPLR2_0_*` offset definitions are outside this file in `nbio_7_7_0_offset.h`.
- The actual code paths that program the specific `BIFPLR2_0` PCIe capability, AER/DPC, ESM, 16 GT/s, and margining registers are outside this chunk.
- The generator/source database that produced the NBIO 7.7.0 register map is not visible, so the authoritative reason for reserved fields, aliases, and repeated lane packing remains external.


### chunk_41e572692707_0030 lines 70797-73215

# Chunk Research: chunk_41e572692707_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

Line range: 70797-73215

## Scope

This chunk is part of a generated AMDGPU NBIO 7.7.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or storage definitions. The exported surface is a large set of `#define` symbols naming register fields and the corresponding bit shifts or bit masks for PCIe/NBIO blocks.

Within this line window there are 2165 `#define` entries: 1083 `__SHIFT` constants and 1082 `_MASK` constants. The one-symbol imbalance comes from the chunk ending in the middle of `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS`, where additional masks are expected in the next chunk.

## APIs and Exported Macros

The chunk exposes macro constants consumed by register access code elsewhere in the AMDGPU driver. The naming convention is:

- `<register>__<field>__SHIFT` for the right-shift amount of a field.
- `<register>__<field>_MASK` for the field's bit mask.

The opening lines continue `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL`, then cover `BIFPLR2_0_LANE_14_MARGINING_LANE_STATUS` and lane 15 margining control/status. These fields describe receiver number, margin type, usage model, and margin payload/status bit positions.

The rest of the `BIFPLR2_0` coverage includes:

- CCIX capability-list/header/capability macros: `BIFPLR2_0_PCIE_CCIX_CAP_LIST`, `HEADER_1`, `HEADER_2`, `PCIE_CCIX_CAP`.
- CCIX ESM required/optional/status/control macros: supported ESM data rates, calibration status, ESM enable, data-rate selectors, retimer presence, link reach target, compliance, and equalization timeout controls.
- Per-lane ESM equalization control macros for lanes 0-15 at 20 GT/s and 25 GT/s. Each lane has downstream-port and upstream-port transmit preset fields, both using low/high nibbles.
- CCIX transaction capability/control and 32 GT/s link capability/control/status fields.

At line 71111 the file enters `addressBlock: nbio_pcie0_bifplr3_cfgdecp`, and the macro prefix switches to `BIFPLR3_0`. This block maps PCI/PCIe configuration-space and enhanced-capability fields for another BIFPLR instance. Major groups include:

- Standard PCI bridge/config fields: vendor/device IDs, command/status, revision/class, cache line, latency, header, BIST, secondary/subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable base/limit, ROM base, interrupt fields, and bridge control.
- Capability structures: vendor capability, power-management interface, PCIe capability, MSI, subsystem ID, MSI mapping.
- PCIe device/link/slot/root capability, control, and status fields, including device capability 2, link capability/control/status 2, and slot capability/control/status 2.
- PCIe enhanced capability blocks: vendor-specific, virtual channel resources, device serial number, advanced error reporting, secondary PCIe, access control services, multicast, L1 PM substates, downstream port containment, RP PIO error reporting, ESM, data link feature, 16 GT/s PHY, and margining.
- Per-lane equalization macros: `BIFPLR3_0_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15 for standard PCIe lane equalization, plus `BIFPLR3_0_LANE_0_EQUALIZATION_CNTL_16GT` through lane 15 for 16 GT/s equalization.
- Per-lane margining macros begin for `BIFPLR3_0_LANE_0_MARGINING_LANE_CNTL/STATUS`, lane 1, and part of lane 2.

The BIFPLR3 ESM capability registers are especially dense. `BIFPLR3_0_PCIE_ESM_CAP_1` through `CAP_7` encode individual supported ESM rates from 8.0G through 28.0G in 0.1G increments, split across seven 32-bit capability words. `BIFPLR3_0_PCIE_ESM_CTRL` selects Gen3/Gen4 ESM data rates and enables ESM; `BIFPLR3_0_PCIE_ESM_STATUS` exposes minimum time in electrical idle value/scale.

## Control Flow

There is no runtime control flow in this chunk. Its only compile-time behavior is preprocessor symbol definition. Downstream C code will combine these constants with register read/modify/write helpers to extract or program hardware fields.

The file-level include guard was opened earlier in the header and closes much later, outside this chunk. This chunk depends on that surrounding guard to prevent duplicate macro definitions when included multiple times.

## State and Data Model

The represented state is hardware register state, not in-memory driver state. Each macro is a static description of a field layout in a 16-bit or 32-bit register.

Important state categories visible here:

- PCI bridge configuration identity and routing state: command/status, bus numbering, I/O windows, memory windows, prefetchable windows, ROM base, interrupt line/pin, and bridge controls.
- PCIe link negotiation and health state: link capabilities, negotiated width/speed, training state, bandwidth management/autonomous bandwidth status, equalization status, retimer/presence flags, and 16 GT/s/32 GT/s extension fields.
- Power-management state: PME support/status, D-state controls, L1 PM substate capabilities/control values, LTR/L1.1/L1.2 enablement, and timing fields.
- Error-reporting state: AER uncorrectable/correctable status/mask/severity, root error command/status/source ID, DPC status/control, and RP PIO status/mask/severity/sys-error/exception fields plus header/prefix logs.
- Virtualization/resource state: virtual channel capabilities/resources, multicast capability/address/receive/block/overlay fields, and ACS source-validation/translation/blocking/redirect controls.
- ESM and margining state: ESM support by rate, enable/control/status fields, per-lane transmit presets, margining readiness, margin receiver/type/usage/payload controls, and status mirrors.

## Dependencies and Integration Points

This header is an AMDGPU hardware-description dependency. The macros are normally paired with address/offset definitions from neighboring `*_d.h` register headers and with driver register access helpers such as read/write or field set/get macros in AMDGPU common code. This chunk itself does not include those helpers and does not validate values.

Consumers must know:

- The correct register offset for each `BIFPLR2_0_*` or `BIFPLR3_0_*` register from the matching address header.
- Whether a field is read-only, write-only, write-one-to-clear, sticky, strap-derived, or safe to modify. The shift/mask header encodes only bit position and width.
- The hardware instance routing for `BIFPLR2_0` versus `BIFPLR3_0`. This chunk shows a new `nbio_pcie0_bifplr3_cfgdecp` address block but not the broader instance-selection logic.

The constants use `L`-suffixed integer masks, which integrate with existing kernel C macro arithmetic. Callers must still cast or use helper macros carefully if they combine these values with wider integer types.

## Risks and Edge Cases

The primary risk is misuse of generated masks without the matching register semantics. Many fields in this range are error/status/control bits where writing the masked value directly could clear sticky status, trigger DPC/ESM actions, alter link training, or change advertised PCIe capabilities.

Several register families are highly repetitive and lane-indexed. Manual edits or manual consumers can easily mix lane numbers, BIFPLR instances, data-rate suffixes, or control/status variants. For example, 20 GT/s and 25 GT/s ESM equalization fields in `BIFPLR2_0` use the same low/high nibble layout for all lanes, while `BIFPLR3_0` has both standard PCIe lane equalization controls and separate 16 GT/s equalization controls.

The chunk starts and ends inside register definitions. A chunk-local parser would see incomplete `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL` and incomplete `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS`. Any merged report or validation pass must account for adjacent chunks before declaring a field family incomplete.

The dense ESM rate capability maps are vulnerable to off-by-one or documentation drift. Each bit corresponds to a named fractional GT/s rate; consumers should use the generated macro names rather than reconstructing bit positions from arithmetic assumptions.

Reserved or capability-list fields in this chunk are layout declarations only. They do not imply that a feature is supported on every ASIC instance; feature presence is determined by hardware configuration, straps, firmware, and runtime discovery.

## Unresolved Cross-Chunk References

The first visible line is `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL__LANE_14_USAGE_MODEL__SHIFT`, so the preceding receiver-number and margin-type shift lines for that register are in the previous chunk.

The surrounding `BIFPLR2_0` block begins before this chunk. Earlier chunks likely contain lanes 0-13 margining definitions, preceding PCIe/CCIX capability structures, and the address-block context for `BIFPLR2_0`.

The `BIFPLR3_0` address block continues after this chunk. The current chunk ends after only the receiver-number status mask for `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS`; the remaining lane-2 status masks and subsequent margining lane definitions are in the next chunk.

The file-level include guard and final `#endif` are outside this range. Full-file analysis must merge this chunk with earlier and later chunks to describe the complete generated header contract and all BIFPLR instance families.


### chunk_7b19c931eb54_0031 lines 73216-75627

# Chunk Research: chunk_7b19c931eb54_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 73216-75627

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It contains C preprocessor constants only: 2,170 visible `#define` lines mapping register fields to bit shifts and masks. There are no functions, structs, enums, or executable statements.

The requested range starts in the tail of `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS`, continues through the rest of the `BIFPLR3_0` PCIe/CCIX/ESM/link field definitions visible in this file section, then introduces `addressBlock: nbio_pcie0_bifplr4_cfgdecp`. The `BIFPLR4_0` portion covers a large PCI/PCIe root-port configuration-space namespace from standard PCI config fields through DPC, Root Port PIO, and ESM capability fields. The chunk ends mid-register in `BIFPLR4_0_PCIE_ESM_CAP_7`.

## APIs And Data Defined

- The public API is the generated macro naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The macros define bit positions and masks only. Absolute register offsets are expected from the matching NBIO 7.7.0 offset header.
- `BIFPLR3_0_LANE_3_MARGINING_LANE_CNTL` through `BIFPLR3_0_LANE_15_MARGINING_LANE_STATUS` define per-lane margining controls/status: receiver number, margin type, usage model, and payload fields. The first three visible lines are the end of lane 2 status from the previous chunk.
- `BIFPLR3_0_PCIE_CCIX_*` defines CCIX capability-list/header fields, CCIX capability timing/data-rate support, required/optional ESM capabilities, ESM status/control, and CCIX transaction capability/control fields.
- `BIFPLR3_0_ESM_LANE_0_EQUALIZATION_CNTL_20GT` through lane 15 and `BIFPLR3_0_ESM_LANE_0_EQUALIZATION_CNTL_25GT` through lane 15 define downstream/upstream TX preset fields for 20 GT/s and 25 GT/s equalization.
- `BIFPLR3_0_LINK_CAP_32GT`, `LINK_CNTL_32GT`, and `LINK_STATUS_32GT` expose PCIe 32 GT/s equalization capability, disable/control, modified training sequence, precoding, and equalization status bits.
- `BIFPLR4_0_*` begins with standard PCI/PCI bridge config fields: vendor/device IDs, command/status, revision/class/prog-if, cache/latency/header/BIST, bus numbering, I/O and memory windows, prefetchable windows, capability pointer, ROM base, interrupt line/pin, and bridge extension controls.
- `BIFPLR4_0_PMI_*`, `PCIE_CAP*`, `DEVICE_*`, `LINK_*`, `SLOT_*`, and `ROOT_*` cover power-management capability/status and standard PCIe capability, device, link, slot, and root-port fields including payload sizing, error-report enables, ASPM, link speed/width, slot controls/status, CRS visibility, completion timeout, LTR/OBFF, atomic ops, TPH, target speed, compliance/de-emphasis, and equalization phase state.
- `BIFPLR4_0_MSI_*`, `SSID_*`, `MSI_MAP_*`, `PCIE_VENDOR_SPECIFIC*`, and `PCIE_VC*` define MSI, subsystem ID, MSI mapping, vendor-specific enhanced capability, and virtual-channel capability/control/status/resource fields for VC0 and VC1.
- `BIFPLR4_0_PCIE_DEV_SERIAL_NUM_*` and `BIFPLR4_0_PCIE_ADV_ERR_RPT_*` define device serial-number and Advanced Error Reporting headers, data words, status/mask/severity registers, header logs, root error command/status, error source ID, and TLP prefix logs.
- `BIFPLR4_0_PCIE_SECONDARY_*` and per-lane equalization registers define secondary PCIe extended capability fields, link control 3, lane error status, and lane 0-15 equalization control fields.
- `BIFPLR4_0_PCIE_ACS_*`, `PCIE_MC_*`, `PCIE_L1_PM_SUB_*`, `PCIE_DPC_*`, and `PCIE_RP_PIO_*` define Access Control Services, multicast, L1 PM substate, Downstream Port Containment, and Root Port PIO error reporting fields.
- `BIFPLR4_0_PCIE_ESM_*` defines ESM capability list/header/status/control fields and capability bitmaps. `ESM_CAP_1` through visible `ESM_CAP_7` enumerate one-bit support markers for data-rate points from `8P0G` upward; this chunk ends after the `ESM_26P7G_MASK` line.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants consumed by AMDGPU/NBIO register access code.

Typical consuming flow is:

1. A driver source includes `nbio_7_7_0_sh_mask.h` with its matching register offset definitions.
2. Register helpers or direct call sites combine an offset macro with the generated `*_MASK` and `*__SHIFT` constants.
3. The driver reads, writes, or performs read-modify-write operations on PCIe/NBIO hardware registers.
4. Hardware behavior changes according to the targeted field, such as link training/equalization, bridge decode windows, error reporting, power-management, DPC/PIO handling, ACS/multicast routing, or ESM capability/control state.

Bad constants here do not change C branching directly, but they can make an otherwise valid register update target the wrong bitfield.

## State And Data Effects

- The chunk itself has no mutable software state and performs no I/O.
- Its constants are compile-time metadata for hardware state.
- Consumers may affect PCI bridge command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `SERR_EN`, `INT_DIS`), bridge aperture programming, ROM decode, interrupt pins, power state/PME, PCIe link controls, slot controls, root error reporting, MSI routing data, VC arbitration, and vendor-specific capability fields.
- Error-related fields describe both status and control state: AER uncorrectable/correctable status, masks, severities, header/prefix logs, root error command/status, DPC trigger/status/reason, and Root Port PIO status/mask/severity/sys-error/exception logs.
- Equalization and ESM fields model lane-local presets, current/requested data rates, calibration bits, link reach/retimer bits, and capability bitmaps for multiple speed points.
- Many status fields likely have hardware-specific read/clear or write-one-to-clear semantics, but those semantics are not encoded by these masks.

## Dependencies

- The matching offset file, expected under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/`, supplies register addresses. This chunk only supplies field layouts.
- AMDGPU register helper macros depend on exact token spelling for register and field names when pasting `__SHIFT` and `_MASK` symbols.
- Consumers depend on PCI/PCIe capability semantics, CCIX/ESM semantics, AER/DPC/PIO semantics, and AMD NBIO hardware documentation outside this header.
- Neighbor chunks provide the start of `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS` before line 73216 and the rest of `BIFPLR4_0_PCIE_ESM_CAP_7` plus later definitions after line 75627.
- The generator input or register database that produced these constants is not visible in this chunk.

## Risks And Invariants

- The main invariant is shift/mask fidelity: each `FIELD__SHIFT` must match the bit position implied by its corresponding `FIELD_MASK`.
- Repeated per-lane groups for lanes 3-15, 20 GT/s lanes 0-15, 25 GT/s lanes 0-15, and `BIFPLR4_0_PCIE_LANE_0` through lane 15 should remain structurally identical except for lane number.
- Repeated PCIe error fields across status, mask, severity, sys-error, and exception registers must keep consistent bit positions. A mismatch can silently route, mask, or classify the wrong error.
- The chunk is split at both ends. The initial lane 2 status and final ESM capability 7 definitions are incomplete because of chunk boundaries, not necessarily because the source file is malformed.
- Some register names themselves contain `MASK`, such as `PCIE_UNCORR_ERR_MASK`; generated field-mask macros therefore contain repeated `MASK` tokens. Consumers must use exact generated identifiers rather than trying to derive names heuristically.
- Full-width masks such as `0xFFFFFFFFL` and narrow masks such as `0x0FL`, `0xFFL`, and `0xFFFFL` are intentional width cues in this generated style. Normalizing them could obscure register-field size checks.
- Hardware status/trigger fields such as AER, DPC, PIO logs, PME status, calibration triggers, and equalization controls require semantic handling outside this header. Treating all fields as ordinary read-write bits can be unsafe.

## Unresolved Cross-Chunk References

- Lines before 73216 define the beginning of `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS` and earlier `BIFPLR3_0` register groups.
- Lines after 75627 continue `BIFPLR4_0_PCIE_ESM_CAP_7`, likely completing remaining ESM capability masks and following register definitions.
- Absolute addresses and address-block offset details require the corresponding `nbio_7_7_0_offset.h` file.
- Actual register access paths, helper macros, and runtime users in AMDGPU/NBIO code are outside this chunk.
- Hardware-reset defaults, write-one-to-clear behavior, reserved-bit handling, and validation against the AMD register database are not visible in this header slice.


### chunk_749f3c1605df_0032 lines 75628-77997

# Chunk Research: chunk_749f3c1605df_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 75628-77997

## Scope And Role

This chunk is a generated AMDGPU NBIO 7.7.0 shift/mask header slice. It exposes C preprocessor constants for PCIe/NBIO hardware register fields; it contains no functions, structs, enums, inline helpers, conditionals, or executable C logic.

The range starts in the middle of the `BIFPLR4_0_PCIE_ESM_CAP_7` mask list, covers the remaining `BIFPLR4_0` PCIe enhanced capability, link equalization, margining, CCIX, and 32 GT/s link-status definitions, then enters `addressBlock: nbio_pcie0_bifp0_pciedir_p` and defines the full visible `BIFP0_0` PCIe port/link-control block through flow-control credit registers. It ends in `addressBlock: nbio_pcie0_bifp1_pciedir_p` partway through `BIFP1_0_PCIE_RX_CNTL`.

Within this line range there are 2,169 `#define` entries across 196 register comment groups. The visible namespace split is approximately 621 `BIFPLR4_0` definitions, 1,440 `BIFP0_0` definitions, and 108 `BIFP1_0` definitions.

## APIs And Symbols

The API surface is purely macro-based:

- `REGISTER__FIELD__SHIFT` gives the bit offset for encoding or decoding a field.
- `REGISTER__FIELD_MASK` gives the bit mask for isolating, clearing, or preserving that field.
- Register comment markers such as `//BIFP0_0_PCIE_LC_SPEED_CNTL` group the following field constants, but the grouping is informational to humans and generators only.
- Address-block comments identify generated register-address namespaces, but this file does not provide the actual addresses.

Major `BIFPLR4_0` groups visible in this chunk:

- Tail of `PCIE_ESM_CAP_7`, with ESM capability masks for data rates from `ESM_26P8G` through `ESM_28P0G`.
- Data Link Feature and PHY enhanced capability list registers: `PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, `DATA_LINK_FEATURE_STATUS`, and `PCIE_PHY_16GT_ENH_CAP_LIST`.
- 16 GT/s link capability/control/status and parity mismatch status: `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, `LOCAL_PARITY_MISMATCH_STATUS_16GT`, `RTM1_PARITY_MISMATCH_STATUS_16GT`, and `RTM2_PARITY_MISMATCH_STATUS_16GT`.
- Per-lane 16 GT/s equalization controls for lanes 0-15, each defining downstream/upstream TX preset fields.
- PCIe margining capability and per-lane margining controls/status for lanes 0-15, including receiver number, margin type, usage model, and payload fields.
- CCIX capability structures: `PCIE_CCIX_CAP_LIST`, `PCIE_CCIX_HEADER_1`, `PCIE_CCIX_HEADER_2`, `PCIE_CCIX_CAP`, required/optional ESM capability, ESM status/control, and CCIX transport capability/control.
- Per-lane ESM equalization controls for 20 GT/s and 25 GT/s, lanes 0-15.
- 32 GT/s link capability/control/status fields, including supported link speeds, alternate protocols, precoding, equalization bypass, modified training sets, enhanced link behavior control, and equalization status.

Major `BIFP0_0` groups visible in this chunk:

- Port directory basics: reserved and scratch registers, port control, TX requester ID, physical lane reversal/width status, error control, RX control, expected sequence number, vendor-specific RX data, `RX_CNTL3`, and RX credit allocation for posted, non-posted, and completion traffic.
- Error injection and counters: physical error injection, transaction-layer error injection, and NAK counter fields.
- Link-control core: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_STATE0` through `PCIE_LC_STATE5`, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, bandwidth-change control, CDR control, lane control, link-management mask, strap fields, L1 PM substate registers, BCH ECC control, fine-grain clock-gate overrides, save/restore registers, and second speed-control register.
- Equalization and coefficient programming: force coefficient registers 1-3, best equalization settings, and force equalization request coefficient registers 1-3.
- Transmit and flow-control registers: TX sequence/replay, ACK latency limit, FCU threshold, vendor-specific TX data, NOP DLLP, request-number control, advertised/initial posted, non-posted, and completion credits, TX credit status, and current flow-control credit registers for VC0 and VC1.

The visible `BIFP1_0` section begins the next PCIe directory block. It mirrors the early `BIFP0_0` shape through reserved, scratch, port control, requester ID, lane status, error control, and the first shift/mask definitions of RX control, but this chunk ends before that register is complete.

## Control Flow

There is no runtime control flow. This header contributes compile-time constants that downstream C code can use in register read/modify/write sequences.

The only visible ordering is generated structural ordering:

1. Finish the tail of the previous `BIFPLR4_0_PCIE_ESM_CAP_7` register.
2. Define `BIFPLR4_0` PCIe enhanced capability, data-link feature, 16 GT/s PHY/link/equalization, margining, CCIX, 20/25 GT/s ESM equalization, and 32 GT/s link-status field constants.
3. Start the `nbio_pcie0_bifp0_pciedir_p` address block and define the `BIFP0_0` PCIe port directory, link controller, strap, power-management, equalization, TX, and flow-control field constants.
4. Start the `nbio_pcie0_bifp1_pciedir_p` address block and define the beginning of the matching `BIFP1_0` port directory constants.

Downstream control flow is external: consumers choose when to read, mask, shift, write, poll, or preserve fields. This chunk does not encode access rules, sequencing, delays, reset behavior, or locking.

## State And Data Model

No software storage is declared or mutated here. The macros describe bit layout for hardware state:

- Capability-list state: capability IDs, versions, next pointers, and capability/status bits for DLF, PHY, CCIX, margining, and high-speed PCIe links.
- Link-training state: equalization completion phases, parity mismatch status, lane TX presets, link width, lane reversal, negotiated/current/advertised data rates, training timers, reconfiguration controls, FTS counts, link-controller state snapshots, bandwidth-change status, and CDR control fields.
- Margining state: per-lane receiver selection, margin type, usage model, payload, and matching status mirrors.
- CCIX/ESM state: supported CCIX request/response, ESM required/optional capability, ESM status/control, per-lane ESM presets for 20 GT/s and 25 GT/s, and 32 GT/s equalization/precoding behavior.
- Port and requester state: port request enable, snoop override, hotplug/PME/power-fault controls, completion payload settings, requester IDs, and software requester IDs.
- Error and RX policy state: error reporting disable, ECRC/LCRC/poison generation, AER log timer controls, buffer halt/reset bits, RX ignore masks for many TLP error classes, completion timeout controls, PASID/prefix ignore fields, TPH disable, DPC trigger bits, and error injection controls.
- Power-management and strap state: link controller strap fields, L1 PM substate controls, clock gating override masks, save/restore fields, and link management mask fields.
- TX and flow-control state: replay/sequence behavior, ACK latency limit, credit thresholds, advertised/initial/current posted/non-posted/completion credits, VC1 credit fields, and credit error/current-status bits.

Most masks are 32-bit literals with an `L` suffix. Some narrow registers use masks such as `0x0FL`, `0xF0L`, or `0x0001L`, but the chunk itself does not define access width; consumers need companion register address metadata and hardware documentation.

## Dependencies

This chunk depends on the surrounding generated AMD ASIC register include ecosystem:

- Companion NBIO 7.7.0 address/offset headers are required to map these field masks to concrete register offsets.
- Earlier and later chunks of `nbio_7_7_0_sh_mask.h` contain incomplete register groups that cross this chunk boundary.
- AMDGPU register access helpers elsewhere in the driver are expected to combine address macros, `_MASK`, and `__SHIFT` constants for read/modify/write operations.
- Correct interpretation depends on PCIe and CCIX hardware semantics: link training, equalization, data-link feature exchange, lane margining, PCIe power management, AER/DPC error handling, credit accounting, and virtual channel flow control.

The macros are independent constants in C preprocessing terms. There are no local macro functions or computed definitions that depend on values defined elsewhere in this chunk.

## Risks And Edge Cases

- The first 13 lines are only the tail masks of `BIFPLR4_0_PCIE_ESM_CAP_7`; the matching shift definitions and earlier ESM capability masks are outside this range.
- The final lines end in the middle of `BIFP1_0_PCIE_RX_CNTL`; only its initial shift definitions and first four masks are visible, so this chunk cannot describe the complete BIFP1 RX-control register.
- Generated register names are long and repetitive. Using a `BIFP0_0` macro against a `BIFP1_0` register, or a 20 GT/s ESM lane macro against a 25 GT/s register, can compile cleanly while programming the wrong field.
- Several fields represent active hardware controls or fault-injection paths, including link retraining/reconfiguration, speed override, lane power controls, error injection, RX error ignore bits, DPC trigger bits, PME/hotplug controls, and credit initialization. The header does not document required sequencing or side effects.
- Reserved/full-width masks such as `RESERVED_MASK 0xFFFFFFFFL` should not be treated as permission to write arbitrary values. Consumers must preserve reserved bits unless an authoritative programming sequence says otherwise.
- Per-lane definitions for lanes 0-15 are structurally repeated. Copy-generation drift or manual edits would be difficult to detect visually and could silently break only selected lanes or speeds.
- Credit and flow-control masks split data/header counts across fields and sometimes across VC0/VC1 variants. Mixing advertised, initial, current, posted, non-posted, and completion credit fields can lead to valid C code with invalid PCIe credit programming.

## Unresolved Cross-Chunk References

- Preceding chunk: needed for the beginning of `BIFPLR4_0_PCIE_ESM_CAP_7`, including its register marker, shift definitions, and earlier ESM capability fields.
- Following chunk: needed for the rest of `BIFP1_0_PCIE_RX_CNTL` and likely the remaining `BIFP1_0` PCIe port/link-control registers that mirror or extend the `BIFP0_0` block.
- Companion generated address headers: needed to bind `BIFPLR4_0`, `BIFP0_0`, and `BIFP1_0` field masks to actual hardware register offsets.
- Runtime AMDGPU/NBIO/PCIe code: needed to determine which fields are read-only, write-one-to-clear, write-one-to-set, write-sensitive, protected by link state, or safe only during initialization/reset.


### chunk_0c679cdce3bc_0033 lines 77998-80304

# Chunk Research: chunk_0c679cdce3bc_0033

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 77998-80304

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register field shift/mask section for PCIe BIF port register blocks. It starts in the middle of `BIFP1_0_PCIE_RX_CNTL` mask definitions and ends after the `BIFP2_0_PCIEP_STRAP_LC` mask definitions.

The visible range covers the tail of the `BIFP1_0` receive-control field masks, a long contiguous `BIFP1_0` PCIe link-control/transmit/flow-control span, and then switches at line 79407 to `addressBlock: nbio_pcie0_bifp2_pciedir_p`, where it begins the corresponding `BIFP2_0` register definitions through `BIFP2_0_PCIEP_STRAP_LC`.

## APIs And Definitions

The only API surface in this chunk is C preprocessor data:

- 2,188 visible `#define` directives.
- 117 unique register macro prefixes.
- 1,081 visible `__SHIFT` macros.
- 1,107 visible `_MASK` macros.

There are no functions, structs, enums, includes, inline helpers, or executable statements. Consumers use these macros as compile-time metadata for bitfield extraction and composition against hardware registers whose addresses are defined elsewhere.

Most register entries follow the generated pattern:

- A comment naming the register, such as `//BIFP1_0_PCIE_LC_CNTL`.
- One or more `REGISTER__FIELD__SHIFT` macros giving bit positions.
- Matching `REGISTER__FIELD_MASK` macros giving field masks with `L`-suffixed integer constants.

The `BIFP1_0` register families visible in this chunk include PCIe RX controls and counters, physical/transaction error injection, link control and training (`PCIE_LC_*`), link state snapshots, bandwidth-change controls, CDR/lane controls, equalization coefficient controls, L1 PM substate controls, BCH ECC control, save/restore controls, transmit sequencing/replay/credit controls, and flow-control credits for VC0/VC1.

The `BIFP2_0` register families visible in this chunk include reserved/scratch/port control, requester ID and lane status, error and RX controls, error injection, NAK counters, and the early part of the same link-control/training/equalization/link-management/strap set as `BIFP1_0`.

## Control Flow

There is no runtime control flow. The effective control structure is generated textual ordering:

- The chunk begins with the remaining masks for `BIFP1_0_PCIE_RX_CNTL`; its matching field shifts are immediately before this line range.
- Register comments then advance through `BIFP1_0` RX, LC, TX, and FC groups.
- A generated address-block marker at line 79407 changes the namespace to `BIFP2_0`.
- `BIFP2_0` definitions repeat the same broad PCIe register categories, but the chunk ends before all `BIFP2_0` groups are represented.

Within each register, shift macros generally appear first and masks appear afterward. Many fields are single-bit booleans, while several masks represent multi-bit fields such as timeout selectors, lane-width controls, speed selectors, equalization coefficients, advertised credits, and link-management event masks.

## State And Data Model

This chunk declares immutable compile-time constants only; it does not allocate memory or mutate runtime state.

The data model is a hardware bitfield map. Macro names encode:

- PCIe BIF port instance: `BIFP1_0` or `BIFP2_0`.
- Register group: RX, TX, flow control, link control, straps, link state, or error handling.
- Field name: for example `RX_IGNORE_CFG_ERR`, `LC_RESET_LINK`, `LC_CURRENT_DATA_RATE`, `TX_REPLAY_LIMIT`, `TX_CREDITS_ADVT_PD`, or `STRAP_AUTO_RC_SPEED_NEGOTIATION_32GT_DIS`.
- Field metadata kind: `__SHIFT` for bit position or `_MASK` for the bit mask.

The defined fields describe hardware-observable or hardware-configurable PCIe state, including error ignore policy, completion timeout controls, link training behavior, negotiated/current link width and speed, equalization state, link-management interrupt/event masking, advertised and initialized flow-control credits, and strap-derived capabilities.

## Dependencies

This line range has no local include or symbol dependencies, but practical use depends on the surrounding AMDGPU register infrastructure:

- Matching register offset/address macros for the same `BIFP1_0_*` and `BIFP2_0_*` register names, likely in the paired `nbio_7_7_0_offset.h` or related generated headers.
- AMDGPU/NBIO register access helpers that read or write the addressed registers and combine values with these shift and mask constants.
- Adjacent chunks in this same header for complete register definitions at the chunk boundaries and for later `BIFP2_0` register groups.
- The generated naming convention itself; downstream C code commonly references these exact macro names rather than discovering fields dynamically.

## Risks

- Boundary incompleteness: lines 77998-78023 contain only the latter `BIFP1_0_PCIE_RX_CNTL` masks. The matching comment and all shift definitions are before the requested chunk.
- Boundary continuation: the chunk stops at `BIFP2_0_PCIEP_STRAP_LC__STRAP_AUTO_RC_SPEED_NEGOTIATION_32GT_DIS_MASK`; the next register, `BIFP2_0_PCIEP_STRAP_MISC`, begins immediately after this range.
- Generated-name fragility: the long identifiers encode port, register, field, and metadata kind. A single typo or stale generated value would silently change driver bitfield behavior at compile time.
- Hardware-risk concentration: fields in this chunk control or report PCIe link reset/training, ASPM/L1 substates, completion timeout behavior, error injection, poison/error handling, flow-control credits, and link-management events. Incorrect consumers can affect link reliability, power management, or error reporting.
- Duplicate-field-name awkwardness: `BIFP*_PCIE_LC_LINK_MANAGEMENT_MASK` fields produce macro names ending in `_MASK_MASK`, which is expected from the register name plus field suffix pattern but can be easy to mishandle in scripts.
- Type-width assumptions: masks use `L` constants, including high-bit values such as `0x80000000L`. Consumers should use the kernel's established register/bitfield helpers and unsigned-width expectations rather than ad hoc signed arithmetic.

## Unresolved Cross-Chunk References

- The complete `BIFP1_0_PCIE_RX_CNTL` register block starts before line 77998; this chunk only sees masks from `RX_IGNORE_CFG_ERR_MASK` through `DPC_PRIV_TRIGGER_3_EN_MASK`.
- The `BIFP2_0_PCIEP_STRAP_MISC`, `BIFP2_0_PCIEP_STRAP_LC2`, `BIFP2_0_PCIE_LC_L1_PM_SUBSTATE`, and later `BIFP2_0` registers continue after line 80304.
- Register addresses and default reset values for these fields are not visible in this chunk and must be resolved from sibling generated headers.
- The file-wide relationship between `BIFP1_0` and `BIFP2_0` instances is only implied here by parallel naming and the address-block marker; broader NBIO topology is outside the chunk.
- Semantic constraints for valid multi-bit values, such as specific speed encodings, training-control values, timeout modes, and credit-count units, are not documented in this header fragment.


### chunk_e256567612a1_0034 lines 80305-82627

# Chunk Research: chunk_e256567612a1_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 80305-82627

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header segment. It contains preprocessor constants only: each register field is represented by a `__SHIFT` macro and a matching `__MASK` macro. There are no C functions, data structures, runtime branches, or direct register accesses in this range.

The range begins in the middle of the `BIFP2_0` PCIe-port macro series at `BIFP2_0_PCIEP_STRAP_MISC`, contains the complete `nbio_pcie0_bifp3_pciedir_p` address block, then begins the `nbio_pcie0_bifp4_pciedir_p` address block and stops at the first field of `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P`.

## APIs

The public API exposed by this chunk is the macro namespace consumed by AMDGPU/NBIO code and generated register accessor helpers. The macro naming contract is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for preserving, clearing, or extracting a field.

Visible register families include:

- `BIFP2_0_*` tail registers for PCIe straps, L1 PM substates, link-control extensions, save/restore, TX replay/credits, and flow-control advertised credits.
- `BIFP3_0_*` full PCIe directory block, including port control, requester ID, error control, RX control, physical/transaction error injection, link control/training/width/speed/state, equalization coefficients, clock gating, L1 substates, TX credit/replay state, and flow-control credit advertisement.
- `BIFP4_0_*` initial PCIe directory registers through the first `PCIE_RX_CREDITS_ALLOCATED_P` field.

The chunk does not define register addresses. It supplies field layout constants that must be paired with address/register-name definitions from sibling generated headers or adjacent chunks.

## Control Flow

There is no executable control flow. Any behavioral effect comes from external code using these constants in read-modify-write sequences. The field groups imply hardware control paths for:

- PCIe link training and negotiation: `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_SPEED_CNTL`, `LC_SPEED_CNTL2`, `LC_STATE0` through `LC_STATE5`.
- Power management: `LC_L1_PM_SUBSTATE*`, ASPM/L1.1/L1.2 override fields, CLKREQ/refclk handling, and T-power-on/FCH target-address fields.
- Equalization and loopback: `LC_FORCE_COEFF*`, `LC_FORCE_EQ_REQ_COEFF*`, `LC_BEST_EQ_SETTINGS`, loopback EQ fields in `LC_CNTL8`/`LC_CNTL9`.
- Transaction/link-layer flow control: RX/TX credit allocation, advertised credits, initial credits, replay state, ACK latency, FC P/NP/CPL and VC1 fields.
- Error handling and test injection: `PCIE_ERR_CNTL`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`, BCH ECC controls, and NAK counters.

## State

All state represented here is hardware register state, not in-memory software state. Fields are mostly 32-bit register subfields with masks ending in `L`. Important state classes include:

- Static strap/configuration state, such as lane reversal, E2E prefix support, OBFF/LTR support, CCIX support, lane negotiation, receiver detect bypass, compliance, and BCH ECC enablement.
- Link-controller state and policy bits, including active/inactive powerdown behavior, recovery timers, dynamic lane handling, refclk request behavior, and equalization/training policy.
- Status/counter fields, including RX expected sequence number, vendor status/data, TX replay counters, TX credits status, NAK counter, lane status, and link state registers.
- Fault and injection controls, including error reporting suppression, generated CRC/poison/ECRC errors, AER private masks, and physical/transaction-layer injected error selectors.

The `BIFP3_0` block is structurally parallel to the surrounding `BIFP2_0` and `BIFP4_0` blocks. Consumers likely select among these namespaces based on PCIe port instance.

## Dependencies

This header segment depends on the C preprocessor and on exact macro spelling. External code is expected to combine these masks/shifts with register address definitions from related generated AMD headers, commonly the matching `*_d.h` or offset/address header for the same ASIC block.

Dependencies visible from the chunk:

- Address block comments identify `nbio_pcie0_bifp3_pciedir_p` at line 80932 and `nbio_pcie0_bifp4_pciedir_p` at line 82457.
- `BIFP2_0_*`, `BIFP3_0_*`, and `BIFP4_0_*` macros share repeated field layouts, so generated-code consistency across adjacent port instances is a dependency.
- Fields reference PCIe concepts such as ASPM, L1 substates, LTR, OBFF, CCIX, AER, DPC, PASID, TPH, VC1, FCH, EIEOS, FTS, SKP, DLLP, TLP, ECRC/LCRC, and BCH ECC. Correct interpretation depends on PCIe/NBIO hardware documentation.

## Risks

- This is generated hardware-interface data; a single wrong shift or mask can corrupt unrelated bits during register programming.
- The chunk begins and ends inside larger repeated port blocks. A consumer or merger that treats this range as a complete logical unit could miss preceding `BIFP2_0` definitions or following `BIFP4_0` fields.
- Many fields are control bits for low-level PCIe training, power, and error handling. Incorrect use can cause link retraining failures, broken low-power transitions, lost error reporting, or intentional error injection in production paths.
- Macro names are long and similar across port instances. Copy/paste mistakes between `BIFP2_0`, `BIFP3_0`, and `BIFP4_0` would compile but target the wrong register namespace.
- Several masks represent multi-bit fields; callers must clear with the mask and shift values into position rather than OR raw unshifted values.

## Unresolved Cross-Chunk References

- The `BIFP2_0` block starts before line 80305. This chunk only covers its tail, beginning at `BIFP2_0_PCIEP_STRAP_MISC`; earlier `BIFP2_0` port, RX, LC, and link-management definitions are in a previous chunk.
- The `BIFP4_0` block continues after line 82627. This chunk stops after `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P__RX_CREDITS_ALLOCATED_PD__SHIFT`, so the matching `PH` shift/masks and later BIFP4 registers are in the next chunk.
- Register address constants and any accessor macros are outside this chunk. This report cannot confirm address offsets or which driver paths consume each field.
- The repeated `BIFP3_0` layout appears generated from the same template as neighboring port instances, but exact equivalence with `BIFP2_0` and `BIFP4_0` requires adjacent chunks.


### chunk_ba7c018373b5_0035 lines 82628-84979

# Chunk Research: chunk_ba7c018373b5_0035

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 82628-84979

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header segment. It contains preprocessor constants only: no functions, structs, variables, or executable statements. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) for two adjacent register address blocks:

- The tail of `nbio_pcie4_pcieport`, using `BIFP4_0_*` names for PCIe port 4 receive/link-control/transaction/flow-control registers.
- The start of `nbio_pcie0_pciedir`, using `BIF0_*` names for PCIe direction/common, performance, strap, PRBS, and software-reset registers.

The exact chunk begins in the middle of the `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P` group at line 82628. Its comment and first `RX_CREDITS_ALLOCATED_PD__SHIFT` line are immediately above the chunk at lines 82626-82627. The exact chunk ends in the middle of the `BIF0_SWRST_COMMAND_1` group at line 84979; the remaining fields and masks for that register continue after the chunk.

## APIs And Constants

The public interface is the macro namespace consumed by AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, raw mask tests, and SOC15 register accessors. Each register field normally has two constants:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the mask in the 32-bit register value.

Important `BIFP4_0` groups in this chunk include:

- RX flow-control credit accounting: `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_{P,NP,CPL}` define posted, non-posted, and completion header/data credit fields.
- Error injection and counters: `BIFP4_0_PCIEP_ERROR_INJECT_PHYSICAL`, `BIFP4_0_PCIEP_ERROR_INJECT_TRANSACTION`, and `BIFP4_0_PCIEP_NAK_COUNTER` expose physical-layer and transaction-layer injection knobs plus NAK counters.
- Link control and training: `BIFP4_0_PCIE_LC_CNTL`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_N_FTS_CNTL`, `LC_SPEED_CNTL`, `LC_STATE0` through `LC_STATE5`, and `LC_CNTL2` through `LC_CNTL12` cover LTSSM/link reset, ASPM/L1/L23 behavior, speed changes, width reconfiguration, equalization, lane state, save/restore, and link management masking.
- PCIe straps and low-power substates: `BIFP4_0_PCIEP_STRAP_LC`, `STRAP_MISC`, `STRAP_LC2`, `BIFP4_0_PCIE_LC_L1_PM_SUBSTATE*`, and `BCH_ECC_CNTL`.
- TX and flow-control state: `BIFP4_0_PCIE_TX_SEQ`, `TX_REPLAY`, `TX_ACK_LATENCY_LIMIT`, `TX_CREDITS_*`, `TX_VENDOR_SPECIFIC`, `TX_NOP_DLLP`, `TX_REQUEST_NUM_CNTL`, and `PCIE_FC_*`.

Important `BIF0` groups in this chunk include:

- PCIe common control and status: `BIF0_PCIE_RESERVED`, `SCRATCH`, NAK counters, `PCIE_CNTL`, `CONFIG_CNTL`, `DEBUG_CNTL`, `RX_CNTL{2,4,5}`, `COMMON_AER_MASK`, `CI_CNTL`, and `BUS_CNTL`.
- Link state/status and capture: `BIF0_PCIE_LC_STATE6` through `LC_STATE11`, `LC_STATUS1/2`, `WPR_CNTL`, and `RX_LAST_TLP0` through `RX_LAST_TLP3`.
- Sideband/SDP/CLKREQ controls: `BIF0_PCIE_I2C_REG_*`, `CFG_CNTL`, `LC_PM_CNTL*`, `P_*`, `RX_AD`, `SDP_CTRL*`, `NBIO_CLKREQb_MAP_CNTL*`, and SDP slave attribute controls.
- Performance counters: `BIF0_PCIE_PERF_COUNT_CNTL`, `PERF_CNTL_TXCLK1` through `TXCLK6`, counter registers, and LC/CI event port select masks.
- Straps and PRBS: `BIF0_PCIE_STRAP_F0`, `STRAP_NTB`, `STRAP_MISC*`, `STRAP_PI`, `STRAP_I2C_BD`, `PRBS_CLR`, `PRBS_STATUS*`, `PRBS_MISC`, `PRBS_USER_PATTERN`, bit-count registers, and `PRBS_ERRCNT_0` through `PRBS_ERRCNT_15`.
- Software reset: `BIF0_SWRST_COMMAND_STATUS`, `BIF0_SWRST_GENERAL_CONTROL`, `BIF0_SWRST_COMMAND_0`, and the first fields of `BIF0_SWRST_COMMAND_1`.

## Control Flow

There is no runtime control flow in this chunk. All behavior is indirect: C code includes this header and uses the macros to compose read-modify-write operations against NBIO PCIe registers. The relevant includer found for this ASIC header is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio_7_7_0_offset.h` and this shift/mask header.

Typical runtime control flow outside this chunk is:

1. Select a register address macro from `nbio_7_7_0_offset.h`, for example `regBIF0_PCIE_CNTL2`.
2. Read the register through `RREG32_SOC15`, `RREG32_PCIE_PORT`, or an equivalent AMDGPU accessor.
3. Set, clear, or extract fields using the shift/mask macro from this header.
4. Write the updated value back through `WREG32_SOC15`, `WREG32_PCIE_PORT`, or an equivalent accessor.

The chunk itself does not enforce ordering, synchronization, reset sequencing, field validity, or register access permissions.

## State

No software state is stored in the header. The state represented by these constants lives in hardware MMIO registers:

- `BIFP4_0_*` fields map to PCIe port 4 register state, including link-training state machines, speed/width negotiation, equalization coefficients, credit accounting, error-injection controls, and flow-control counters.
- `BIF0_*` fields map to PCIe direction/common state for port 0, including common controls, last received TLP capture registers, performance counters, straps, PRBS test state, and software reset state.

The companion offset header places the `BIFP4_0_*` registers around offsets `0x411080` through `0x4111ad` and starts `nbio_pcie0_pciedir` at base address comment `0x11180000`, with `BIF0_*` offsets starting at `0x420000`. The reset registers covered here begin at `regBIF0_SWRST_COMMAND_STATUS` offset `0x420100`.

## Dependencies

Direct dependencies:

- C preprocessor inclusion by users of NBIO 7.7.0 register fields.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` for the matching `reg...` address macros and `_BASE_IDX` constants.
- AMDGPU register helper macros and accessors, including `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `SOC15_REG_OFFSET`.

Observed code dependency:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header and uses nearby `BIF0` shift/mask definitions for NBIO setup, clock gating, and light sleep. For example, `BIF0_PCIE_CNTL2__SLV_MEM_LS_EN_MASK` is in this chunk and is used when toggling medium-grain light sleep. Some related fields used by the same C file, such as `BIF0_CPM_CONTROL__*` and `BIF0_PCIE_TX_POWER_CTRL_1__*`, are outside this chunk.

## Risks

- Generated-header integrity is the central risk. A wrong shift or mask silently programs the wrong hardware bits and can affect PCIe link training, ASPM/L1 substates, flow control, resets, error handling, or performance counters.
- The chunk starts and ends inside register groups. Reviewing or editing only this range can miss paired definitions immediately outside the chunk: `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P__RX_CREDITS_ALLOCATED_PD__SHIFT` precedes the chunk, while most `BIF0_SWRST_COMMAND_1` fields and all of its masks follow the chunk.
- `BIFP4_0` and `BIF0` names refer to different PCIe blocks. Accidentally pairing a field macro from this header with the wrong `reg...` offset macro can produce valid C that accesses an unrelated register.
- Several fields are operationally sensitive: reset command/status bits, link speed/width control, link management masks, error-injection fields, and PRBS controls should not be toggled casually in normal driver paths.
- Mask constants use `L` suffixes and include high-bit values such as `0x80000000L`. Callers should keep these in unsigned 32-bit contexts to avoid signedness surprises in comparisons or shifts.
- Many fields are multi-bit enumerations, but this header only gives bit positions and masks. Valid enum values, write-one-to-clear behavior, sticky status semantics, and reset defaults must come from hardware documentation or generated register specs, not from this chunk alone.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P` and the previous `BIFP4_0_PCIE_RX_CNTL3` group.
- The following chunk contains the rest of `BIF0_SWRST_COMMAND_1`, then `BIF0_SWRST_CONTROL_*`, endpoint reset controls, `BIF0_CPM_CONTROL`, and additional clock/power fields that are used with some `BIF0` fields in driver code.
- Address definitions for every register in this chunk are in `nbio_7_7_0_offset.h`, not this file. Any merged report should pair shift/mask groups with those offsets and the `BASE_IDX` values.
- Runtime semantics for fields such as LTSSM states, equalization controls, PRBS modes, strap meanings, and reset sequencing are not encoded here. They require hardware register documentation or inspection of all driver call sites.


### chunk_1799a481a02e_0036 lines 84980-87376

# Chunk Research: chunk_1799a481a02e_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 84980-87376

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 shift/mask register header. It contains C preprocessor constants only: field shift macros named `REGISTER__FIELD__SHIFT` and field mask macros named `REGISTER__FIELD_MASK`, with generated `//REGISTER` comments delimiting register groups. There are no functions, structs, enums, storage objects, conditionals, loops, or executable statements in this range.

The visible range contains 2,175 `#define` lines across 219 register groups: 1,080 `__SHIFT` definitions and 1,095 `_MASK` definitions. The mismatch is caused by chunk boundaries. The chunk starts inside `BIF0_SWRST_COMMAND_1`, after the earlier `RESETPCS*`, `SWITCHCLK`, and `RESETAXIMST` shift definitions, but it includes that register's masks. It ends inside `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION`, before the final memory-completion exception masks and before the following PIO log registers.

The first part covers BIF0 reset, reset-control, clock/power-management, SMN aperture, lane count, SMU handshake/status, PCIe master/slave, link-control CPM, RX margining, TX tracking/power/status, master control, HIP, fenced, and TXCLK performance-counter fields. At line 85935 the visible address-block context switches to `nbio_pcie1_bifplr0_cfgdecp`, after which the chunk covers the `BIFPLR0_1_*` PCI/PCIe configuration-space field map from conventional PCI header fields through PCIe capabilities, MSI, vendor-specific capabilities, virtual channels, device serial number, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substates, DPC, and the beginning of root-port PIO error handling.

## APIs And Data Defined

The public API surface is the generated macro namespace consumed by AMDGPU register helpers and direct bit operations. Callers pair these field constants with matching register offsets from `nbio_7_7_0_offset.h`, then use helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, or raw `mask`/`shift` arithmetic.

Major visible macro families include:

- `BIF0_SWRST_COMMAND_1` and `BIF0_SWRST_CONTROL_0` through `BIF0_SWRST_CONTROL_6`: reset command bits, reset clock-enable/control bits, automatic-test enables, and write-enable style fields for ports, PCS lanes, AXI interfaces, PCFG/LNCT/MNTR/HLTR/CPM/PHY, strap-valid, and BIF0 global/core/register/PHY/config reset domains.
- `BIF0_CPM_CONTROL`, `BIF0_CPM_SPLIT_CONTROL`, `BIF0_CPM_CONTROL_EXT`, `BIF0_LC_CPM_CONTROL_0`, and `BIF0_LC_CPM_CONTROL_1`: dynamic clock gating, L1/L1.1/L1.2 power gating, gate latency, idle status, refclk behavior, link-power-management, L0s/L1 entry, timer, and link-side clock/power controls.
- SMN/SMU/interrupt handshake fields: `BIF0_SMN_APERTURE_ID_A/B`, `BIF0_SMU_HP_STATUS_UPDATE`, `BIF0_HP_SMU_COMMAND_UPDATE`, `BIF0_SMU_HP_END_OF_INTERRUPT`, and SMU interrupt-pin sharing indicators.
- BIF0 PCIe operational fields: `BIF0_PCIE_PGMST_CNTL`, `BIF0_PCIE_PGSLV_CNTL`, RX margining capability/settings, presence detect select, debug control, TX last TLP and tracking registers, TX power/status/attribute controls, bandwidth-by-unitid, master controls, master error controls, HIP registers, fenced registers, and TXCLK performance counters.
- `BIFPLR0_1_*` conventional PCI/PCIe config fields: vendor/device IDs, command/status, class/revision/header/BIST, bus numbers, I/O/memory/prefetchable windows, ROM, interrupts, bridge control, vendor and power-management capabilities, PCIe capability, device/link/slot/root capability-control-status groups, and PCIe capability version 2 fields.
- `BIFPLR0_1_*` interrupt and extended capability fields: MSI message control/address/data, subsystem ID, MSI map, vendor-specific enhanced capability, virtual-channel resources, device serial number, advanced error reporting, root error command/status, error source ID, TLP prefix logs, secondary PCIe capability, lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substate, DPC, and root-port PIO status/mask/severity/sys-error/exception fields.

The `BIFPLR0_1_PCIE_RP_PIO_*` fields near the end use repeated completion-error names for configuration, I/O, and memory transactions: `CFG_UR_CPL`, `CFG_CA_CPL`, `CFG_CTO`, `IO_UR_CPL`, `IO_CA_CPL`, `IO_CTO`, `MEM_UR_CPL`, `MEM_CA_CPL`, and `MEM_CTO`.

## Control Flow

There is no local runtime control flow. The only ordering is generated declaration order: a register comment, the visible `__SHIFT` macros for that register, and then the visible `_MASK` macros for the same register.

The indirect consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h` header.
2. NBIO code selects a register address using `reg...` constants from the offset header.
3. Code reads, writes, or read-modify-writes the register through SOC15 or PCIe-port access helpers.
4. Field helpers or direct bit operations use this chunk's masks and shifts to encode controls or decode status.

Active consumers visible in `nbio_v7_7.c` include `BIF0_CPM_CONTROL` masks for medium-grain BIF clock gating, `BIF0_PCIE_TX_POWER_CTRL_1` masks for light-sleep setup, and `BIF0_PCIE_MST_CTRL_3` fields for master-side request-size policy. Most `BIFPLR0_1_*` PCIe capability and error-reporting fields are exported for use by generated-table consumers or future NBIO/PCIe code, but their policy is not encoded in this header.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe bit layouts for mutable NBIO/BIF/PCIe hardware registers.

State represented by these fields includes:

- Reset command/control state for BIF0 ports, PCS lanes, AXI paths, configuration blocks, monitor/halt/control blocks, PHY, strap-valid handling, and reset-domain enablement.
- Clock and power state for LCLK, TXCLK, REFCLK, L1/L1.1/L1.2 power gating, clock-gate latencies, link idle conditions, CPM controls, and light-sleep related TX power behavior.
- PCIe link/transaction state such as RX margining settings, presence detect selection, TX tracking, last-TLP capture, master request sizing/attributes, bandwidth accounting, HIP debug registers, and TXCLK performance counters.
- PCI/PCIe configuration state for the `BIFPLR0_1` port, including command/status bits, bus/window decoding, PM capability state, PCIe device/link/slot/root controls, MSI message state, ACS controls, multicast controls, L1 PM substate controls, DPC state, AER status/masks/severities/logs, and root-port PIO error classification.

The macros are layout metadata, not reset values or access permissions. A field may be read-only capability, read/write control, sticky status, write-one-to-clear status, full-width log payload, or reserved hardware-defined state depending on the register semantics outside this chunk.

## Dependencies

- The direct C include consumer in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`.
- Matching register addresses and base indices are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; examples for this chunk include `regBIF0_SWRST_COMMAND_1`, `regBIF0_SWRST_CONTROL_0` through `regBIF0_SWRST_CONTROL_6`, `regBIF0_CPM_CONTROL`, `regBIF0_LC_CPM_CONTROL_0/1`, `regBIFPLR0_1_COMMAND`, `regBIFPLR0_1_DEVICE_CAP2`, `regBIFPLR0_1_PCIE_UNCORR_ERR_STATUS`, and `regBIFPLR0_1_PCIE_RP_PIO_*`, all using base index `5` in the offset header.
- Generic AMDGPU register helpers provide the functional dependency: `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and PCIe-port access helpers.
- Hardware semantics come from the generated AMD NBIO 7.7.0 register database and PCI/PCIe specifications. This chunk records field positions and masks, but not legal values, side effects, reset values, access widths, or sequencing constraints.
- Related generated headers for other NBIO generations contain similar names and repeated PCIe capability shapes, but they are not interchangeable with this NBIO 7.7.0 contract.

## Risks And Invariants

- Exact numeric fidelity is the core invariant. A one-bit shift or mask error can make driver code program or report the wrong reset, clock-gating, link, MSI, AER, ACS, DPC, or PIO error field while still compiling.
- Shift/mask pairs must remain synchronized. Single-bit masks should correspond to `1 << SHIFT`; multi-bit masks must preserve the hardware-defined width and position.
- The generated names are part of the API. Token-pasting helpers depend on exact register and field tokens, including forms where the field name itself contains words such as `MASK`, `STATUS`, `CAP`, or `CNTL`.
- This range mixes internal BIF0 control registers with `BIFPLR0_1` PCIe configuration-space fields. Similar-looking PCIe field names must be paired with the matching register prefix and offset; a field from one register family cannot be safely reused with another address.
- PCIe status and error fields may be write-one-to-clear or sticky, while capability fields may be read-only. The header does not encode that policy, so write paths must come from driver code or hardware documentation.
- Repeated lane and virtual-channel groups are index-sensitive. Lane equalization controls for lanes 0-15 and VC0/VC1 resource controls have near-identical layouts; generated prefix or lane-number drift would be hard to catch by compilation alone.
- Full-width masks such as header/TLP/prefix/log payload fields and high-bit masks with `L` suffix are intentional generated C constants. Ad hoc signed arithmetic or narrow local types around these values would be brittle.
- Chunk-local completeness checks must account for boundaries: this range starts and ends inside register groups and therefore intentionally has unpaired shifts/masks at both edges.

## Unresolved Cross-Chunk References

- `BIF0_SWRST_COMMAND_1` begins before line 84980. The register comment and earlier shift definitions for `RESETPCS0` through `RESETPCS15`, `SWITCHCLK`, and `RESETAXIMST` are outside this chunk.
- The previous chunk also contains earlier BIF0/NBIO generated context, file-level guard/license material, and likely preceding reset/control register groups needed for a full file-level narrative.
- `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION` continues after line 87376 with the `MEM_UR_CPL`, `MEM_CA_CPL`, and `MEM_CTO` masks. The following chunk starts the PIO header log and prefix log registers.
- The report cannot resolve absolute hardware access behavior from this chunk alone. Register offsets, base-index calculations, access methods, reset defaults, write-clear semantics, and legal enum values require `nbio_7_7_0_offset.h`, sibling generated default/SMN headers, hardware documentation, and consuming driver code.
- Most `BIFPLR0_1_*` PCIe capability and error fields have no visible call sites inside this chunk; their runtime behavior must be resolved from adjacent NBIO/PCIe code or generated-table consumers.


### chunk_1201f8941e7d_0037 lines 87377-89802

# Chunk Research: chunk_1201f8941e7d_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 87377-89802

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice for PCIe/NBIO register fields. It contains only C preprocessor constants: `__SHIFT` and `_MASK` macros grouped under register-name comments, plus one visible generated address-block comment at the transition into `nbio_pcie1_bifplr1_cfgdecp`. There are no functions, structs, enums, executable statements, include directives, or include-guard transitions in this range.

The range starts in the tail of `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION`, after the field shift macros and several masks for that register were defined in the previous chunk. It ends on the `//BIFPLR1_1_PCIE_MC_OVERLAY_BAR1` register comment; the shift and mask macros for that final commented register are outside the requested line window. Within the requested lines there are 2,163 `#define` directives and 261 comment lines, most of them register group markers.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `BIFPLR0_1_*__<FIELD>__SHIFT` and `BIFPLR0_1_*__<FIELD>_MASK` for the continued PCIe root-port/link-register group.
- `BIFPLR1_1_*__<FIELD>__SHIFT` and `BIFPLR1_1_*__<FIELD>_MASK` after the address-block transition to `nbio_pcie1_bifplr1_cfgdecp`.

These macros are consumed with paired address definitions from `nbio_7_7_0_offset.h`, such as `regBIFPLR0_1_PCIE_ESM_CAP_LIST`, `regBIFPLR0_1_MARGINING_PORT_CAP`, `regBIFPLR1_1_LINK_CNTL`, `regBIFPLR1_1_PCIE_UNCORR_ERR_STATUS`, and `regBIFPLR1_1_PCIE_MC_OVERLAY_BAR0`. The chunk supplies field layout only: bit positions and masks. It does not supply reset values, access permissions, legal enumerations, side-effect semantics, or hardware programming order.

Major visible register families:

- Root Port PIO diagnostic tail for `BIFPLR0_1`: the remaining `PCIE_RP_PIO_EXCEPTION` memory completion/error masks, four 32-bit TLP header-log registers, and four 32-bit TLP prefix-log registers.
- PCIe ESM capability group for `BIFPLR0_1`: enhanced capability list fields, vendor/header fields, status/control fields, and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, which encode supported ESM rates from 8.0G upward through high per-0.1G enumerated bit positions.
- Data Link Feature and 16 GT/s PHY capability groups for `BIFPLR0_1`: data-link feature capability/status, 16 GT/s enhanced capability list, link capability/control/status, parity mismatch status, and lane 0-15 equalization-control fields.
- PCIe lane margining for `BIFPLR0_1`: margining port capability/status and lane 0-15 margining control/status fields for software margining commands, payloads, timing/voltage parameters, ready/busy flags, sample count, and error count.
- CCIX/ESM and high-rate link fields for `BIFPLR0_1`: CCIX capability/header/capability/status/control fields, ESM required/optional capability fields, ESM lane 0-15 equalization-control fields for 20 GT/s and 25 GT/s, CCIX transition capability/control, and 32 GT/s link capability/control/status fields.
- `BIFPLR1_1` PCI configuration and bridge capability block: vendor/device IDs, command/status, class/revision/header/BIST, bus-number and base/limit windows, ROM/interrupt/bridge-control fields, vendor capability, PMI, PCIe capability, device/link/slot/root capabilities and controls, MSI, SSID, MSI mapping, vendor-specific enhanced capability, virtual channel capabilities/resources, device serial number, AER, secondary PCIe capability, lane error/equalization, ACS, and multicast capability/register fields through `PCIE_MC_OVERLAY_BAR0`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time macro expansion by consumers:

1. A C source includes `nbio_7_7_0_offset.h` for register addresses and this `nbio_7_7_0_sh_mask.h` header for field layouts.
2. Code selects an address macro such as `regBIFPLR1_1_LINK_CNTL2` or `regBIFPLR0_1_LINK_STATUS_32GT`.
3. Register helper macros or inline operations combine that address with this chunk's `__SHIFT` and `_MASK` constants to pack a value, isolate a read field, or perform a read-modify-write.
4. The resulting MMIO/SMN operation observes or programs PCIe link, error, capability, lane, power, MSI, bridge, ACS, or multicast state.

Wrong constants here alter runtime behavior indirectly. A bad shift places a value in the wrong bit range, a bad mask can clear or preserve unrelated bits, and a wrong register prefix can break token-pasted accessors or silently target a neighboring generated field if a similar macro exists.

## State And Data Effects

This header does not mutate software or hardware state by itself. It describes the layout of mutable hardware state for PCIe root-port and bridge-facing registers.

Observable/status-oriented state includes TLP header/prefix logs, ESM capability/status, data-link feature status, 16 GT/s and 32 GT/s link status, local/RTM parity mismatch status, lane margining status and error counts, CCIX/ESM status, PCI command/status and bridge secondary status, PCIe device/link/slot/root status, MSI capability fields, virtual-channel status, AER error status/header logs/source IDs, lane error status, ACS capability, and multicast receive/block/overlay registers.

Control-oriented state includes ESM control, 16 GT/s and 32 GT/s link control, lane equalization controls, margining lane controls, CCIX ESM and transition controls, PCI command bits, bridge windows and controls, PMI status/control, PCIe device/link/slot/root controls, MSI control/data/address fields, virtual-channel resource controls, AER masks/severity/root-error command, secondary PCIe link control, lane equalization controls, ACS control, and multicast control/address/overlay fields.

The repeated lane groups are structurally important. Lane 0-15 equalization and margining macros use the same field shapes under different lane-indexed register prefixes. Consumers must still know the negotiated link width, active-lane mapping, and safe sequencing from code or hardware documentation outside this header.

## Dependencies

- The direct include site found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h`.
- Register address and base-index definitions for this chunk's fields are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`. Visible examples include `BIFPLR0_1_PCIE_ESM_*` at base index 5 and `BIFPLR1_1_PCIE_ACS_*` / `BIFPLR1_1_PCIE_MC_*` at base index 5.
- Runtime access depends on AMDGPU NBIO register helpers and hardware accessors in the NBIO 7.7 implementation, not on logic in this generated header.
- Similar generated NBIO revisions, such as `nbio_7_0_*` and `nbio_7_2_0_*`, define related register families. They are useful for pattern comparison but should not be treated as interchangeable because addresses, prefixes, and field availability differ by ASIC/NBIO revision.
- Semantic validation requires the register database or generator source for NBIO 7.7.0. This chunk alone cannot prove access type, reset value, sticky/write-clear behavior, reserved-bit rules, or legal values for multi-bit fields.

## Risks And Invariants

- Numeric fidelity is the core invariant. These constants are hardware ABI data, so a one-bit shift or mask error can silently corrupt PCIe/NBIO register programming.
- Most fields should appear as a matched `__SHIFT` and `_MASK` pair with identical register and field prefixes. This line range intentionally violates that expectation at both boundaries because it starts inside `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION` and ends before `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1` fields.
- Register prefixes encode topology and block identity. Mixing `BIFPLR0_1` and `BIFPLR1_1`, or copying between lane-indexed groups, can compile cleanly while programming the wrong port, root-port instance, or lane.
- Capability-list fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` are generic PCIe extended-capability layout fields. Consumers should not infer device-specific behavior from these macros alone.
- Error-handling fields are risk-sensitive. RP PIO exception/log fields, AER uncorrectable/correctable status/mask/severity fields, root-error command/status fields, and ACS controls can affect fault reporting, isolation, interrupt behavior, and peer-to-peer traffic handling.
- Link-training and signal-integrity fields are risk-sensitive. ESM, 16 GT/s/32 GT/s link controls, lane equalization, margining controls, CCIX/ESM controls, and lane status fields may affect link stability or training progress if used out of sequence.
- Bridge/resource fields are risk-sensitive. Base/limit windows, command bits, bus-number fields, ROM base address, multicast address/block/overlay controls, and virtual-channel resource controls influence decode and routing behavior.
- Status and control fields use the same macro style. Callers must learn from external documentation whether a field is read-only, read/write, write-one-to-clear, sticky, self-clearing, or reserved.
- The file is generated and very large. Manual edits are brittle and can diverge from the paired offset/default headers or the silicon register database.

## Unresolved Cross-Chunk References

- Lines before 87377 contain the beginning of `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION`, including its register comment, shift macros, and the earlier CFG/IO masks. This chunk only contains the final memory-related masks for that register.
- Lines after 89802 contain the `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1__MC_OVERLAY_BAR_1__SHIFT` and `_MASK` macros, followed by `BIFPLR1_1_PCIE_L1_PM_SUB_CAP_LIST` and later L1 PM substate fields.
- Offset/address definitions, base indices, and any default values are outside this chunk, primarily in `nbio_7_7_0_offset.h` and any generated default headers for this ASIC family.
- Runtime programming sequences for ESM, data-link feature handling, 16 GT/s and 32 GT/s link setup, lane margining, CCIX transition, PCI bridge/resource setup, MSI, AER, secondary PCIe capabilities, ACS, and multicast are implemented outside this generated header.
- Access permissions, reset values, sticky/write-clear behavior, reserved-bit policy, and legal enumerations for multi-bit fields are not visible in this chunk.


### chunk_cd4eeed35659_0038 lines 89803-92217

# Chunk Research: chunk_cd4eeed35659_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 89803-92217

## Scope

This chunk is a generated AMD NBIO 7.7.0 register field mask/shift header slice. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, executable statements, or include-guard boundaries in this range.

The range starts at the final field definitions for `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1`, then covers late `BIFPLR1_1` PCIe capability/extended-capability fields through 32 GT link capability/status. At line 91181 it switches into `addressBlock: nbio_pcie1_bifplr2_cfgdecp`, covering the beginning and midsection of the `BIFPLR2_1` PCIe bridge/config space through `BIFPLR2_1_PCIE_LANE_3_EQUALIZATION_CNTL`.

The chunk contains 2,166 visible `#define` directives: 1,083 `__SHIFT` macros and 1,083 matching `_MASK` macros. The field sets are split across two register-prefix families: `BIFPLR1_1` and `BIFPLR2_1`.

## APIs And Data Defined

- The public API surface is a dense set of bitfield constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants give the bit position for a field inside a register value. `_MASK` constants give the field mask used to isolate or update that value.
- These names are designed for AMD register helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`, where the register token and field token are pasted into `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- No register offsets are defined here. The matching offset constants live in `nbio_7_7_0_offset.h` as `regBIFPLR1_1_*` and `regBIFPLR2_1_*`, mostly using `BASE_IDX 5` for this address space.
- The first two lines in scope are the `MC_OVERLAY_BAR_1` shift/mask pair for `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1`; the comment heading for that register is before this chunk.

Major visible `BIFPLR1_1` register families include:

- L1 PM substate capability/control fields: `PCI_PM_L1_2_SUPPORTED`, `ASPM_L1_2_SUPPORTED`, link activation, common-mode restore time, LTR threshold value/scale, and power-on timing.
- Downstream Port Containment and Root Port PIO logging: DPC capability/control/status, error source ID, PIO status/mask/severity/system-error/exception fields, header logs, and TLP prefix logs.
- ESM and CCIX capabilities: ESM capability headers/status/control plus large ESM capability registers with per-lane speed-vector fields, CCIX headers/capability/control, ESM status, and per-lane 20 GT/25 GT equalization controls.
- Data Link Feature and high-speed PHY capability fields: DLF cap/status, 16 GT link cap/control/status, parity mismatch status, 16 GT lane equalization, PCIe margining port/lane control/status, and 32 GT link cap/control/status.

Major visible `BIFPLR2_1` register families include:

- Standard PCI/PCIe bridge configuration fields: vendor/device ID, command/status, class/revision/header/BIST, bus numbers, IO/memory/prefetchable windows, ROM base, interrupt line/pin, bridge control, vendor/adapter IDs, and power-management capability/status/control.
- PCIe capability fields: device/link/slot/root capability, control, and status registers; PCIe Gen2+ device/link capability/control/status; MSI and subsystem ID capability fields; MSI mapping and vendor-specific enhanced capability fields.
- Virtual Channel resources: VC capability/control/status plus VC0 and VC1 resource capability/control/status bitfields.
- Advanced Error Reporting: enhanced capability header, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- Secondary PCIe enhanced capability and equalization: Link Control 3, lane error status, and lane 0-3 equalization control fields.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time macro expansion in code that includes this header.

The typical consuming path is:

1. `amdgpu/nbio_v7_7.c` includes `nbio_7_7_0_offset.h` and `nbio_7_7_0_sh_mask.h`.
2. NBIO code reads or writes a register using a `regBIF...` offset from the offset header through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, or `WREG32_PCIE_PORT`.
3. Field update/extract helpers paste the register and field tokens into the matching `__SHIFT` and `_MASK` macros defined by this header.
4. The resulting bit operations configure or query hardware registers.

This chunk therefore affects runtime behavior indirectly. Wrong masks or shifts can cause a consumer to test, clear, set, or preserve the wrong bits while all C code still compiles.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to manipulate MMIO register values in AMD NBIO/PCIe configuration space.
- Hardware state affected by downstream consumers includes PCIe L1 substate enablement/timing, DPC and Root Port PIO error signaling, AER reporting/masking/severity, link capability/control/status reporting, MSI/MSI mapping fields, bridge window configuration, slot/root status, VC resource setup, lane equalization, lane margining, CCIX/ESM capability state, and TLP/header error logs.
- Several registers expose status or log fields. Consumers must preserve write-one-to-clear or hardware-owned semantics defined outside this header; the macros only identify bits.
- Some masks span full 32-bit values, for example overlay BARs and TLP/header log words. Others are narrow packed fields with adjacent neighbors, making shift/mask fidelity important for read-modify-write operations.

## Dependencies

- Direct include user found in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`.
- Companion offset header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, which defines the `regBIFPLR1_1_*` and `regBIFPLR2_1_*` register addresses corresponding to these field masks.
- Companion/default-value data: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`, which contains defaults for many visible registers such as `smnBIFPLR1_1_PCIE_L1_PM_SUB_*_DEFAULT` and `smnBIFPLR2_1_PCIE_*_DEFAULT`.
- Consuming helpers are part of the AMDGPU register-access infrastructure, including `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- Nearby generated NBIO headers for other IP revisions, such as `nbio_7_0_sh_mask.h` and `nbio_7_2_0_sh_mask.h`, contain structurally similar field definitions but are not interchangeable contracts for NBIO 7.7.0.

## Risks And Invariants

- Numeric fidelity is the main invariant. Changing one shift or mask can silently corrupt register programming, especially in packed PCIe capability and AER fields.
- Register/field token spelling is part of the API. Token-pasting helpers require exact names like `BIFPLR2_1_PCIE_UNCORR_ERR_MASK__CPL_TIMEOUT_ERR_MASK_MASK`; renaming or normalizing doubled `MASK` suffixes would break consumers.
- Mask/shift pairs must stay consistent. Every visible field in this chunk has both a `__SHIFT` and `_MASK` macro; generated validation should preserve that pairing.
- The chunk starts mid-register: `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1` has its heading and possibly preceding context outside the range. Treating this slice as standalone loses that context.
- The chunk ends mid-family: only `BIFPLR2_1_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 3 are visible. Later lane equalization registers continue after line 92217.
- Shared register offsets are expected in the companion offset header. For example capability/control pairs and per-lane groups can alias the same 32-bit register while exposing different field names; duplicate offset values are not automatically errors.
- PCIe status, error, and log registers often have side-effectful hardware semantics. A mask being defined here does not imply it is safe to write the field without the device-specific access sequence.
- Because the file is generated, manual edits are high risk unless tied to a documented hardware-register database correction and checked against the matching offset/default headers.

## Unresolved Cross-Chunk References

- The heading and preceding register context for `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1` are before line 89803.
- `BIFPLR1_1` earlier PCIe capability, ACS, MC, and lane-equalization definitions before this chunk are needed to understand the full capability-chain layout.
- `BIFPLR2_1_PCIE_LANE_4_EQUALIZATION_CNTL` through later `BIFPLR2_1` PCIe capability groups continue after line 92217.
- Absolute register addresses and base-index selection require `nbio_7_7_0_offset.h`; this chunk only provides field layout.
- Runtime safety rules for status clearing, error logging, DPC/AER behavior, PM substates, and equalization sequencing are implemented or documented outside this header.
- The generator or source register database that explains capability ordering, reserved bits, aliases, and revision differences is not visible in this chunk.


### chunk_322170c20708_0039 lines 92218-94638

# Chunk Research: chunk_322170c20708_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 92218-94638

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice. It contains only C preprocessor constants for PCIe/NBIO register bitfields; there are no functions, structs, enums, storage objects, executable statements, or local preprocessor conditionals in this range.

The slice contains 2,166 visible `#define` lines: 1,086 `__SHIFT` constants and 1,080 `_MASK` constants. It starts at the `BIFPLR2_1_PCIE_LANE_4_EQUALIZATION_CNTL` register and runs through the first part of `BIFPLR3_1_PCIE_UNCORR_ERR_MASK`. It also crosses a generated address-block boundary at line 93804 from `BIFPLR2_1` PCIe link/capability definitions into `nbio_pcie1_bifplr3_cfgdecp` / `BIFPLR3_1` PCI config-space definitions.

## APIs And Data Defined

The exported API is generated macro data used by AMDGPU register access helpers:

- `BIFPLR*_1_<REGISTER>__<FIELD>__SHIFT`: bit offset of a field inside a register.
- `BIFPLR*_1_<REGISTER>__<FIELD>_MASK`: mask for the same field.

Major `BIFPLR2_1` groups in this range:

- PCIe lane equalization controls for lanes 4-15, with downstream/upstream TX preset and RX preset hint fields.
- ACS capability and control fields, including source validation, translation blocking, peer-to-peer request/completion redirect, upstream forwarding, egress control, direct translated P2P, I/O request blocking, target access control, and unclaimed request redirect control.
- Multicast capability/control/address/receive/block/overlay BAR fields.
- L1 PM substate capability and control fields, including PCI-PM L1.2/1.1 support, ASPM L1.2/1.1 support, L1 PM substate enable bits, common-mode restore time, power-on scale/value, and LTR L1.2 threshold.
- Downstream Port Containment fields for capability, control, status, source ID, and root-port PIO status/mask/severity/system-error/exception/header-log/prefix-log registers.
- ESM and CCIX capability blocks, including ESM vendor headers, ESM enable/status, supported data-rate bitmaps from 8.0 GT/s through 28.0 GT/s, CCIX capability/control/status fields, CCIX ESM required/optional capability fields, and CCIX TLP format controls.
- Data Link Feature capability/status, 16GT PHY capability/status/equalization/parity fields, per-lane 16GT equalization controls for lanes 0-15, PCIe margining port/lane controls and status for lanes 0-15, per-lane ESM 20GT and 25GT equalization presets, and 32GT link capability/control/status fields.

Major `BIFPLR3_1` groups in this range:

- Conventional PCI/PCIe bridge configuration header fields: vendor/device ID, command/status, revision/class/prog-if, cache-line/latency/header/BIST, primary/secondary/subordinate bus numbers, I/O and memory base/limit windows, prefetchable windows, ROM base, interrupt line/pin, and bridge control.
- Standard and extended capability structures: vendor capability, power management, PCIe capability, device/link/slot/root capability/control/status, MSI, SSID, MSI map, vendor-specific enhanced capability, virtual channel resources, device serial number, and advanced error reporting capability header.
- PCIe error fields visible at the end of the chunk: complete `BIFPLR3_1_PCIE_UNCORR_ERR_STATUS` status bits and a partial `BIFPLR3_1_PCIE_UNCORR_ERR_MASK` definition through `UNSUPP_REQ_ERR_MASK_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only sequence is the generated register-map order:

1. Finish the `BIFPLR2_1` PCIe lane/capability/link-management-style macro families.
2. Enter the `nbio_pcie1_bifplr3_cfgdecp` address block.
3. Define `BIFPLR3_1` PCI configuration header and capability field layouts.
4. Stop inside the `BIFPLR3_1_PCIE_UNCORR_ERR_MASK` mask list.

Runtime behavior is implemented by consumers that combine these macros with matching register-offset macros and AMDGPU/SOC15 read, write, and read-modify-write helpers.

## State And Data Effects

This header chunk has no direct side effects. It does not access hardware, allocate memory, mutate driver structures, register callbacks, or change build configuration.

The constants indirectly describe hardware state and write-sensitive controls. Consumers may use them to interpret or program PCIe link training and equalization, ASPM/L1 substates, ACS routing/security controls, multicast windows, DPC/AER error handling, PIO exception handling, data-link feature negotiation, ESM/CCIX capabilities, lane margining, virtual-channel resources, MSI message fields, bridge windows, and PCIe device/link/slot/root controls.

Several fields are status-like or sticky-error fields, while others are enables or control bits. This chunk does not encode access permissions, reset values, write-one-to-clear behavior, polling requirements, or required programming order.

## Dependencies

- Matching register address macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk only provides field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_sh_mask.h`, so exact symbol spelling is part of the compile-time contract for NBIO 7.7 driver code.
- Register helper macros that paste register and field tokens depend on the `__SHIFT` and `_MASK` suffix convention staying exact.
- The surrounding file-level include guard `_nbio_7_7_0_SH_MASK_HEADER` is opened near the top of the file and is outside this chunk.
- Hardware semantics come from the generated ASIC register database and the consuming driver logic, not from this macro-only slice.

## Risks And Invariants

- Bit exactness is the key invariant. A bad shift or mask can silently redirect a register read-modify-write while the C still compiles.
- The chunk intentionally has an unbalanced shift/mask count because line 94638 cuts through `BIFPLR3_1_PCIE_UNCORR_ERR_MASK`; the remaining masks start on line 94639.
- Names containing `MASK` as part of the register or field name produce doubled suffixes such as `BIFPLR3_1_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; consumers and validators must distinguish the field name from the generated `_MASK` suffix.
- Per-lane macro families must preserve lane numbering. The chunk includes partial 2.5/5/8GT-style lane equalization for lanes 4-15, full 16GT equalization for lanes 0-15, full margining control/status for lanes 0-15, and full ESM 20GT/25GT equalization for lanes 0-15.
- Control fields for ACS, DPC, AER, MSI, virtual channels, bridge windows, L1 substates, CCIX, and high-speed link equalization can alter routing, isolation, interrupt delivery, error reporting, or link stability when used by consumers.
- Reserved fields and full-register masks should be treated as hardware ABI data. This chunk does not say whether reserved bits must be preserved, written as zero, or ignored.

## Unresolved Cross-Chunk References

- Lines before 92218 contain the earlier `BIFPLR2_1_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 3 definitions and the preceding `BIFPLR2_1_PCIE_LANE_ERROR_STATUS` block.
- Lines after 94638 contain the rest of `BIFPLR3_1_PCIE_UNCORR_ERR_MASK`, then `BIFPLR3_1_PCIE_UNCORR_ERR_SEVERITY`, corrected-error, AER log, and later `BIFPLR3_1` capability/error fields.
- Register offsets, default values, access permissions, W1C/sticky behavior, and sequencing requirements are outside this chunk and must be resolved from companion generated headers, hardware docs, or consuming AMDGPU code.
- The logical relationship between `BIFPLR2_1` and `BIFPLR3_1` instances is only implied by the generated prefixes and address-block marker; this slice does not identify topology or runtime instance selection.


### chunk_af7819163e98_0040 lines 94639-97059

# Chunk Research: chunk_af7819163e98_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 94639-97059

## Scope

This chunk is a data-only slice of the generated NBIO 7.7.0 shift/mask header. It contains C preprocessor constants for PCIe/NBIO register bitfields and no functions, structs, enums, inline helpers, or executable statements.

The range begins in the tail of `BIFPLR3_1_PCIE_UNCORR_ERR_MASK`, continues through the remainder of the `BIFPLR3_1` PCIe root-port capability and extended-capability field definitions, then crosses at line 96427 into `// addressBlock: nbio_pcie1_bifplr4_cfgdecp`. It ends at the first field macro of `BIFPLR4_1_SSID_CAP`, so both the opening and closing boundaries are mid-register from the perspective of this header.

## APIs And Data Defined

- The public API surface is 2,167 visible `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `*_SHIFT` macros define bit offsets within a register field. Examples include `BIFPLR3_1_PCIE_ROOT_ERR_STATUS__ADV_ERR_INT_MSG_NUM__SHIFT 0x1b` and `BIFPLR4_1_DEVICE_CAP2__FRS_SUPPORTED__SHIFT 0x1f`.
- `*_MASK` macros define the bit masks for those same fields. Examples include `BIFPLR3_1_PCIE_ADV_ERR_CAP_CNTL__FIRST_ERR_PTR_MASK 0x0000001FL` and `BIFPLR4_1_LINK_STATUS2__DRS_MESSAGE_RECEIVED_MASK 0x8000L`.
- The chunk defines 1,596 `BIFPLR3_1` field macros and 571 `BIFPLR4_1` field macros.
- The matching register addresses are not defined here. They live in `nbio_7_7_0_offset.h`, for example `regBIFPLR3_1_PCIE_UNCORR_ERR_SEVERITY 0x440c57` and `regBIFPLR4_1_DEVICE_CAP2 0x44101f`, both with base index `5`.

Major `BIFPLR3_1` groups visible in this chunk include:

- Advanced Error Reporting fields: uncorrectable error severity, correctable error status/mask, AER capability/control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- PCIe extended capability lists and controls: secondary enhanced capability list, Link Control 3, lane error status, per-lane 8 GT/s equalization controls for lanes 0-15, ACS capability/control, multicast capability/control/address/receive/blocking/overlay registers, L1 PM substate capability/control, and DPC capability/control/status/error-source fields.
- Root Port PIO and ESM fields: PIO status/mask/severity/system-error/exception registers plus header and prefix logs; ESM headers/status/control and capability registers 1-7 with large sets of supported-speed, lane, preset, DFE, FOM, LFSR, loopback, and equalization-advertisement bits.
- Data Link Feature, 16 GT/s PHY, margining, CCIX, 20/25 GT/s ESM lane equalization, CCIX transition, and 32 GT/s link capability/control/status fields.

Major `BIFPLR4_1` groups visible in this chunk include:

- Legacy PCI configuration and bridge fields: vendor/device IDs, command/status, revision and class code, cache/latency/header/BIST, bus numbers, I/O and memory windows, prefetchable windows, capability pointer, ROM base address, interrupt line/pin, bridge control, vendor capability, adapter ID, and power-management capability/status/control.
- PCIe capability fields: PCIe capability header, device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, Device Capabilities 2, Device Control 2, Link Capabilities 2, Link Control 2, Link Status 2, Slot Cap 2, Slot Control 2, and Slot Status 2.
- MSI and subsystem-ID capability fields: MSI capability list, MSI message control, message address/data fields, MSI 64-bit data variant, SSID capability list, and the first `SUBSYSTEM_VENDOR_ID` shift for `BIFPLR4_1_SSID_CAP`.

## Control Flow

There is no runtime control flow in this chunk. The control-flow impact is indirect through compile-time constants consumed by register access macros.

Typical consuming flow:

1. A C source includes `nbio_7_7_0_offset.h` and this `nbio_7_7_0_sh_mask.h` header.
2. Code computes a register address with a SOC15 helper such as `SOC15_REG_OFFSET(NBIO, inst, reg...)`, using the matching `reg...` and `reg..._BASE_IDX` constants from the offset header.
3. Code reads or writes the register through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, or `WREG32_PCIE_PORT`.
4. Code extracts or updates fields with token-pasting helpers such as `REG_GET_FIELD(value, REGISTER, FIELD)` or `REG_SET_FIELD(value, REGISTER, FIELD, new_value)`, which depend on these exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.

Because these macros describe PCIe error reporting, link capabilities, power management, lane equalization, DPC, ACS, CCIX, and MSI fields, wrong constants can redirect later driver decisions about error handling, link training, bridge configuration, interrupt setup, and capability exposure.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe bit layout for hardware state in NBIO PCIe configuration/register space.
- Driver state affected by consumers includes PCIe AER status/severity/masks, correctable/uncorrectable error reporting, root error status, DPC state, ACS and multicast controls, L1 PM substates, ESM/equalization settings, lane margining controls/status, CCIX/transition capabilities, link status/control fields, bridge-window fields, power-management status/control, MSI message programming, and subsystem IDs.
- Several config-space registers intentionally share an address in the offset header while this header splits their field names by semantic register view. Examples visible near this chunk include `BIFPLR4_1_LINK_CNTL` and `BIFPLR4_1_LINK_STATUS` sharing `0x44101a`, `BIFPLR4_1_SLOT_CNTL` and `BIFPLR4_1_SLOT_STATUS` sharing `0x44101c`, and `BIFPLR4_1_DEVICE_CNTL2` and `BIFPLR4_1_DEVICE_STATUS2` sharing `0x441020`.
- The chunk contains many repeated lane patterns. Lanes 0-15 use repeated field shapes for 8 GT/s equalization, 16 GT/s equalization, margining control/status, and 20/25 GT/s ESM equalization. Consumers may rely on this regularity when assembling per-lane operations, even though this header only provides individual macros.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and this shift/mask header for NBIO 7.7.0 register programming.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies the companion `reg...` addresses and `reg..._BASE_IDX` constants for these field macros.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h` defines SOC15 register-address helpers that combine an IP block, instance, register offset, and base index.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` defines lower-level MMIO/PCIe read-write helpers and `REG_SET_FIELD`/`REG_GET_FIELD` style field manipulation helpers that consume the `__SHIFT` and `_MASK` macros.
- Neighbor generated NBIO headers such as `nbio_7_0_sh_mask.h` and `nbio_7_2_0_sh_mask.h` contain related field layouts, but this file is the ASIC-specific contract for NBIO 7.7.0.

## Risks And Invariants

- The core invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently extract the wrong status bit or write a neighboring control bit.
- Macro names are part of the API. Token-pasting helpers require the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling; renames or suffix changes are compile-time breaks.
- Shift/mask pairs must remain consistent. For single-bit fields, the mask should equal `1 << shift`; for multi-bit fields, the mask must cover the documented width at the documented shift.
- Boundary-local validation must account for chunk splitting. This range starts after the `BIFPLR3_1_PCIE_UNCORR_ERR_MASK` shift definitions and ends before the rest of `BIFPLR4_1_SSID_CAP`, so a local pair check would report false missing fields unless adjacent chunks are included.
- Repeated per-lane blocks are copy-paste sensitive. A lane number mismatch in a macro name, or a copied mask from a different speed-generation block, would compile but could corrupt link-training or margining behavior for only one lane.
- Shared offset aliases in the companion offset header are intentional for split PCI config words. Duplicate register addresses should not be treated as errors without checking whether the field groups represent different halves or views of the same config dword.
- Some masks use 16-bit-looking values and others use 32-bit values with an `L` suffix. Consumers should treat them as unsigned bit masks in register-width context and avoid sign-sensitive transformations.
- Since this is generated hardware definition data, manual edits should be considered high risk unless backed by the ASIC register database or a regeneration step.

## Unresolved Cross-Chunk References

- The preceding chunk contains the comment and earlier shift definitions for `BIFPLR3_1_PCIE_UNCORR_ERR_MASK`; this chunk only includes that register's later mask macros.
- The following chunk contains the rest of `BIFPLR4_1_SSID_CAP`, including `SUBSYSTEM_ID__SHIFT` and both masks, plus subsequent `BIFPLR4_1` capability groups.
- The rest of the `BIFPLR3_1` address block before line 94639 is needed to understand the full root-port configuration context leading into AER.
- Absolute register-address correctness cannot be verified from this chunk alone; it requires the matching offset header and the runtime `adev->reg_offset` base table used by SOC15 helpers.
- Actual write/read semantics, reset values, write-one-to-clear behavior, and hardware side effects are not encoded in this shift/mask slice. They require the AMD register specification, default headers where present, and consuming NBIO/PCIe driver code.


### chunk_d72a64c8e969_0041 lines 97060-99479

# Chunk Research: chunk_d72a64c8e969_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 97060-99479

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 shift/mask header. It contains C preprocessor constants only: register-field `__SHIFT` macros and matching `_MASK` macros for PCIe bridge configuration spaces. There are no functions, structs, enums, include directives, conditionals, or executable C statements in this range.

The range starts inside the `BIFPLR4_1_SSID_CAP` group, then covers a large set of `BIFPLR4_1` PCIe capability, error-reporting, lane-equalization, margining, CCIX/ESM, and high-speed link field definitions. It then crosses the generated address-block marker for `nbio_pcie1_bifplr5_cfgdecp` and begins the `BIFPLR5_0` bridge configuration field set through the first visible `SLOT_STATUS` masks. The chunk ends before the rest of `BIFPLR5_0_SLOT_STATUS` is visible.

The chunk has 2,163 `#define` lines and 255 register/comment marker lines. Its API value is compile-time bit layout: it does not define register offsets, base addresses, or access functions.

## APIs And Data Defined

- The public API surface is macro names following the generated pattern `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- Visible macros define bit positions and bit masks for 16-bit and 32-bit PCIe configuration registers. Masks use an `L` suffix, such as `0x0001L`, `0x00FFL`, `0x000F0000L`, and `0xFFFFFFFFL`.
- Register addresses are not defined here. Consumers need the matching NBIO 7.7.0 offset/base headers to combine these field masks with actual MMIO or configuration-space addresses.
- The `BIFPLR4_1` portion includes PCIe capability-list fields, MSI-map capability fields, vendor-specific enhanced capability fields, virtual-channel capability/control/status fields, device serial number fields, advanced error reporting fields, secondary PCIe capability fields, ACS/multicast capability fields, L1 PM substate fields, DPC and RP PIO fields, ESM fields, data-link feature fields, 16GT/32GT link fields, margining fields, and CCIX fields.
- Repeated lane groups are exposed for lanes 0 through 15. These include `PCIE_LANE_*_EQUALIZATION_CNTL`, `LANE_*_EQUALIZATION_CNTL_16GT`, `LANE_*_MARGINING_LANE_CNTL`, `LANE_*_MARGINING_LANE_STATUS`, and ESM lane equalization control groups for 20GT and 25GT.
- The `BIFPLR5_0` portion starts a new address block and defines standard PCI/PCIe bridge configuration fields: vendor/device IDs, command/status, class/revision, cache/latency/header/BIST, bus numbers, I/O and memory windows, ROM base, interrupts, bridge controls, vendor/adapter/PMI capability fields, PCIe device/link/slot capability and control/status fields.

Major visible register families:

- PCIe capability list headers: `*_ENH_CAP_LIST`, `*_CAP_LIST`, `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
- Configuration identity and bridge fields: vendor/device IDs, command/status, class code, bus numbers, memory and prefetchable memory windows, I/O base/limit, interrupt line/pin, and bridge control fields.
- Virtual channel fields: port VC capability/control/status and VC0/VC1 resource capability/control/status fields.
- Error handling fields: AER uncorrectable/correctable status, mask, severity, header logs, root error command/status, error source ID, DPC control/status/source, and RP PIO status/mask/severity/sys-error/exception/log fields.
- Link training and high-speed capability fields: standard link cap/control/status, link control 3, lane error status, 16GT and 32GT link capability/control/status, lane equalization presets and coefficients.
- Power-management and reliability fields: L1 PM substate capability/control fields, data-link feature fields, ESM capability/status/control fields, and CCIX ESM fields.
- Margining and lane diagnostics: margining port capability/status and per-lane margining control/status fields.

## Control Flow

There is no runtime control flow in this chunk. The header contributes tokens used by other driver code at compile time.

Typical consuming flow:

1. AMDGPU/NBIO code includes this shift/mask header with the matching NBIO 7.7.0 offset header.
2. A register helper reads or writes a PCIe/NBIO register selected by an offset macro from another generated header.
3. The helper uses the `__SHIFT` and `_MASK` macros to pack a field into a register value or extract a field from a read value.
4. Hardware behavior changes only when the consumer performs the register read/write; this header itself does not execute.

The macros can still influence driver control indirectly. Polling loops, interrupt handlers, error recovery, link retraining, equalization, margining, and DPC flows may branch based on field values extracted with these masks.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to interpret or modify hardware state in the `BIFPLR4_1` and `BIFPLR5_0` PCIe bridge configuration register spaces.
- `BIFPLR4_1` state represented here includes MSI mapping enable/fixed/type fields, virtual-channel mapping and arbitration, serial-number words, AER status/mask/severity/logging, root error command/status, ACS controls, multicast controls and address masks, L1 PM substate timing and enable bits, DPC controls/status/source IDs, RP PIO error classification and logs, ESM status/control/capability fields, data-link feature exchange, PCIe 16GT/32GT link controls, CCIX capability/control, and lane equalization or margining state.
- `BIFPLR5_0` state represented here includes PCI command enables, bridge status bits, class and header identity fields, bus-number routing, I/O and memory aperture configuration, interrupt routing, bridge control bits, power-management capability/status/control bits, PCIe device error enables/status, link capability/control/status, slot capability/control, and the beginning of slot status.
- Several groups represent status or log registers rather than ordinary writable configuration fields. Consumers must rely on register semantics outside this chunk to know whether fields are read-only, write-one-to-clear, sticky, or sequence-sensitive.

## Dependencies

- This file depends only on the C preprocessor in this slice; it has no local include statements or type dependencies in the requested range.
- Address-level access depends on the matching generated NBIO 7.7.0 offset/base definitions, expected elsewhere under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/`.
- Driver use depends on AMDGPU register helper macros and code that paste register/field tokens into `__SHIFT` and `_MASK` names.
- Semantic correctness depends on the ASIC register database or generator that produced `nbio_7_7_0_sh_mask.h`. This chunk exposes names and bit positions, but not field access permissions or reset values.
- The visible `// addressBlock: nbio_pcie1_bifplr5_cfgdecp` marker is a generated boundary cue. The `BIFPLR5_0` macros after it are a different address block from the preceding `BIFPLR4_1` macros.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong shift or mask can compile cleanly while selecting the wrong PCIe field.
- The file is highly repetitive. Lane-indexed groups for lanes 0-15 and repeated status/mask/severity register shapes are vulnerable to generator or copy-propagation mistakes that are hard to detect by type checking.
- Several field names include repeated words because the register name and field name both contain terms like `MASK`, `STATUS`, or `SEVERITY`, for example `BIFPLR4_1_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. Consumers should treat these as generated API names rather than simplify them manually.
- Status, mask, severity, clear, and log registers use similar field names with different hardware semantics. Mixing AER status with mask/severity fields, or RP PIO status with mask/severity/sys-error/exception fields, could hide errors or misclassify faults.
- Link, lane equalization, and margining fields often encode multi-bit presets, coefficients, lane numbers, or timing values. Incorrect packing could degrade link training or cause false link-status interpretation.
- Some masks cover high bits such as `0xFFF00000L`, `0xFF000000L`, or full-word fields. Consumers must preserve unrelated and reserved bits unless the hardware programming sequence explicitly owns the whole register.
- The chunk crosses from `BIFPLR4_1` into `BIFPLR5_0`. Any automated grouping, documentation merge, or token search should avoid treating these as one continuous register instance.

## Unresolved Cross-Chunk References

- Lines before 97060 contain the start of `BIFPLR4_1_SSID_CAP`; this chunk begins with only `SUBSYSTEM_ID__SHIFT` and the visible subsystem masks, so the earlier field shift definitions are outside this report.
- Lines after 99479 contain the rest of `BIFPLR5_0_SLOT_STATUS`, including additional slot status masks after `MRL_SENSOR_CHANGED_MASK`.
- Register offsets, base addresses, reset values, and access permissions are outside this chunk. They must be resolved from companion generated headers and hardware documentation.
- Consumer code paths are outside this generated header, so this chunk alone cannot identify which fields are actively used by Linux AMDGPU, which are reserved for firmware tables, or which are only exposed for completeness.
- Field semantics are inferred from generated names. Authoritative behavior for write-one-to-clear, read-only, sticky error logs, interrupt enable bits, and side-effecting controls remains a cross-chunk or external-documentation dependency.


### chunk_ee2293a0ca16_0042 lines 99480-101890

# Chunk Research: chunk_ee2293a0ca16_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 99480-101890

## Scope

This chunk is a generated NBIO 7.7.0 shift/mask header slice for AMDGPU PCIe/NBIO registers. It contains only C preprocessor constants: paired `__SHIFT` and `_MASK` macros grouped under register-name comments. There are no functions, structs, enums, executable statements, or include-guard transitions in this range.

The range starts inside `BIFPLR5_0_SLOT_STATUS`, after that register's shift macros and first three mask macros, then runs through many complete `BIFPLR5_0_*` PCIe capability and port-register groups. It switches at line 101673 to `addressBlock: nbio_pcie1_bifp0_pciedir_p` and ends inside `BIFP0_1_PCIEP_ERROR_INJECT_TRANSACTION`, before that register's remaining shifts and all masks. The range contains 2,160 `#define` directives and 249 comment lines.

## APIs And Data Defined

- The public API surface is generated macro constants named like `BIFPLR5_0_<REGISTER>__<FIELD>__SHIFT`, `BIFPLR5_0_<REGISTER>__<FIELD>_MASK`, `BIFP0_1_<REGISTER>__<FIELD>__SHIFT`, and `BIFP0_1_<REGISTER>__<FIELD>_MASK`.
- These macros provide bit positions and masks for register addresses defined separately in `nbio_7_7_0_offset.h`. Consumers normally combine an offset macro such as a `regBIFPLR5_0_*` or `regBIFP0_1_*` address with these field macros through AMDGPU register helpers.
- Most masks are 32-bit hexadecimal constants with an `L` suffix. PCIe config-space capability/status fields often use 16-bit masks such as `0xFFFFL`; link, error, ESM, margining, and port-direct controls use wider 32-bit fields.
- The chunk exposes bit layout only. It does not define reset values, access permissions, legal enumerations, side effects, polling requirements, or required programming order.

Major visible register families:

- Root-port and PCIe capability registers for `BIFPLR5_0`: root control/cap/status, device capability/control/status 2, link capability/control/status 2, slot capability/control/status 2, MSI/MSI-X-related capability data, SSID, MSI map, vendor-specific capability headers, virtual-channel capability/resource controls, device serial number, AER capability/status/masks/severity/header logs, root error command/status/source ID, TLP prefix logs, and secondary PCIe enhanced capability fields.
- PCIe lane and access-control features: `PCIE_LINK_CNTL3`, lane error status, lane 0-15 equalization control, ACS capability/control, multicast capability/control/address/receive/block/overlay registers, and L1 PM substate capability/control registers.
- DPC and RP PIO error handling: DPC enhanced capability/header/capability/control/status/source-ID fields, RP PIO status/mask/severity/system-error/exception fields, RP PIO header logs, and RP PIO prefix logs.
- ESM, data-link feature, and high-speed PHY capability data: ESM capability list, ESM headers/status/control, large `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7` field sets, data-link feature capability/status, 16 GT capability/control/status, parity mismatch status, and lane 0-15 16 GT equalization controls.
- Lane margining: margining capability/status and lane 0-15 margining control/status fields for commands, payloads, timing/voltage selectors, sample reporting, error counts, and margining status.
- CCIX and ESM high-speed controls: CCIX capability list/header/capability, required and optional ESM capability/status/control, lane 0-15 ESM equalization controls for 20 GT/s and 25 GT/s, CCIX transition capability/control, and 32 GT link capability/control/status.
- Start of the `BIFP0_1` port-direct block: reserved/scratch registers, port control, TX requester ID, physical lane status, error control, RX control, RX expected sequence number, RX vendor-specific data/status, RX control 3, RX allocated credits for P/NP/CPL traffic classes, physical-layer error injection, and the first transaction-layer error injection shifts.

## Control Flow

There is no runtime control flow in this chunk. The consuming flow is compile-time macro expansion:

1. NBIO 7.7.0 code includes the paired offset header and this shift/mask header.
2. Driver code chooses an address macro for a NBIO/PCIe register.
3. Register helper macros or inline helpers use this chunk's `__SHIFT` and `_MASK` constants to pack write values, extract read fields, or perform read-modify-write updates.
4. The resulting MMIO/SMN or PCIe-config operation observes or mutates hardware state for root-port capabilities, link training, power management, error reporting/containment, ESM, margining, CCIX, TX/RX datapath behavior, and error injection.

Wrong constants here affect behavior indirectly. A bad shift moves a value into the wrong bit position, a bad mask can clear or preserve unrelated bits, and a wrong prefix can break token-pasted register accessors or silently target a similarly named field in a different port/block.

## State And Data Effects

- This header does not mutate software state by itself.
- The constants describe mutable hardware state for PCIe root-port configuration, hotplug/slot status, MSI routing data, AER/DPC/RP PIO error handling, virtual-channel and multicast controls, L1 substates, ESM capabilities, 16/20/25/32 GT link behavior, margining, CCIX transition handling, BIFP0_1 TX/RX datapath controls, credits, and error injection.
- Capability and status groups such as `*_CAP`, `*_STATUS`, `*_HDR_LOG*`, `*_PREFIX_LOG*`, `*_PARITY_MISMATCH_STATUS*`, `*_LANE_ERROR_STATUS`, and `*_CREDITS_ALLOCATED_*` are likely read/observe paths, though sticky or write-clear semantics are not represented here.
- Control groups such as `*_CNTL`, `*_CTRL`, `*_MASK`, `*_SEVERITY`, `*_SYSERROR`, `*_EXCEPTION`, `*_LINK_CNTL*`, `*_MARGINING_LANE_CNTL`, `*_ESM_CNTL`, `*_PCIEP_PORT_CNTL`, `*_PCIE_RX_CNTL*`, and `*_ERROR_INJECT_*` are likely write/update paths that can affect live link behavior.
- Repeated lane-indexed groups encode per-lane state for lanes 0-15. The macros do not enforce active link width, lane reversal, consistency across lanes, or sequencing between capability reads and control writes.
- Several fields gate sensitive behavior: SERR/PME/root error interrupt enablement, completion timeouts, atomic operations, ARI forwarding, LTR, OBFF, AER masks/severity, DPC trigger/interrupt controls, RP PIO exception handling, L1.1/L1.2 enables, equalization presets, margining commands, CCIX optimized TLP format, RX ignore/error handling, poisoned-TLP policy, DPC private triggers, and physical/transaction-layer error injection.

## Dependencies

- Direct include usage in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h`.
- The paired address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk's field macros are not independently useful without those register offsets and base-index definitions.
- Runtime semantics depend on AMDGPU NBIO register access helpers, PCIe/NBIO initialization and interrupt code, and hardware programming sequences outside this generated header.
- Related generated NBIO variants such as `nbio_7_2_0_sh_mask.h` define similar PCIe capability, DPC, ESM, margining, CCIX, and BIFP port-direct families, but field availability and prefixes differ by ASIC revision and port.
- Semantic validation depends on the hardware register database or generator that produced this file. The chunk alone cannot prove access type, reset values, reserved-bit policy, legal field values, self-clearing behavior, or write-one-to-clear behavior.

## Risks And Invariants

- Numeric fidelity is the primary invariant. These constants are hardware ABI data; one-bit drift in a shift or mask can silently corrupt PCIe/NBIO programming.
- Field pairs should normally have matching `__SHIFT` and `_MASK` macros with identical register and field prefixes. This chunk intentionally has incomplete pairs at both boundaries because it starts and ends inside register groups.
- Prefixes encode topology. Confusing `BIFPLR5_0` with another root-port prefix, or confusing `BIFP0_1` with another port-direct block, can compile while programming the wrong hardware block.
- Repeated lane groups must stay mechanically consistent across lane numbers and speed families. Copy/paste errors in lane 0-15 equalization or margining fields are high risk because many names differ only by lane index.
- Status and control fields share the same macro style. Callers need external documentation to know whether a bit is read-only, read/write, write-one-to-clear, sticky, self-clearing, or reserved.
- Error-path fields are safety-sensitive. AER masks/severity, root error reporting, DPC control/status/source ID, RP PIO masks/severity/syserror/exception, RX ignore controls, poisoned-TLP policy, and error injection registers can change fault containment and interrupt behavior.
- Link bring-up and signal-integrity fields are stability-sensitive. L1 substates, ESM, 16/20/25/32 GT equalization, lane margining, CCIX transition controls, RX/TX requester IDs, credits, and physical/transaction-layer injection fields should only be used in the sequence expected by the hardware.
- The file is generated and oversized. Manual edits are brittle and may desynchronize this shift/mask header from the paired offset/default headers, sibling NBIO revisions, or silicon source data.

## Unresolved Cross-Chunk References

- Lines before 99480 contain the start of `BIFPLR5_0_SLOT_STATUS`, including its register comment, all shift macros, and the first masks for `ATTN_BUTTON_PRESSED`, `PWR_FAULT_DETECTED`, and `MRL_SENSOR_CHANGED`. This chunk starts at `PRESENCE_DETECT_CHANGED_MASK`.
- Lines after 101890 contain the remaining `BIFP0_1_PCIEP_ERROR_INJECT_TRANSACTION` shifts for `ERROR_INJECT_TL_COMPLETER_ABORT` and `ERROR_INJECT_TL_COMPLETION_TIMEOUT`, all masks for that register, then subsequent BIFP0_1 registers such as `PCIEP_NAK_COUNTER` and `PCIE_LC_CNTL`.
- Register offsets, base indices, and any default/reset values are outside this chunk, primarily in `nbio_7_7_0_offset.h` and any related generated default headers.
- Runtime programming sequences for root-port setup, AER/DPC/RP PIO handling, MSI routing, VC/multicast setup, L1 PM substates, ESM/CCIX, link equalization, margining, RX/TX datapath controls, credits, and error injection are implemented outside this generated header.
- Access permissions, sticky/write-clear behavior, legal enumerations, reset values, and reserved-bit requirements are not visible in this chunk.


### chunk_83a83223358f_0043 lines 101891-104197

# Chunk Research: chunk_83a83223358f_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 101891-104197

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 register bitfield header. It contains C preprocessor `#define` constants for PCIe/NBIO BIF port field shifts and masks, first finishing part of the `BIFP0_1` address block and then starting the `nbio_pcie1_bifp1_pciedir_p` address block.

The range is data-only header content. It defines no functions, structs, enums, inline helpers, executable statements, or include guards. The first visible lines are the tail of `BIFP0_1_PCIEP_ERROR_INJECT_TRANSACTION`, and the final visible line stops one mask before the end of `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5`.

## APIs And Data Defined

- The public API surface is generated bitfield macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range contains 2,189 visible `#define` lines: 1,091 shift macros and 1,098 mask macros across 116 visible register names.
- `SHIFT` values are bit positions, generally expressed as small hexadecimal constants such as `0x0`, `0x10`, or `0x1f`.
- `MASK` values are 32-bit bit ranges with an `L` suffix, such as `0x00000003L`, `0xFFFF0000L`, and `0x80000000L`.
- The `BIFP0_1` portion covers PCIe link-control, equalization, power-management, transmit, flow-control, strap, error-injection, NAK, and credit-related fields.
- The `BIFP1_1` portion begins after the `// addressBlock: nbio_pcie1_bifp1_pciedir_p` marker and covers the same style of PCIe/NBIO fields for another BIF port, including port control, requester ID, lane status, error control, RX controls, RX credit allocation, error injection, link-control, strap, and L1 PM substate fields.

Major visible register families include:

- Error and status controls: `PCIEP_ERROR_INJECT_TRANSACTION`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIE_ERR_CNTL`, `PCIEP_NAK_COUNTER`, `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, and `PCIE_TX_CREDITS_STATUS`.
- Link control and training: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_SPEED_CNTL2`, `PCIE_LC_BW_CHANGE_CNTL`, and `PCIE_LC_STATE0` through `PCIE_LC_STATE5`.
- Link equalization and recovery: `PCIE_LC_CNTL3` through `PCIE_LC_CNTL12`, `PCIE_LC_FORCE_COEFF*`, `PCIE_LC_FORCE_EQ_REQ_COEFF*`, `PCIE_LC_BEST_EQ_SETTINGS`, and `PCIE_LC_LINK_MANAGEMENT_MASK`.
- Power-management and straps: `PCIE_LC_L1_PM_SUBSTATE*`, `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, `PCIEP_STRAP_LC2`, and `PCIEP_BCH_ECC_CNTL` for the `BIFP0_1` block.
- TX/RX flow control and credits: `PCIE_TX_ACK_LATENCY_LIMIT`, `PCIE_TX_CREDITS_*`, `PCIE_FC_*`, `PCIE_RX_CNTL`, `PCIE_RX_CNTL3`, and `PCIE_RX_CREDITS_ALLOCATED_*`.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by C code that reads, writes, or updates NBIO/PCIe MMIO registers.

Typical consuming flow is:

1. NBIO code includes `nbio_7_7_0_sh_mask.h` together with matching offset/base headers.
2. Register access helpers select a register offset from the matching offset header.
3. Field helpers combine the visible `SHIFT` and `MASK` macros to extract, set, clear, or update individual bitfields.
4. The resulting value is written to hardware, or a read value is decoded back into field state.

This chunk can affect runtime behavior only indirectly. A wrong field shift or mask would make consumers program or decode the wrong hardware bits, which can alter PCIe link training, speed changes, equalization, L1 substates, credit accounting, RX/TX error behavior, and link-management events.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for NBIO PCIe BIF ports.
- Field families indicate state for PCIe link speed and width, LTSSM history, NAK and replay counters, advertised and allocated flow-control credits, RX/TX error handling, equalization presets and coefficients, SRIS/retimer handling, L1 PM substate timing, straps, and link-management interrupt masks.
- `BIFP0_1` and `BIFP1_1` macros are separate names with largely repeated field layouts. Consumers must use the prefix that matches the port/register offset being accessed.
- Some visible fields are control bits that may initiate actions when written, for example reset, reconfiguration, speed-change, recovery, loopback/equalization, clear-counter, or event-mask fields. The side effects are in hardware and in caller code, not in this header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes this header in this source tree.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, is required to map these field definitions to concrete register addresses.
- Register access depends on AMDGPU NBIO/MMIO helper code outside this chunk, typically using read/modify/write helpers that apply masks and shifts.
- Correct interpretation also depends on the NBIO 7.7.0 ASIC register specification or generator that produced this header.
- Adjacent generated NBIO headers for other ASIC versions may have similar names and layouts, but these constants are specific to `nbio_7_7_0`.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. Editing a numeric shift or mask can silently corrupt PCIe/NBIO hardware programming.
- `SHIFT` and `MASK` macros for each field must remain paired. A shift that does not match its mask width or low bit would break extraction and update helpers.
- Token-pasting and register-list consumers require exact macro names. Renaming a field or changing `BIFP0_1`/`BIFP1_1` prefixes can break compilation or redirect access to the wrong symbolic field.
- Repeated `BIFP0_1` and `BIFP1_1` register layouts are intentional. A duplicate-field detector must distinguish repeated per-port definitions from accidental duplicate macros.
- Several registers contain action or override bits for link reset, link speed change, equalization, recovery, L1 powerdown, and error injection. Misprogramming these fields can cause link instability or device-visible PCIe errors.
- Full-width masks such as `0xFFFFFFFFL` in L1 PM substate address fields must be preserved as unsigned-style bit masks; signed interpretation or width truncation would be risky on nonstandard tooling.
- This chunk is not a standalone syntactic unit of the generated header because it starts and ends in the middle of register macro groups.

## Unresolved Cross-Chunk References

- Lines before 101891 contain the beginning of `BIFP0_1_PCIEP_ERROR_INJECT_TRANSACTION`, including earlier transaction-error shift fields and the preceding physical-error injection register.
- Line 104198, just outside this range, contains `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5__LC_IGNORE_ALL_RX_ELEC_IDLE_IN_L1SS_MASK`, completing the field whose shift is visible at line 104194.
- Lines after 104197 continue with `BIFP1_1_PCIEP_BCH_ECC_CNTL`, `BIFP1_1_PCIE_LC_CNTL8`, and later `BIFP1_1` link-control/equalization fields, so the `BIFP1_1` address block is incomplete here.
- The matching register offsets and base indexes are outside this chunk in `nbio_7_7_0_offset.h`; absolute MMIO addresses cannot be resolved from this range alone.
- The runtime code paths that decide when to apply these masks, including ASIC initialization, PCIe link management, error handling, and power-management policy, are outside this generated header.


### chunk_82f96b011c06_0044 lines 104198-106520

# Chunk Research: chunk_82f96b011c06_0044

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 104198-106520

## Scope

This chunk is a generated-style C preprocessor register field header for AMD NBIO 7.7.0 PCIe/BIF blocks. It contains `#define` constants for bit shifts and masks, not executable functions. The slice starts inside `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5`, covers the remainder of the `BIFP1_1` PCIe link/transaction/flow-control mask block, covers the full visible `addressBlock: nbio_pcie1_bifp2_pciedir_p`, and starts `addressBlock: nbio_pcie1_bifp3_pciedir_p` through the first part of `BIFP3_1_PCIE_LC_CNTL`.

The chunk contains 2,184 `#define` entries: 1,094 `__SHIFT` constants and 1,090 `_MASK` constants. The count is intentionally uneven because the chunk begins and ends in the middle of register groups.

## APIs And Data Surface

The public surface is macro-only. Consumers include this header to access register field definitions by symbolic names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These definitions are intended to be paired with register address definitions from adjacent ASIC register headers and with AMDGPU register helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `FIELD_GET`, or equivalent bitfield manipulation code. This file does not define register addresses, read/write functions, enum values, structs, inline functions, or callable APIs.

Major visible register families:

- `BIFP1_1_*`: tail of link-control, equalization, save/restore, speed control, TX, and flow-control credit masks.
- `BIFP2_1_*`: full visible port block for `nbio_pcie1_bifp2_pciedir_p`, including port control, requester ID, lane status, error handling, RX/TX credits, physical/transaction error injection, link training/control, link width, speed, L1 substates, straps, equalization, and flow-control masks.
- `BIFP3_1_*`: beginning of `nbio_pcie1_bifp3_pciedir_p`, including reserved/scratch, port control, requester ID, lane status, error/RX control, RX credits, error injection, NAK counters, and the start of link-control masks.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

- Register comment marker.
- One or more `__SHIFT` macros for fields in that register.
- Matching `_MASK` macros for the same fields.
- Next register marker.

Semantic control flow exists only in downstream code that reads or writes the hardware registers. The names expose hardware state-machine concepts such as LTSSM/link-control state, speed negotiation, electrical idle, ASPM/L1 substates, equalization, timeout handling, hot reset, replay/ACK behavior, and error-injection paths.

## State Modeled By The Chunk

The macros describe bit layout for PCIe/NBIO hardware state. Important state categories visible in this chunk:

- Link controller state and policy: `PCIE_LC_CNTL`, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, `PCIE_LC_TRAINING_CNTL`, and `PCIE_LC_STATE0` through `PCIE_LC_STATE5` expose link reset, L0s/L1/L23 entry and exit behavior, recovery, illegal-state handling, timeout reporting, link disable, hot reset, training, and previous/current LTSSM state snapshots.
- Link width and speed negotiation: `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_SPEED_CNTL2`, `PCIE_LC_BW_CHANGE_CNTL`, and `PCIE_LC_LINK_MANAGEMENT_MASK` define fields for negotiated width, dynamic lane power, upconfigure/reconfigure, target speed override, Gen2/Gen3/Gen4/Gen5 support, speed-change attempts, bandwidth-change interrupt masking, and partner capability updates.
- Equalization and signal tuning: `PCIE_LC_FORCE_COEFF`, `PCIE_LC_FORCE_COEFF2`, `PCIE_LC_FORCE_COEFF3`, `PCIE_LC_FORCE_EQ_REQ_COEFF*`, `PCIE_LC_BEST_EQ_SETTINGS`, and `PCIE_LC_CNTL8/10/11/12` cover forced pre/cursor/post cursor coefficients, requested coefficients, FOM timing, presets, ESM timer factors, loopback equalization, 16/32 GT settings, and evaluation behavior.
- Power management: `PCIE_LC_L1_PM_SUBSTATE*`, `PCIE_LC_CNTL9`, `PCIE_LC_CNTL10`, and multiple `PCIEP_STRAP_*` fields cover ASPM L1.1/L1.2 overrides, CLKREQ/refclk handling, L1/L23 powerdown behavior, T_POWER_ON values, LTR thresholds, receiver electrical-idle handling, and strap-level defaults.
- Error behavior and injection: `PCIE_ERR_CNTL`, `PCIE_RX_CNTL`, `PCIE_RX_CNTL3`, `PCIEP_ERROR_INJECT_PHYSICAL`, and `PCIEP_ERROR_INJECT_TRANSACTION` define reporting masks, generated error bits, ignored UR/error classes, DPC/private trigger controls, poisoned TLP behavior, and injection controls for physical/link and transaction-layer faults.
- Transaction and flow control: TX/RX credit, ACK/replay, requester ID, NAK counters, FC P/NP/CPL and VC1 fields define advertised/init/status credits, outstanding request limits, replay timer/rollover behavior, ACK latency limits, expected RX sequence number, vendor-specific data/status, and per-class flow-control counters.
- Port straps and fixed attributes: `PCIEP_PORT_CNTL`, `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, and `PCIEP_STRAP_LC2` define port request enablement, hotplug/PME/power-fault behavior, completion payload limits, lane reversal, compliance controls, E2E prefix, OBFF, LTR, CCIX, ESM support, and lane negotiation defaults.

## Dependencies

This chunk depends on external context for meaning and safe use:

- Register address/offset headers provide the actual MMIO register identifiers. This `_sh_mask.h` file only gives field positions and masks.
- Downstream AMDGPU/NBIO/PCIe code must use the corresponding `BIFP1_1`, `BIFP2_1`, or `BIFP3_1` register address with the matching field macros. The prefixes are part of the binding; cross-port substitution would target the wrong hardware block.
- The hardware specification defines reset values, read/write permissions, write-one-to-clear behavior, side effects, and legal values. None of that policy is encoded in the masks.
- Multi-bit fields require shifting and masking together. `_MASK` values are already positioned in the final register word, while `__SHIFT` values are raw bit offsets.

## Risks

- Boundary incompleteness: line 104198 is only the final mask for `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5`; the matching shifts and previous masks are outside this chunk. Lines 106483-106520 include only part of `BIFP3_1_PCIE_LC_CNTL`; remaining masks are outside this chunk.
- Generated-header fragility: changing macro names, prefixes, masks, or shifts can silently break many downstream register accesses because preprocessor constants have no type checking.
- Port prefix confusion: many `BIFP1_1`, `BIFP2_1`, and `BIFP3_1` blocks are structurally duplicated. A copy/paste error between ports can compile while manipulating a different PCIe block.
- Field width mistakes: several fields are multi-bit values, including link width, data rate, timers, coefficients, credit counts, and requester IDs. Callers must mask and shift correctly and must not treat all fields as booleans.
- Side-effect risk: fields named reset, force, clear, inject, override, disable, mask, and trigger likely alter live PCIe link behavior or error reporting when written. The header does not distinguish status-only, control, sticky, or write-one semantics.
- Naming ambiguity: registers such as `PCIE_LC_LINK_MANAGEMENT_MASK` contain fields whose names already end in `_MASK`, producing macro names with `_MASK_MASK`. That is expected here but easy for tooling or manual parsing to mishandle.
- Signedness/width assumptions: constants use `L` suffixes and include high-bit values such as `0x80000000L`. Consumers should use unsigned 32-bit arithmetic where appropriate to avoid sign-extension issues on unusual compilation models.

## Unresolved Cross-Chunk References

- The beginning of `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5` is immediately before this chunk at lines 104190-104197. This chunk only includes `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5__LC_IGNORE_ALL_RX_ELEC_IDLE_IN_L1SS_MASK`.
- Earlier `BIFP1_1` register groups for port control, RX control, core LC control, straps, and L1 substate definitions are outside this chunk. The visible `BIFP1_1` tail should be merged with prior chunks for a complete BIFP1 view.
- The `BIFP3_1_PCIE_LC_CNTL` register continues after line 106520 with masks for `LC_DELAY_L0S_EXIT`, `LC_DELAY_L1_EXIT`, `LC_EXTEND_WAIT_FOR_EL_IDLE`, `LC_ESCAPE_L1L23_EN`, and `LC_GATE_RCVR_IDLE`; subsequent `BIFP3_1` link training and later blocks are outside this chunk.
- Any report needing actual register offsets, reset defaults, access permissions, or call sites must consult neighboring headers and source files; those are not present in this chunk.


### chunk_c298f3432bfa_0045 lines 106521-108828

# Chunk Research: chunk_c298f3432bfa_0045

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 106521-108828

## Scope

This chunk is a generated-style C preprocessor segment from the AMD NBIO 7.7.0 register shift/mask header. It contains only register field macros and register-name comments; there are no functions, structs, enums, variables, or executable C statements.

The range starts in the middle of `BIFP3_1_PCIE_LC_CNTL`, with only the final mask definitions for delay, electrical-idle wait, L1/L23 escape, and receiver-idle gating visible. It then completes many `BIFP3_1` PCIe link-control, strap, TX, and flow-control groups, enters the `nbio_pcie1_bifp4_pciedir_p` address block, and continues through the beginning of `BIFP4_1_PCIE_LC_CNTL9`. The range ends before the remaining `BIFP4_1_PCIE_LC_CNTL9` shifts and all of its masks.

## APIs And Macro Surface

The exported interface is a large set of C preprocessor constants:

`<register>__<field>__SHIFT`
`<register>__<field>_MASK`

Within this slice there are 2,189 `#define` entries. The macros provide bit positions and bit masks for 32-bit PCIe/NBIO registers. Consumers normally combine these definitions with register address macros from companion ASIC register headers and AMDGPU register read/modify/write helpers.

Major `BIFP3_1` groups in this chunk include:

- Link control and training: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_SPEED_CNTL2`, and `PCIE_LC_STATE0` through `PCIE_LC_STATE5`.
- Link policy and power management: `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, `PCIE_LC_BW_CHANGE_CNTL`, `PCIE_LC_LINK_MANAGEMENT_MASK`, `PCIE_LC_L1_PM_SUBSTATE` through `PCIE_LC_L1_PM_SUBSTATE5`, and `PCIE_LC_SAVE_RESTORE_1/2`.
- Equalization and coefficients: `PCIE_LC_FORCE_COEFF`, `PCIE_LC_FORCE_EQ_REQ_COEFF`, `PCIE_LC_FORCE_COEFF2/3`, `PCIE_LC_FORCE_EQ_REQ_COEFF2/3`, `PCIE_LC_BEST_EQ_SETTINGS`, `PCIE_LC_CNTL8`, and `PCIE_LC_CNTL9`.
- Strap and ECC controls: `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, `PCIEP_STRAP_LC2`, and `PCIEP_BCH_ECC_CNTL`.
- TX and flow-control accounting: `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, `PCIE_TX_ACK_LATENCY_LIMIT`, `PCIE_TX_CREDITS_*`, `PCIE_TX_VENDOR_SPECIFIC`, `PCIE_TX_NOP_DLLP`, `PCIE_TX_REQUEST_NUM_CNTL`, `PCIE_TX_CREDITS_STATUS`, and `PCIE_FC_*` including VC1 variants.

Major `BIFP4_1` groups visible in this chunk include:

- Address-block entry and basic port registers: `PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`, `PCIE_TX_REQUESTER_ID`, and `PCIE_P_PORT_LANE_STATUS`.
- Error, RX, and credit controls: `PCIE_ERR_CNTL`, `PCIE_RX_CNTL`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_VENDOR_SPECIFIC`, `PCIE_RX_CNTL3`, `PCIE_RX_CREDITS_ALLOCATED_*`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`, and `PCIEP_NAK_COUNTER`.
- Link-control groups matching the `BIFP3_1` layout: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_STATE0` through `PCIE_LC_STATE5`, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL8`, `PCIE_LC_LINK_MANAGEMENT_MASK`, strap/L1SS/ECC groups, and the partial `PCIE_LC_CNTL9` group at the chunk boundary.

## Control Flow Encoded By Fields

There is no software control flow in this header range. The field names do, however, encode hardware state-machine and driver sequencing concepts:

- PCIe link training and LTSSM behavior is represented by training control fields, current/previous LC state history, compliance receive flags, hot-reset exit, recovery timeouts, speed-change controls, and data-rate advertisement/override fields.
- Link width and speed renegotiation are controlled through reconfiguration, upconfiguration, dynamic-lane power state, target link speed override, advertised data rate, link partner capability, and bandwidth-change fields.
- L0s, L1, L1.1, L1.2, L23, CLKREQ, refclk, and power-gating transitions are represented by many inactivity timers, abort timers, block/defer flags, refclk request rules, L1 substate overrides, and power-on timing fields.
- Equalization flow is exposed through forced coefficient fields, requested coefficient fields, best-EQ settings, figure-of-merit timing, loopback equalization controls, ESM controls, and retrain/evaluation event masks.
- Event/interrupt style handling appears in `PCIE_LC_LINK_MANAGEMENT_MASK`, where each bit masks an event such as speed updates, width updates, equalization requests, ESM requests, save/restore changes, and link-partner capability requirements.
- TX/RX flow-control state is captured through advertised/init/allocated credits, replay counters, NAK counters, expected sequence numbers, ACK latency limits, and completion timeout controls.
- Error-injection groups provide explicit physical-layer and transaction-layer fault injection fields for validation or hardware diagnostics, not ordinary runtime link management.

## State Represented

The chunk models per-port PCIe/NBIO register state for the `BIFP3_1` and `BIFP4_1` instances:

- Link state: current and previous LTSSM states, training mode, data rate, advertised/partner-supported generations through Gen5, link width, lane power state, and upconfigure capability.
- Power-management state: ASPM, PCI-PM, L1 substate overrides, CLKREQ behavior, refclk gating, common-mode restore timing, LTR thresholds, FCH target addresses, and L1.2 power-on delay controls.
- Equalization state: forced cursor/pre-cursor/post-cursor coefficients for multiple rates, other-end FS/LF values, acceptable presets, loopback equalization status, and related ESM timing.
- Error and recovery state: error-reporting masks, malformed/unsupported/completion error ignores, ECRC and prefix error ignores, receiver error controls, physical/transaction error injection, BCH ECC threshold/status, and NAK/replay counters.
- Credit and packet accounting: posted, non-posted, and completion credit fields for TX advertisement/initialization and RX allocation, plus VC1 flow-control mirrors in the `BIFP3_1` tail.
- Strap state: hardware strap-derived lane reversal, compliance behavior, receiver-detect bypass, E2E prefix, OBFF, LTR, CCIX-related support, ESM capabilities, and auto speed-negotiation disables.

## Dependencies

Visible direct dependencies are limited to the C preprocessor. These macros depend on broader generated register-header conventions:

- Matching register address/offset definitions for the same `BIFP3_1_*` and `BIFP4_1_*` register names, likely in a companion NBIO offset/header file.
- AMDGPU/NBIO register access helpers that use `__SHIFT` and `_MASK` macros to extract fields or compose read/modify/write values.
- Hardware documentation or generated register databases that define legal values for multi-bit fields such as link widths, power states, data rates, timers, coefficient encodings, and error-injection modes.
- Neighboring chunks of this same oversized header for incomplete register groups at the beginning and end of this range.

## Risks And Sharp Edges

- The chunk boundaries split register groups. `BIFP3_1_PCIE_LC_CNTL` is already in progress at line 106521, and `BIFP4_1_PCIE_LC_CNTL9` is incomplete at line 108828. A merge step must not treat either boundary group as fully researched from this chunk alone.
- The header mechanically exposes low-level control bits, including reset, forced coefficient, error injection, clock-gating override, power-gating, and link retrain controls. Incorrect read/modify/write usage can disturb the PCIe link or mask hardware faults.
- Several multi-bit fields occupy high bits, including masks such as `0xE0000000L`, `0xF0000000L`, `0xC0000000L`, and `0xFFFFFFFFL`. Consumers should use unsigned-width-safe register types when shifting or composing values.
- Repeated `BIFP3_1` and `BIFP4_1` register layouts are very similar but not interchangeable. Copying a macro between instances or address blocks can silently target the wrong port.
- Event mask names sometimes end with `_MASK_MASK` because the field itself is named `..._MASK` inside the `PCIE_LC_LINK_MANAGEMENT_MASK` register. This is expected generated naming but easy to confuse with the normal suffix convention.
- Strap fields and status fields are read-mostly or hardware-derived by naming. Driver code should avoid treating every exposed mask as a safe writable policy knob.
- Error-injection fields are present in the `BIFP4_1` portion. Any diagnostic code using them needs strict gating so these macros are not used in ordinary initialization or recovery paths.

## Unresolved Cross-Chunk References

- Lines before 106521 are required for the beginning of `BIFP3_1_PCIE_LC_CNTL`, including the register comment, all `__SHIFT` definitions, and the first mask definitions through `LC_DELAY_COUNT_MASK`.
- Lines after 108828 are required to complete `BIFP4_1_PCIE_LC_CNTL9`; this chunk includes only the first 20 shift macros for that register and none of its mask definitions.
- The final per-file report must reconcile this chunk with adjacent chunks to describe the whole `BIFP3_1` block, the whole `BIFP4_1` block, and the larger repeated BIFP instance pattern across the generated header.
- This chunk alone cannot identify active call sites or runtime semantics. Usage must be checked in AMDGPU/NBIO driver sources and in paired register-offset headers outside this line range.


### chunk_c6f4a471c21b_0046 lines 108829-111162

# Chunk Research: chunk_c6f4a471c21b_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 108829-111162

## Scope

This chunk is a generated C preprocessor register-field map for AMD NBIO 7.7.0 PCIe/NBIO registers. It contains only `#define` constants and register-comment anchors; there are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `BIFP4_1_PCIE_LC_CNTL9` register group and ends inside the `BIF1_PCIE_LC_STATUS1` register group. It spans 2,185 visible `__SHIFT`/`_MASK` macro definitions. The main covered areas are:

- Tail of the `BIFP4_1` PCIe link-control and TX/flow-control groups.
- A full `addressBlock: nbio_pcie1_bifp5_pciedir_p` block for `BIFP5_PCIE*` and `BIFP5_PCIEP*` port/register fields.
- Beginning of `addressBlock: nbio_pcie1_pciedir` for `BIF1_PCIE*` common PCIe fields and link-state/status history.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros describe bit positions and bit masks for 32-bit NBIO/PCIe registers. Consumers combine them with matching register offsets from `nbio_7_7_0_offset.h`, usually through AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `SOC15_REG_OFFSET`.

Important visible register families include:

- `BIFP4_1_PCIE_LC_CNTL9` through `BIFP4_1_PCIE_FC_*`: link-control, 16GT/32GT equalization coefficient forcing, save/restore, speed-change control, TX replay/ACK/credit accounting, and advertised/init flow-control credits for port `BIFP4_1`.
- `BIFP5_PCIEP_*`: port scratch/control, strap fields, error-injection controls, NAK/LTR capture counters, private AER masks/triggers, BCH ECC, hot-plug GPIO/interrupt fields, and performance counter controls.
- `BIFP5_PCIE_RX_*` and `BIFP5_PCIE_TX_*`: RX error-ignore/timeout/poisoning controls, expected sequence number, RX/TX vendor-specific fields, requester IDs, skid control, TX replay, TX ACK latency, TX outstanding request limits, and RX/TX credit fields.
- `BIFP5_PCIE_LC_*`: link controller training, link-width negotiation, N-FTS, speed negotiation, previous-state history, bandwidth-change controls, CDR/lane controls, L1 PM substates, clock gating overrides, equalization coefficient forcing, link management interrupt masks, save/restore, and Gen4/Gen5 speed/equalization controls.
- `BIFP5_PCIE_FC_*`: posted, non-posted, and completion flow-control credit fields for VC0 and VC1.
- `BIF1_PCIE_*`: common `BIF1` scratch/counter/control fields, RX/CI/AER/bus controls, and link-controller previous-state/status fields.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is indirect: driver code includes this header, selects a register offset from `nbio_7_7_0_offset.h`, composes or extracts fields with these masks/shifts, then performs MMIO/PCIE-port reads and writes.

The field names encode hardware control semantics that later code may act on:

- Enable/disable controls such as `*_EN`, `*_DIS`, `*_OVERRIDE_EN`, clock-gating disables, and software/hardware speed-change forcing.
- Link training and power-state sequencing such as `LC_TRAINING_CNTL`, `LC_LINK_WIDTH`, `LC_POWER_STATE`, `LC_L1_*`, `LC_DEASSERT_REFCLKREQ_*`, and `LC_RELEASE_CLKREQ_*`.
- Equalization and speed-change paths such as 8GT/16GT/32GT coefficient forcing, bypass/no-equalization negotiation, transmitter precoding, RXEQ evaluation retries, and failed speed-change counters.
- Error, debug, and test paths such as physical/transaction error injection, replay controls, NAK counters, debug port selection, and AER private masks/triggers.
- Status/history fields such as link-controller previous-state registers, `LC_STATUS1`, credit status/error bits, save/restore done/ack bits, and negotiated/received capability bits.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants define how other code interprets and mutates hardware state.

Hardware state represented by the visible fields includes:

- PCIe link training state, link width, speed negotiation, ASPM/L1 substate behavior, refclk/clkreq behavior, and lane power management.
- PCIe equalization and coefficient state for 8GT, 16GT, and 32GT operation, including forced pre-cursor/cursor/post-cursor values, far-end `FS/LF` requests, and best equalization settings.
- Link-controller save/restore state, including enable, direction, index, data low/high words, fast restore, override, abort, and acknowledge/done status fields.
- RX/TX transaction-layer behavior, including error masking, completion timeout behavior, ordering controls, ATS/PASID-related UR handling, poisoned packet handling, replay behavior, ACK latency, and outstanding request limits.
- Flow-control credit accounting for posted, non-posted, and completion header/data credits, including advertised, initialized, allocated, current, and error status fields.
- Port-level straps, hot-plug/private GPIO interrupt fields, error-injection controls, debug output selection, and performance counter selector fields.

Because these macros target register fields, a bad shift or mask can corrupt unrelated bits in the same hardware register while still compiling cleanly.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h` header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` provides the register offsets and base indices for visible registers, including `regBIFP4_1_PCIE_LC_CNTL9`, `regBIFP5_PCIE_LC_CNTL9`, `regBIFP5_PCIE_LC_SAVE_RESTORE_3`, and `regBIF1_PCIE_LC_STATUS1`.
- No matching `nbio_7_7_0_default.h` file is present beside this generated header in this tree, so reset/default values are not available from a same-version companion default header.
- The macros depend on AMDGPU's token-pasting field helpers. For example, `REG_SET_FIELD(value, BIF1_PCIE_CNTL, RX_RCB_REORDER_EN, x)` expects `BIF1_PCIE_CNTL__RX_RCB_REORDER_EN_MASK` and `BIF1_PCIE_CNTL__RX_RCB_REORDER_EN__SHIFT` to exist with exact names.
- Actual access policy, sequencing, locking, and read-modify-write behavior are outside this chunk in AMDGPU NBIO/PCIe code and lower-level MMIO helpers.

## Risks And Invariants

- The primary invariant is exact fidelity to the hardware register database. One-bit drift in a mask or shift silently changes which hardware field is read or written.
- Complete fields normally appear as a `__SHIFT` and `_MASK` pair under the same register prefix. This chunk intentionally violates local completeness at the start and end because the requested range cuts through register groups.
- Register prefixes are semantically significant. `BIFP4_1`, `BIFP5`, and `BIF1` fields may have similar names but belong to different register blocks and offsets.
- Link-control fields are high risk: clock request/refclk behavior, L1 substates, speed-change forcing, equalization bypass, transmitter precoding, and save/restore controls can affect PCIe link stability or recovery.
- Error-injection fields under `BIFP5_PCIEP_ERROR_INJECT_*` should not be programmed accidentally; they are designed to synthesize physical- or transaction-layer failures.
- RX error-ignore and timeout fields can suppress reporting or change handling of malformed, unsupported, poisoned, PASID/ATS, completion-timeout, or ordering cases.
- Reserved or strap-like fields should be treated conservatively by consumers. Without defaults in this directory, preserving read-modify-write state is safer than writing broad constants.
- The generated `0x...L` suffix style is part of the existing header convention and should be preserved for compatibility with C macro users.

## Unresolved Cross-Chunk References

- Lines before 108829 contain the `//BIFP4_1_PCIE_LC_CNTL9` anchor plus the lower `__SHIFT` definitions for bits 0x0 through 0x14. This chunk starts at `LC_CLKGATE_WAIT_FOR_REFCLKACK__SHIFT`.
- Lines after 111162 contain the remaining `BIF1_PCIE_LC_STATUS1` masks for `LC_OPERATING_LINK_WIDTH` and `LC_DETECTED_LINK_WIDTH`, then subsequent `BIF1_PCIE` register groups.
- Absolute register addresses for all visible field macros are outside this chunk in `nbio_7_7_0_offset.h`.
- The hardware register generator/source database is not present here, so field meanings are inferred from generated names and grouping rather than validated against vendor register documentation.
- The runtime code that decides when to program these fields is outside this generated header; this chunk alone cannot determine safe sequencing for PCIe link training, L1 power management, speed changes, error injection, or save/restore operations.


### chunk_dc0d429cb7b3_0047 lines 111163-113633

# Chunk Research: chunk_dc0d429cb7b3_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 111163-113633

## Scope

This chunk is a generated C preprocessor register-field header slice for NBIO 7.7.0. It contains only `#define` macros for bit shifts and masks plus generated register/address-block comments. There are no functions, structs, enums, includes, branches, loops, or executable statements.

The range starts in the tail of `BIF1_PCIE_LC_STATUS1`, then covers a large BIF1 PCIe/NBIO field-mask section: link control/status, WPR reset enables, RX/TX last-TLP capture, I2C debug access, configuration decode gates, clock request mapping, PHY/link-layer controls, SDP attributes, performance counters, straps, PRBS diagnostics, software reset controls, clock/power management, RX margining, transmit tracking/status, HIP apertures, and SMU-fenced controls. It then transitions into `nbio_iohub_nb_*` address blocks for scratch/fastreg/misc registers, memory and device mapping, VDM controls, crossbar stall controls, SMU/FASTREG MMIO base registers, trap request/response state, and trap comparators. The chunk ends at `TRAP5_ADDRESS_HI` and does not include that register's mask macro.

## APIs And Exports

- The public surface is a set of preprocessor macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers include this header and use these constants to compose, extract, or test bitfields in 32-bit hardware registers.
- `BIF1_PCIE_LC_STATUS2`, `BIF1_PCIE_WPR_CNTL`, `BIF1_PCIE_CFG_CNTL`, `BIF1_PCIE_LC_PM_CNTL*`, and `BIF1_NBIO_CLKREQb_MAP_CNTL*` export link/status, warm/reset protection, hidden config decode, and CLKREQb mapping fields.
- `BIF1_PCIE_P_*`, `BIF1_PCIE_RX_AD`, `BIF1_PCIE_SDP_*`, and `BIF1_PCIE_TX_*` export low-level PCIe PHY/protocol, RX action/drop/UR policy, sideband data path, transmit tracking/status, and TLP snapshot fields.
- `BIF1_PCIE_PERF_*` exports performance counter control fields and 32-bit counter masks for TXCLK1 through TXCLK10 plus LC/CI port selectors.
- `BIF1_PCIE_STRAP_*` exports strap feature enables for function 0, NTB, miscellaneous PCIe capabilities, PI test controls, and I2C debug strap fields.
- `BIF1_PCIE_PRBS_*` exports PRBS test control, status, bit count, user pattern, and per-lane error counter masks.
- `BIF1_SWRST_*` exports software reset command/status/control fields for BIF resets, PCS resets, AXI/PCFG/LNCT/MNTR/HLTR/CPM/PHY/strap-valid reset paths, reset enable classes, training holds, and endpoint reset triggers.
- `BIF1_CPM_*`, `BIF1_LC_CPM_CONTROL_*`, `BIF1_PCIE_PGMST_CNTL`, and `BIF1_PCIE_PGSLV_CNTL` export clock and power management controls, dynamic gating per link/port, LCLK deep-sleep fields, power-gate idleness controls, and power-gate state indicators.
- `BIF1_SMN_APERTURE_ID_*`, `BIF1_SMU_*`, `BIF1_HP_SMU_COMMAND_UPDATE`, and `BIF1_SMU_PCIE_FENCED*` export SMN aperture routing IDs, SMU hot-plug status/commands/interrupt indicators, and SMU-controlled fenced feature gates.
- The `NB_*`, `SW_*`, `CAM_*`, `PCIE_VDM_*`, `STALL_CONTROL_XBARPORT*`, `SMU_BASE_ADDR_*`, `FASTREG*_BASE_ADDR_*`, `TRAP_*`, and `TRAP0` through `TRAP5` families belong to NB miscellaneous config/decoder blocks and expose field masks for northbridge control, memory apertures, software interrupt status, CAM matching, VDM routing, crossbar stall injection, MMIO base setup, and trap match/request/response handling.

## Control Flow

There is no runtime control flow in this chunk. The only structure is generated ordering:

1. Continue a PCIe BIF1 register family already started before line 111163.
2. Emit shift and mask pairs for each register field, usually grouped under a `//REGISTER_NAME` comment.
3. Repeat identical or near-identical groups for multiple counters, lanes, ports, virtual channels, and trap comparators.
4. Switch address blocks with comments such as `// addressBlock: nbio_iohub_nb_fastreg_fastreg_cfgdec` and `// addressBlock: nbio_iohub_nb_misc_misc_cfgdec`.
5. End mid-family after `TRAP5_ADDRESS_HI__Trap5AddrHi__SHIFT`.

Ordering is not executable, but it is useful for generated-header validation and for cross-checking symmetry. Many consumers refer to macros by exact name, while maintainers and generator diff tooling rely on register-family order to detect missing or reordered definitions.

## State And Data Model

The data model is a flat macro table for 32-bit register fields:

- Every `__SHIFT` macro gives the least-significant bit position for a field.
- Every `_MASK` macro gives the corresponding 32-bit mask literal with an `L` suffix.
- Single-bit fields use one-bit masks; multibit fields use contiguous masks such as byte, nibble, 16-bit, 20-bit, or 30-bit ranges.
- Full-register payload/status fields commonly use `0xFFFFFFFFL`, while low-address fields such as `*_ADDR_LO` often start at shift `0x2` with mask `0xFFFFFFFCL` to reflect alignment.

Important state families visible here:

- PCIe link and power state: inactive/turn-on lane status, link width continuation from the previous chunk, CLKREQb maps for ports 0-11, LCLK/TXCLK/REFCLK gating, L1/L1.1/L1.2 power gates, per-port TXCLK gating for ports A-P, RX margining capabilities/settings, presence-detect selectors, and link/traffic idle indicators.
- PCIe protocol policy: RX message/drop/unsupported-request behavior for PME, VDM, ECRC, ACS/DRS, sideband LTAR, poisoned atomics, and message prefix handling; TX attribute override controls for F0 and SWUS traffic; SDP slave/root-complex attribute overrides for RO/SNR/IDO behavior.
- Diagnostics and observability: last RX/TX TLP capture registers, performance event selectors/counters, PRBS enable/status/error counters, transmit tracking address and status, buffer/decoder/misc error status, and line-counter controls.
- Reset state: BIF global/calib/core/register/PHY/sticky/config/SDP-credit resets, per-port config/COR resets, per-PCS resets 0-15, AXI and block reset bits, reset command completion/wait/PERST indicators, write-enable/reset-cause/atomic-enable control mirrors, training hold bits A-K, and endpoint hot/link-down/link-disable reset controls.
- Strap and capability state: F0/NTB PCIe feature straps for MSI, VC, DSN, AER, ACS, BAR, DPA, ATS, page request, PASID, ECRC, CPL abort, multicast, atomic operations, ARI, SR-IOV, MSI map, DLF, 16/32GT, margining, NPEM, clock PM, master 64-bit addressing, compliance, DRS/FRS/RTR, and related queue/timing values.
- NB miscellaneous state: MMIO and DRAM aperture base/limit fields, top-of-memory controls, southbridge and upstream switch location fields, programmable device remaps for PBr0-PBr19 except PBr9 in this chunk, software NMI/SMI/SCI/GIC/SYNCFLOOD status/control, APML NMI status, scratch registers, and revision ID.
- Trap/debug state: CAM control and match target registers, dropped DMA log registers, trap request address/command/attribute/length/VC/security/unit/data-parity fields, request/response data payload windows, response trigger/status fields, and repeated trap comparator definitions for TRAP0 through the beginning of TRAP5.

## Dependencies

- The file depends on the outer include guard, license, and generator context outside this line range. This chunk does not open or close any conditional preprocessor block.
- These macros pair with register offset/name definitions elsewhere in the same ASIC register tree, likely `nbio_7_7_0_offset.h` and adjacent NBIO headers. This chunk gives field positions, not register addresses.
- Runtime meaning depends on AMDGPU code that reads/writes PCIe, NBIO, SMU, reset, power, and trap registers using these field constants.
- The BIF1/NBIO naming convention and repeated generated groups are shared with earlier and later chunks of this oversized header. Cross-chunk continuity is needed to understand the full BIF1 register field surface.

## Risks And Fragility

- This is generated hardware-interface data. A wrong shift or mask can compile cleanly while causing incorrect register programming, broken reset sequencing, misleading status reads, or unsafe power-management behavior.
- The range contains many highly repetitive families: performance counters, PRBS error counters, reset controls, per-port gating, stall-control registers, trap data windows, and trap comparator blocks. Mechanical edits can easily introduce one-off asymmetry.
- Some macro names contain doubled `MASK` tokens because the hardware field itself is named `*_MASK`, for example `BIF1_NBIO_CLKREQb_MAP_CNTL2__PCIE_CLKREQB_0_CNTL_MASK_MASK` and `BIF1_PCIE_PRBS_MISC__PRBS_CHK_ERR_MASK_MASK`. These are awkward but likely intentional generated names; cleanup would break consumers.
- `NB_SPARE2` fields are marked `RW1C` in their names. Treating them like ordinary read/write bits in driver code could accidentally clear latched state.
- Reset-related fields mix command bits, enable bits, write-enable bits, atomic-enable bits, status bits, and wait/complete indicators. Using a mask from a similarly named reset-control family in the wrong register would be hard to catch by type checking because all exports are integer macros.
- Address fields split into low/high registers and often have alignment shifts. Callers must combine them using the matching field definitions rather than assuming full unshifted 64-bit address words.
- Trap and CAM controls expose debug/match/interrupt behavior. Misprogrammed masks could trap broad traffic ranges, generate unexpected SMU interrupts, or hide diagnostics.
- The chunk ends after a `__SHIFT` for `TRAP5_ADDRESS_HI` without its mask, so any independent review of TRAP5 definitions is incomplete until the next chunk is considered.

## Unresolved Cross-Chunk References

- Lines before 111163 contain the start of `BIF1_PCIE_LC_STATUS1`; this chunk begins with its remaining link width masks before `BIF1_PCIE_LC_STATUS2`.
- The `BIF1_PCIE_STRAP_MISC2` field list and masks are wholly inside this chunk, but its meaning depends on PCIe capability definitions and possibly strap defaults in other generated files.
- `BIF1_SWRST_CONTROL_2` and `BIF1_SWRST_CONTROL_3` are paired atomic-enable mirrors for the reset families defined immediately before them; complete reset behavior must be merged with earlier/later BIF reset offset/default chunks.
- The `BIF1_LC_CPM_CONTROL_*` per-port A-P fields imply link/port naming and lane topology that are not defined in this slice.
- The `NB_PROG_DEVICE_REMAP_PBr*` sequence skips PBr9 in this chunk; whether that is intentional requires checking adjacent generated register specifications or nearby chunks.
- `TRAP5_ADDRESS_HI__Trap5AddrHi_MASK` and subsequent TRAP5 command/mask registers are expected after line 113633 and must be resolved by the next chunk.
- Register offsets, reset/default values, and field semantics are not present here; later merged research should correlate this mask header with the corresponding NBIO offset/default headers and AMDGPU call sites.


### chunk_fa0b6ae7cd96_0048 lines 113634-115980

# Chunk Research: chunk_fa0b6ae7cd96_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 113634-115980

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice. It contains C preprocessor constants only: register-field `#define` macros grouped by `//<register>` comments. There are no functions, structs, enums, branches, loops, inline helpers, or direct MMIO accesses in this range.

The chunk begins at the final mask line for `TRAP5_ADDRESS_HI`, continues through trap-window fields, a small secondary-bus and MCA SMN interrupt group, then enters `addressBlock: nbio_iohub_nb_rascfg_ras_cfgdec` for RAS/parity fields. It ends inside `PCIE0PortBIntNonFatal_ACTION_CONTROL`, after two visible shift definitions and before the remaining shift/mask definitions for that register.

Within the requested range there are 2,185 visible `#define` lines across 160 visible register-name groups. The exported API follows the standard generated AMD register-field pattern:

- `REGISTER__FIELD__SHIFT` gives the field's starting bit position.
- `REGISTER__FIELD_MASK` gives the bit mask for that field.
- Constants use long integer suffixes such as `0xFFFFFFFFL`, `0xFFFFFFFCL`, and packed low-bit masks.

## APIs And Data Defined

The public surface is the macro set used by AMDGPU NBIO register helpers and register tables. This chunk does not define register offsets; those are expected to come from companion NBIO offset headers.

Major visible macro families:

- `TRAP5` through `TRAP15` fields at lines 113634-113940. `TRAP5` is partial at the start; `TRAP6` through `TRAP15` are complete visible trap groups. Each trap window has fields for enable/control (`TrapNEn`, `TrapNSMUIntr`, `TrapNCrossTrigger`), low/high address match, command match (`TrapNCmd0`, `TrapNCmd1`), and corresponding address/command mask registers.
- Secondary bus bridge fields at lines 113941-114002. These include `SB_COMMAND`, bus-number/latency, IO/memory/prefetchable base-limit windows, upper prefetch/IO windows, interrupt bridge control, extended bridge control, PMI status/control, slot capabilities, root control, and device control 2.
- MCA SMN interrupt fields at lines 114003-114016. These define request address, MCM address, aperture ID, and interrupt control enable.
- RAS configuration decoder fields beginning at line 114017. `PARITY_CONTROL_0` and `PARITY_CONTROL_1` expose enable/mask selections for correctable, uncorrectable, deferred, poisoned, non-fatal, fatal, SERR, and UCP parity handling.
- `PARITY_SEVERITY_CONTROL_UNCORR_0`, `PARITY_SEVERITY_CONTROL_CORR_0`, and `PARITY_SEVERITY_CONTROL_UCP_0` at lines 114036-114098. These map individual parity-error classes or groups to packed severity fields.
- `RAS_GLOBAL_STATUS_LO` and `RAS_GLOBAL_STATUS_HI` at lines 114099-114168. These expose global status bits for error events, parity severities, software and PCIe notification classes, and per-port PCIe error classes.
- `PARITY_ERROR_STATUS_UNCORR_GRP0` through `GRP7`, `PARITY_ERROR_STATUS_CORR_GRP0` through `GRP7`, and `PARITY_ERROR_STATUS_UCP_GRP0` through `GRP7` at lines 114169-115768. Each group has a repeated 32-bit set of status bits named `ErrEvent0` through `ErrEvent31`.
- `PARITY_COUNTER_CORR_GRP0` through `GRP7` and `PARITY_COUNTER_UCP_GRP0` through `GRP7` at lines 115209-115808. These provide a `ThresholdCounter` field plus a `ResetEn` bit for each group.
- `MISC_SEVERITY_CONTROL`, `MISC_RAS_CONTROL`, `RAS_SCRATCH_0`, and `RAS_SCRATCH_1` at lines 115809-115842. These expose severity selection, NMI/SCI/SMI/sync-flood/link-disable output routing, and full-width scratch registers.
- Action-control registers at lines 115843-115980. `ErrEvent`, `ParitySerr`, `ParityFatal`, `ParityNonFatal`, `ParityCorr`, and PCIe0 Port A action controls share the same fields: `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`. The visible Port B action controls begin with `PCIE0PortBSerr_ACTION_CONTROL`, `PCIE0PortBIntFatal_ACTION_CONTROL`, and the start of `PCIE0PortBIntNonFatal_ACTION_CONTROL`.

## Control Flow

There is no executable control flow. The logical ordering is declarative and follows hardware register layout:

1. Continue trap comparator definitions from the prior chunk.
2. Complete additional trap windows through trap 15.
3. Define bridge-style secondary-bus configuration fields.
4. Define MCA-to-SMN interrupt routing fields.
5. Enter the NBIO RAS configuration decoder block.
6. Define parity enable, severity, status, counter, miscellaneous RAS control, scratch, and action-control fields.

Runtime control flow exists only in consumers that include this header, combine these masks and shifts with address macros, and perform read/modify/write or field extraction operations.

## State Model

This chunk describes packed hardware register state, not software-owned mutable state.

Key state categories represented here:

- Trap comparator state: per-trap enablement, SMU interrupt generation, cross-trigger routing, address match values, command match values, and address/command masks.
- Bridge configuration state: command bits, bus numbering, latency, IO/memory aperture windows, bridge interrupt control, extended bridge flags, PMI status/control, slot capability, root control, and device control 2 bits.
- MCA SMN interrupt state: request/MCM addresses, aperture ID, and interrupt enable.
- RAS parity policy state: global enable controls and severity mapping for correctable, uncorrectable, deferred, poisoned, non-fatal, fatal, SERR, and UCP error categories.
- RAS status state: global event bits plus repeated per-group parity status bits for uncorrectable, correctable, and UCP groups.
- RAS counter state: threshold counters and reset enables for correctable and UCP parity groups.
- RAS routing/action state: NMI/SCI/SMI/sync-flood/link-disable routing and per-error action controls for APML error reporting, interrupt-generation selection, link disablement, and sync flood.

The names distinguish status-style fields from control-style fields, but the header does not encode read/write permissions, reset values, write-one-to-clear behavior, or legal values.

## Dependencies And Integration

- The only direct preprocessor dependency is that this file be included by C code that needs NBIO 7.7.0 field masks and shifts.
- In-tree usage of this exact header is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes `nbio/nbio_7_7_0_sh_mask.h`.
- Companion generated headers are needed for register addresses and instances. This chunk only provides field positions and masks.
- Runtime access depends on AMDGPU register-access helpers that apply the generated `SHIFT` and `MASK` values consistently.
- Hardware documentation or the generator database remains the authority for access permissions, side effects, reset values, and valid enumerations.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong mask or shift can corrupt adjacent hardware bits while still compiling cleanly.
- The chunk starts and ends inside register groups, so local completeness checks would falsely report missing fields unless neighboring chunks are considered.
- Trap fields are highly repetitive by trap number. Copy/paste or generator defects could silently target the wrong trap window, address half, command half, or mask register.
- Address-low fields and address-low-mask fields begin at shift `0x2` with mask `0xFFFFFFFCL`, implying low two address bits are not part of the match value. Consumers must not assume byte-granular matching from these macros alone.
- RAS status groups expose many nearly identical `ErrEventN` fields across uncorrectable, correctable, and UCP groups. Code that token-pastes group names must keep the severity class and group index aligned.
- Action-control registers reuse the same field layout across many error classes and PCIe ports. Confusing SERR, fatal, non-fatal, corrected, internal, external, parity, Port A, and Port B variants would route the wrong error response.
- Reserved or undocumented bits are not semantically protected by this header. External code must preserve unrelated bits during read-modify-write unless documentation permits full writes.
- Counter reset enable fields sit at bit 31 while counters occupy low 16 bits. Callers need to avoid treating the register as a plain numeric counter without considering the reset bit.

## Unresolved Cross-Chunk References

- Lines before 113634 contain the rest of `TRAP5_ADDRESS_HI` context and earlier `TRAP5_CONTROL0`/address-low definitions. This chunk begins with only `TRAP5_ADDRESS_HI__Trap5AddrHi_MASK`.
- Later lines after 115980 contain the rest of `PCIE0PortBIntNonFatal_ACTION_CONTROL`, including `LinkDis_En`, `SyncFlood_En`, and the masks for the visible fields. Additional Port B and later PCIe action-control registers likely continue after this range.
- Register address macros, include guards, generated-file metadata, and the complete NBIO 7.7.0 register map are outside this chunk.
- The actual programming sequences for trap setup, MCA SMN interrupts, parity severity policy, status clearing, counter reset, and RAS action routing must be resolved from driver source chunks such as `nbio_v7_7.c` and related NBIO/RAS code.
- Access semantics for status and clear-like RAS registers are not visible here; hardware documentation or consuming code is needed to distinguish read-only status, sticky status, write-one-to-clear, and read-modify-write controls.


### chunk_7cd50dd5a75b_0049 lines 115981-118433

# Chunk Research: chunk_7cd50dd5a75b_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 115981-118433

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register field mask/shift header section. It contains preprocessor `#define` constants grouped by register comment markers and address-block comments. There are no functions, structs, enums, storage objects, inline helpers, conditional compilation branches, or executable statements in the requested range.

The visible range contains 2,139 `#define` lines. Most registers provide paired `__SHIFT` and `_MASK` macros for individual bit fields; wide status, mask, counter, scratch, aperture, remap, and reserved registers are represented as single full-width or sub-width masks. The chunk starts in the middle of `PCIE0PortBIntNonFatal_ACTION_CONTROL` and ends in the middle of `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC`.

## APIs And Data Defined

The exported API is the generated macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a named field within a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field before or after shifting.
- Register comment markers such as `//RCC_DEV0_3_RCC_BUS_CNTL` group the following macros by hardware register.
- Address-block comments indicate the NBIO sub-block that owns the subsequent register definitions.

Major visible groups:

- PCIE0 and NBIF1 RAS/action controls for port error classes: `Serr`, internal fatal/nonfatal/correctable, external fatal/nonfatal/correctable, and parity error action controls for ports B through F and NBIF1 ports A through C. Each action control exposes `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`.
- Sync flood, NMI, APML, and poison handling registers: `SYNCFLOOD_STATUS`, `NMI_STATUS`, `POISON_ACTION_CONTROL`, internal poison status/mask, egress poison low/high status and masks, egress poison severity, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
- `nbio_iohub_nb_ioapiccfg_ioapic_cfgdec`: `FEATURES_ENABLE` bits for IOAPIC extension, sideband, secondary, processor mode, and INTx level-only behavior.
- `nbio_iohub_iommu_l2a_l2acfg`: IOMMU L2A performance counters, L2 status, L2 control registers, DTC/ITC/PTC cache/hash/way controls, credit/update-filter/error-rule controls, clock gating, page-size control, memory/power-gating controls, and ECO control.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` and `nbio_nbif0_bif_bx_SYSDEC`: BIF/BX MM index/data registers, PCIe index/data windows, SBIOS/BIOS scratch registers, RLC/VCE/UVD interrupt controls, and GFX MMIO register CAM address/remap/control/completion registers.
- `nbio_nbif0_rcc_strap_BIFDEC1`: global BIF strap registers, DEV0 port strap registers, and DEV0 EPF0/EPF1 strap registers. These include PCIe generation enable/disable straps through Gen5, link reset, AP/SWUS, ECRC, ACS/AER/ARI, DLF, margining, alternate protocol, LTR, DPA, MSI/MSI-X, PASID, ATS, PRI, page request, TPH, power, aperture, subsystem IDs, function type, and link/power-management capabilities.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`: endpoint-facing DEV0 PCIe control/status macros, interrupt control/status, RX/TX controls, config decode hidden-register gates, LTR controls, DPA capability/control/substate allocation, PME control, requester ID, error handling, and link speed controls.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`: downstream port reserved/scratch/control macros, config control, RX control, bus control, hidden-register decode gates, strap miscellaneous fields, downstream error control, link speed/control fields, multifunction strap, and LTR message info.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: EPF0 RCC error log, doorbell aperture enable, config memsize/reserved, and IOV function identifier fields.
- `nbio_nbif0_rcc_dev0_BIFDEC1`: DEV0 RCC interrupt, BACO, reset, VDM support, margining parameters, GPUIOV/host VM/console IOV, peer register ranges, bus control, config aperture, XDMA bounds, and the start of feature-control miscellaneous fields.

## Control Flow

There is no runtime control flow in this chunk. The header does not perform MMIO reads/writes, polling, delays, locking, branching, or sequencing.

The only ordering is register-map order:

1. Continue PCIE0 port B action-control definitions from the previous chunk and proceed through PCIE0 ports C through F.
2. Define NBIF1 port A through C action-control fields using the same RAS action pattern.
3. Define global sync-flood, NMI, poison, egress poison, APML status/control/trigger fields.
4. Transition through address blocks for IOAPIC, IOMMU L2A, BIF/BX, RCC straps, endpoint PCIe, downstream PCIe, downstream port PCIe, EPF0 PF/VF, and DEV0 RCC controls.
5. End partway through `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC`, leaving the final field mask and following bus-number registers for the next chunk.

Any real programming sequence, read-modify-write policy, write-one-to-clear behavior, posted-write flush, reset ordering, or hardware timing rule must be supplied by consumers and hardware documentation outside this header.

## State And Data Effects

This chunk has no direct software or hardware side effects. It defines preprocessor constants only; it does not allocate memory, mutate software state, perform I/O, or emit code by itself.

The constants indirectly affect hardware state when included by AMDGPU/NBIO code that combines them with register offsets and MMIO helpers. The represented fields can control or observe:

- RAS action routing for fatal, nonfatal, correctable, SERR, parity, poison, APML, sync-flood, link-disable, and interrupt-generation paths.
- IOMMU L2A performance event selection/counters, cache behavior, exclusion handling, hash/way selection, page-size support, error-rule behavior, clock gating, memory power gating, and power-gate controls.
- BIF/BX indexed register windows, BIOS scratch communication fields, interrupt routing for RLC/VCE/UVD, and GFX MMIO CAM remap/enable/completion behavior.
- PCIe strap-derived capabilities and policy for link generation, link width, payload/read request sizes, reset, AER/ACS/ARI, ECRC, PASID/ATS/PRI/page request, DLF, margining, LTR, DPA, MSI/MSI-X, TPH, power management, alternate protocols, SWUS apertures, and endpoint/downstream behavior.
- SR-IOV and virtualization surfaces such as IOV function identifiers, GPUIOV regions, host VM enable, console IOV mode, VF offsets/strides, peer register ranges, and doorbell aperture enable.
- RCC device controls for BACO request suppression, reset enable, VDM support, bus permissions, poisoned completion logging, XDMA aperture bounds, and miscellaneous feature controls.

Incorrect masks or shifts usually compile cleanly but can direct consumers to the wrong bit. Likely failure modes include misrouted RAS events, disabled or overactive sync flood/APML signaling, broken PCIe link capability advertisement, bad power-management straps, incorrect IOMMU cache behavior, failed SR-IOV/doorbell setup, or writes to reserved/control bits with device-wide side effects.

## Dependencies

Visible and inferred dependencies:

- This header supplies field masks and shifts only. Corresponding NBIO register offsets, base addresses, and instance definitions are expected in adjacent generated NBIO offset/header files, not in this line range.
- Consumers are expected to pair these macros with AMDGPU register access helpers and standard read-modify-write helpers so masks are applied before shifting values into register words.
- The naming and address-block layout imply generation from an AMD hardware register database. This chunk does not define reset values, legal encodings, access permissions, sticky semantics, write-one-to-clear rules, reserved-bit requirements, or side-effect timing.
- RAS/APML/poison definitions depend on adjacent chunks for preceding PCIE0 port A and the first part of PCIE0 port B action-control coverage.
- The DEV0 RCC feature-control miscellaneous register depends on the following chunk for its final visible field mask and subsequent DEV0 bus-number/control definitions.
- Many strap fields mirror PCIe specification concepts, but this header only exposes bit layout; policy decisions about enabling AER, ACS, PASID, ATS, PRI, DPA, LTR, TPH, and power states are external.

## Risks And Invariants

- Boundary risk: line 115981 begins after the `PCIE0PortBIntNonFatal_ACTION_CONTROL` register marker and after its first two shift macros. The complete register group begins before this chunk.
- Boundary risk: line 118433 ends before `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC__HOST_POISON_FLAG_CHECK_FOR_CHAIN_DIS_MASK`, so the visible register group is incomplete.
- The repeated action-control pattern uses identical masks and shifts across many ports and error classes. Copy/paste or generated-name mistakes are hard to detect at compile time because all macros are valid integer constants.
- `IntrGenSel` and similar multi-bit fields require caller-side range checks before shifting; the macros do not enforce legal encoded values.
- Fields named `RESERVED`, `*_RESERVED`, or full-width reserved/config registers should be preserved unless hardware documentation explicitly allows writes. This chunk cannot identify safe write values.
- Strap fields often describe hardware configuration sampled from fuses, ROM straps, or pins. Treating them as normal mutable runtime policy bits may not be valid for all registers or platforms.
- Error status and timer-expired fields may be sticky, clear-on-write, or read-only depending on hardware semantics not visible here. Full-register writes using these masks can accidentally clear or set unrelated status bits if consumers do not preserve/clear correctly.
- Low masks such as `0xFFL`, `0x1FL`, and `0x0100L` are used for some DPA/PME fields instead of consistently padded 32-bit constants. Consumers should rely on numeric value, not textual width.
- Several blocks distinguish endpoint, downstream, downstream-port, PF/VF, EPF0, and EPF1 naming. The similar register names increase the risk of using a macro for the wrong PCIe function or port context.

## Unresolved Cross-Chunk References

- The beginning of `PCIE0PortBIntNonFatal_ACTION_CONTROL`, including its register marker and `APML_ERR_En`/`IntrGenSel` shift definitions, is before line 115981.
- Earlier PCIE0 action-control coverage for port A, `PCIE0PortBIntFatal_ACTION_CONTROL`, and preceding NBIO RAS registers is outside this chunk.
- `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC__HOST_POISON_FLAG_CHECK_FOR_CHAIN_DIS_MASK` and the following `RCC_DEV0_2_RCC_BUSNUM_*` registers continue after line 118433.
- Register offsets, include guards, generation metadata, base-address selection, reset values, legal field encodings, access permissions, and MMIO access helpers are not visible in this requested range.
- Cross-file consumers that use these macros to program NBIO, PCIe, IOMMU, RAS, SR-IOV, BACO, XDMA, or APML behavior are outside this chunk and must be inspected separately to determine runtime behavior.


### chunk_0069ba1a1fd3_0050 lines 118434-120861

# Chunk Research: chunk_0069ba1a1fd3_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 118434-120861

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register-field `__SHIFT` values and raw `_MASK` values grouped by generated `//<register>` comments and `// addressBlock:` boundaries. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this range.

The slice contains 2,428 source lines with 2,161 `#define` lines: 1,083 shift constants and 1,078 mask constants. It starts immediately after the preceding `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC` register group, begins its own visible content at `RCC_DEV0_2_RCC_BUSNUM_CNTL1`, crosses several NBIO address blocks, and ends after `BIFPLR0_2_PCIE_CORR_ERR_STATUS`; the next register, `BIFPLR0_2_PCIE_CORR_ERR_MASK`, starts outside this range.

Visible address blocks are:

- `nbio_nbif0_bif_bx_BIFDEC1`, covering the `BIF_BX2_*` BIF control, interrupt, doorbell, VF, BACO, LUT, remap, ring-buffer, mailbox, and pad-control surface.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, covering `BIF_BX_PF2_*` PF/VF BME, atomic error, self-ring doorbell, HDP coherency flush/invalidate, GPU HDP flush request/done, mailbox, and VM hypervisor mailbox registers.
- `nbio_nbif0_gdc_GDCDEC`, covering `GDC1_*` SDP/power-gating controls and doorbell range/status registers.
- `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`, covering `RCC_DEV0_EPF0_1_GFXMSIX_*` MSI-X vector table and pending bit array fields.
- `nbio_iohub_nb_nbcfg_nb_cfgdec`, covering early `NB_NBCFG1_*` northbridge PCI config identity, command/status, adapter ID, and scratch fields.
- `nbio_pcie0_bifplr0_cfgdecp`, covering `BIFPLR0_2_*` PCI/PCIe bridge configuration, PM, MSI, vendor-specific, virtual-channel, serial-number, and AER fields through correctable error status.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed through AMDGPU register access and bitfield helper macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted raw bit mask in the register value.
- `//<REGISTER>` comments identify the register group for subsequent field constants but do not define symbols.
- `// addressBlock:` comments identify generated hardware address-block boundaries but do not define symbols.

The opening visible `RCC_DEV0_2` and `RCC_DEV0_3` groups describe requestor/control-complex fields for bus number lists, captured host bus numbers, peer framebuffer offsets, dev/function-number lists, link entry/exit bits, common link PME/LTR controls, endpoint requester ID restore, low-switch LTR latency, and MH arbitration policy.

The `BIF_BX2_*` block defines fields for BIF MM indirect access disable/write-protect control, bus coherency and HDP flush behavior, scratch registers, reset controls, interrupt generation/dummy-read/nonsnoop behavior, clock request pad controls, feature gating, doorbell controls and interrupt controls, framebuffer read/write enable, transaction-pending status, BACO entry/exit timing, memory type, GFX address LUT entries 0-15, VF register-write/doorbell/framebuffer enable and status bitmaps, remapped HDP flush controls, BIF ring-buffer base/read/write pointers, mailbox indexing, GPU IOV configuration sizes, and pad control bits.

The `BIF_BX_PF2_*` block defines PF/VF-facing fields for bus-master-enable status, atomic-operation error logs, self-ring doorbell aperture base/control, HDP register and memory coherency flush/invalidate controls, large per-client GPU HDP flush request/done bitmaps, pending transaction status, GFX address LUT bypass, mailbox transfer/receive dwords, mailbox control/interrupt bits, and a VMHV mailbox payload.

The `GDC1_*` block defines SDP port and SOCCLK controls, MGCG controls, doorbell status, doorbell ranges for SDMA, IH, VCN, RLC, CSDMA, ATDMA controls, doorbell fence controls, S2A miscellaneous controls, and NGDC wakeup/power-gating master/slave controls.

The `RCC_DEV0_EPF0_1_GFXMSIX_*` block exposes MSI-X table fields for vectors 0-3: low/high message address dwords, message data, per-vector mask, and pending-bit array state.

The `NB_NBCFG1_*` block exposes PCI config identity and command/status fields for the northbridge config space: vendor/device IDs, I/O and memory enable, bus-master enable, parity/SERR behavior, capability-list status, devsel timing, error-status bits, revision/cache/latency/header fields, adapter IDs, and a scratch register.

The `BIFPLR0_2_*` block defines a PCI bridge/root-port style config and capability surface: vendor/device ID, command/status, revision and class code, header/BIST, secondary/subordinate bus numbering, I/O and memory base/limit windows, prefetchable windows, capability pointers, interrupt line/pin, bridge control, PMI capability/status-control, PCIe device/link/slot/root capability-control-status registers, Device/Link/Slot 2 registers, MSI capability/address/data, SSID and MSI mapping, vendor-specific enhanced capability, virtual-channel capability/control/status and VC0/VC1 resources, device serial number dwords, and Advanced Error Reporting uncorrectable status/mask/severity plus correctable error status.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time macro substitution. External code reads or writes an NBIO register, uses a `_MASK` macro to preserve or isolate bits, and uses a matching `__SHIFT` macro to pack or unpack field values.

A typical consuming flow is:

1. An NBIO implementation includes `nbio_7_7_0_offset.h` and this `nbio_7_7_0_sh_mask.h` header.
2. Code obtains the register address from a matching `reg<REGISTER>` offset macro.
3. It reads the register through helpers such as `RREG32_SOC15`, `RREG32_PCIE_PORT`, or related NBIO/PCIe accessors.
4. It updates fields through `REG_SET_FIELD`, `REG_GET_FIELD`, explicit mask/shift operations, or direct ORing of one-bit masks.
5. It writes the resulting value back through `WREG32_SOC15`, `WREG32_PCIE_PORT`, or equivalent helpers.

The header therefore affects runtime behavior indirectly. Incorrect masks or shifts can redirect a caller's intent to the wrong bitfield while leaving the C code syntactically valid.

## State And Data Semantics

This chunk owns no mutable software state. The state described by these constants lives in NBIO hardware registers and PCI/PCIe configuration spaces.

Important state domains visible here include:

- PCI requester/routing state: host bus capture, bus-number matching, dev/function ID lists, peer framebuffer offsets, requester ID restore, and bridge aperture/base-limit fields.
- Link and power-management state: link-down entry/exit, PME blocking, LTR timers, clock request pad controls, BACO exit timers, NGDC power-gating controls, and PMI status/control fields.
- Doorbell and interrupt state: BIF doorbell controls, per-engine GDC doorbell ranges, interrupt dummy-read/nonsnoop behavior, MSI-X vector address/data/mask fields, MSI capability fields, and bridge interrupt line/pin fields.
- Memory and coherency state: framebuffer read/write enables, VGA/MM coherency disable fields, HDP flush and invalidate controls, remap flush controls, self-ring doorbell aperture base/control, memory type, and address LUT programming.
- Virtualization and GPU IOV state: VF register-write, doorbell, and framebuffer enable/status bitmaps; PF/VF transaction-pending flags; GPU IOV configuration sizes; VMHV mailbox fields.
- PCIe capability and error-reporting state: device/link/slot/root capabilities and status, virtual channels, serial-number capability, AER uncorrectable status/mask/severity, and correctable error status.

The macros do not encode access type, reset value, sticky/write-one-to-clear behavior, reserved-bit rules, legal enum values, or required programming order. Those semantics must be resolved from hardware documentation, generated default headers, address headers, and runtime call sites.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header together with `nbio_7_7_0_offset.h` and uses the generated masks/shifts through AMDGPU register helpers.
- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; it supplies `reg<REGISTER>` address constants and base indexes for the register names whose fields are defined here.
- Generic AMDGPU bitfield helpers such as `REG_SET_FIELD` and `REG_GET_FIELD` depend on the exact `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` naming convention.
- Register IO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` provide the runtime access paths; this header only describes field layout.
- Neighbor NBIO generated headers such as `nbio_7_2_0_sh_mask.h`, `nbio_7_11_0_sh_mask.h`, and `nbio_7_0_sh_mask.h` contain closely related register groups. Similarity is useful for comparison but does not make their constants interchangeable with NBIO 7.7.0.
- PCI/PCIe architectural definitions are external dependencies for interpreting command/status, bridge windows, PM, MSI/MSI-X, VC, AER, and link capability fields.

## Risks And Invariants

- The main invariant is exact generated register-map fidelity. A one-bit shift or mask error can silently alter link, interrupt, aperture, VF, doorbell, or error-reporting behavior.
- Macro names are part of the API. Token-pasting helpers require the exact register and field spelling; renaming a field or changing a prefix breaks consumers even if the numeric mask is unchanged.
- This chunk begins at a chunk boundary just after `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC`. Any validation that expects a register comment immediately before the first line must account for the previous register group being outside the requested range.
- The range ends at `BIFPLR0_2_PCIE_CORR_ERR_STATUS`; the corresponding correctable error mask/control groups continue outside the chunk. Local analysis cannot claim the AER correctable-error surface is complete.
- The same conceptual registers repeat across BIF instances and device/function prefixes. Combining `BIF_BX2`, `BIF_BX_PF2`, `GDC1`, `RCC_DEV0_EPF0_1`, or `BIFPLR0_2` masks with a different instance's address macro can compile but program the wrong hardware.
- Large VF and HDP flush bitmaps are especially copy/paste-sensitive because adjacent fields differ only by client number or block abbreviation.
- PCI bridge aperture, bus-number, command, bus-master, and memory-enable fields affect routing and isolation. Incorrect programming can expose the wrong address ranges or break enumeration.
- Doorbell and interrupt fields can lose events or create interrupt storms if masks and enable bits are confused.
- AER status, mask, and severity registers have parallel field names. Error-handling code must not confuse a status-clearing field with a mask or severity field.
- Reserved bits are not documented in this header. Consumers must preserve them unless the hardware contract states otherwise.

## Unresolved Cross-Chunk References

- Previous chunk: the preceding `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC` register group begins before line 118434 and its final mask line directly precedes this chunk. Full RCC DEV0_3 feature semantics require that earlier range.
- Earlier chunks define related `RCC_DEV0_2`, `RCC_DEV0_3`, lower BIF/GDC instances, and possibly the matching `BIF_BX0`, `BIF_BX1`, `BIF_BX_PF0`, `BIF_BX_PF1`, and `GDC0` groups used by visible AMDGPU NBIO 7.7 call sites.
- Next chunk: `BIFPLR0_2_PCIE_CORR_ERR_MASK` starts immediately after this range, followed by later AER and PCIe capability fields. The correctable-error handling surface is incomplete in this chunk.
- Register offsets and base indexes are outside this mask header slice and must be resolved in `nbio_7_7_0_offset.h`.
- Runtime sequencing for doorbell setup, HDP flush/invalidate, BACO/power-gating transitions, MSI/MSI-X programming, VF enable/status management, PCIe link configuration, bridge-window setup, and AER handling must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.
- Access modes, reset values, default values, and legal field values are not visible here; generated default headers and ASIC register specifications are needed to validate those properties.


### chunk_b05e51c75f5c_0051 lines 120862-123265

# Chunk Research: chunk_b05e51c75f5c_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

Line range: 120862-123265

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, typedefs, inline helpers, or executable control flow. The visible API surface is 2,174 `#define` lines that expose bit positions and masks for PCIe configuration-space fields.

The range has three main regions:

- Tail of the `BIFPLR0_2` PCIe root-port capability area, beginning mid-register in `PCIE_CORR_ERR_STATUS` and continuing through AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, RP PIO, ESM, and 16 GT/s / 32 GT/s link status/control fields.
- Start and most of the `addressBlock: nbio_pcie0_bifplr1_cfgdecp` block, covering `BIFPLR1_2` conventional PCI/PCIe bridge configuration headers and many PCIe extended capabilities.
- Start of `BIFPLR1_2_PCIE_DPC_STATUS`, ending after the visible `RP_PIO_FIRST_ERROR_POINTER__SHIFT` definition.

## APIs And Macro Surface

All public symbols in this chunk are register bitfield constants. The naming convention is:

- `REGISTER__FIELD__SHIFT`: least-significant bit position for the field.
- `REGISTER__FIELD_MASK`: bit mask for the field in the register value.

The `BIFPLR0_2` tail includes:

- Correctable AER status/mask and advanced error capability control fields: receive errors, bad TLP/DLLP, replay rollover/timeout, advisory nonfatal, internal correctable, header-log overflow, ECRC controls, and first-error pointer fields.
- AER log and root error reporting fields: `PCIE_HDR_LOG0-3`, `PCIE_TLP_PREFIX_LOG0-3`, `PCIE_ROOT_ERR_CMD`, `PCIE_ROOT_ERR_STATUS`, and `PCIE_ERR_SRC_ID`.
- PCIe secondary/link-equalization fields: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, lane error status, and lane 0 through lane 15 equalization controls.
- Access Control Services fields: ACS enhanced capability list, ACS capability bits, and ACS control enables for source validation, translation blocking, peer-to-peer redirects, upstream forwarding, egress control, direct translated P2P, I/O request blocking, memory target access controls, and unclaimed request redirect.
- Multicast fields: MC capability/control, address, receive, block-all, block-untranslated, and overlay BAR registers.
- L1 PM substate fields: capability, control, common-mode restore time, LTR L1.2 threshold, and power-on timing fields.
- Downstream Port Containment and RP PIO fields: DPC capability/control/status/error-source, RP PIO status/mask/severity/sys-error/exception, and PIO header/prefix logs.
- ESM fields: ESM capability list, header, status/control, and frequency capability bitmaps from visible 12.8 GT/s entries through 28.0 GT/s.
- 16 GT/s and 32 GT/s link fields: 16 GT/s capability/control are reserved-only in this slice, while 16 GT/s and 32 GT/s status expose equalization phases and request bits; 32 GT/s capability/control/status additionally expose no-equalization, modified TS, enhanced link behavior, and precoding fields.

The `BIFPLR1_2` block begins at line 121946 and includes:

- Conventional bridge config-space fields: vendor/device ID, command, status, revision/class codes, cache-line/latency/header/BIST, bus numbers, I/O and memory window bases/limits, capability pointer, interrupt line/pin, and extended bridge control.
- Power management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL`.
- Core PCIe capability fields: PCIe capability header, device/link/slot/root capability, control, and status registers, plus PCIe 2.0-style `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI and subsystem ID capability fields: MSI capability list, message control, address/data registers, SSID capability, and MSI map capability.
- PCIe vendor-specific, virtual channel, device serial number, and AER extended capability fields.
- AER/DPC/L1/ACS/MC fields that largely mirror the earlier `BIFPLR0_2` groups for the `BIFPLR1_2` address block.

## Control Flow

There is no runtime control flow. The only ordering is declaration order in the generated header:

1. The slice continues a `BIFPLR0_2_PCIE_CORR_ERR_STATUS` register whose first shift definitions are in the previous chunk.
2. It completes many `BIFPLR0_2` PCIe capability groups and 16 GT/s / 32 GT/s link groups.
3. It opens the `nbio_pcie0_bifplr1_cfgdecp` address block and defines `BIFPLR1_2` bridge config-space fields from basic header registers through DPC status shifts.

Consumers create behavior elsewhere by combining these masks and shifts with register read/write helpers, generated address constants, or PCI config access paths. This chunk performs no validation and contains no conditional compilation.

## State And Hardware Semantics

The state represented here is hardware register state, not C program state. Important state categories visible in this chunk:

- PCI bridge enable/status state: I/O, memory, bus mastering, parity/SERR behavior, interrupt disable, status error latches, class codes, bus numbering, and address window decode fields.
- PCIe endpoint/root-port capability state: maximum payload/read request, phantom functions, extended tags, L0s/L1 latencies, role-based error reporting, link speed/width, ASPM, slot/root interrupt controls, CRS/software visibility, and completion timeout behavior.
- Error reporting state: uncorrectable/correctable error status, masks, severities, header logs, TLP prefix logs, root error command/status, error source IDs, ECRC settings, first-error pointers, and multi-header/log-overflow indicators.
- Link training and equalization state: target/current speed, retrain/link disable/common-clock controls, link training status, lane error status, per-lane downstream/upstream equalization presets, 16 GT/s and 32 GT/s equalization phase completion, modified TS use, enhanced link behavior, and precoding status/request bits.
- Isolation and routing state: ACS capability/control, virtual channel arbitration/resource control, multicast group/window/block/overlay controls, MSI/MSI-map routing, and vendor-specific capability fields.
- Power-management state: PMI power state/PME control, L1 PM substate support/enables, common-mode restore time, LTR thresholds, link activation, and T_POWER_ON fields.
- Containment state: DPC trigger enables, completion/interrupt/correctable-error controls, poisoned TLP egress blocking, software trigger, trigger reason/status, RP busy state, and RP PIO first-error pointer.

## Dependencies

Visible dependencies are generated-header and hardware-contract dependencies rather than C includes:

- These masks require companion register address/offset definitions for NBIO 7.7.0 to select the actual MMIO or PCI configuration-space register before applying the bitfields.
- Downstream AMDGPU register helpers depend on the exact generated spelling of `BIFPLR0_2_*` and `BIFPLR1_2_*` field names for `REG_SET`, `REG_GET`, table generation, or direct mask/shift composition.
- The `BIFPLR0_2` and `BIFPLR1_2` groups represent separate BIF PCIe logical/register blocks. Matching a field mask from one block with the other block's address may compile but target the wrong register namespace.
- Conventional PCI/PCIe semantics are external to this header. For example, status bits may be write-one-to-clear, control bits may require ordered link or power transitions, and advertised capability fields may be read-only.
- Default-value headers exist elsewhere in the tree for related NBIO generations, and address/default headers are needed to connect these field masks to reset values and hardware access paths.

## Risks

- Boundary truncation risk: this range starts at line 120862 inside `BIFPLR0_2_PCIE_CORR_ERR_STATUS`; earlier shift definitions for receive, bad TLP/DLLP, replay, and advisory nonfatal status are outside this chunk.
- Boundary truncation risk: this range ends at line 123265 inside `BIFPLR1_2_PCIE_DPC_STATUS`; all DPC status masks and following DPC error-source/RP PIO fields continue in the next chunk.
- Reserved fields are exposed as generated masks, including reserved-only 16 GT/s capability/control registers. Driver code should not infer writable behavior from the presence of a mask.
- Many status and error fields likely have side-effect semantics when written or cleared. This header does not encode read-only, write-one-to-clear, sticky, or hardware-owned behavior.
- Duplicated `BIFPLR0_2`/`BIFPLR1_2` macro layouts create copy/paste risk. A field name can be semantically identical while still belonging to a different address block.
- Capability list `NEXT_PTR` fields, MSI vectors, VC resources, ACS controls, MC windows, and DPC controls are cross-register protocols. Setting one field in isolation can leave hardware in an inconsistent advertised/configured state.
- Some generated spellings preserve hardware terminology or possible typos, such as `SIGNALED` versus `SIGNAL`, `SURPDN`, `ENHANCED_LINK_BEHAVIOUR`, and double `MASK_MASK` names for mask-register fields. Consumers must use the generated names exactly.

## Unresolved Cross-Chunk References

- Previous chunk should contain the start of `BIFPLR0_2_PCIE_CORR_ERR_STATUS` and earlier `BIFPLR0_2` AER uncorrectable status/mask/severity definitions.
- Previous chunks likely contain the beginning of the `BIFPLR0_2` address block and address definitions needed to understand how the `BIFPLR0_2` capability groups map into PCIe config space.
- Next chunk should complete `BIFPLR1_2_PCIE_DPC_STATUS` masks and continue with `BIFPLR1_2_PCIE_DPC_ERROR_SOURCE_ID`, RP PIO status/mask/severity/sys-error/exception, logs, ESM, and later link capability groups.
- Other files or chunks are needed to connect these field masks to register offsets, default values, generated accessor tables, and AMDGPU code that actually reads or writes these fields.


### chunk_2fe7750d1f61_0052 lines 123266-125643

# Chunk Research: chunk_2fe7750d1f61_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 123266-125643

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It contains C preprocessor constants for PCIe/NBIO register bitfields, not executable code. The visible range starts in the middle of the `BIFPLR1_2_PCIE_DPC_STATUS` register definition, continues through the end of the `BIFPLR1_2` PCIe DPC/RP PIO/ESM/link-speed fields, enters the `nbio_pcie0_bifplr2_cfgdecp` address block, and then covers most of the `BIFPLR2_2` PCI/PCIe capability layout through part of `BIFPLR2_2_PCIE_ESM_CAP_5`.

The slice has 2,180 `#define` lines: 1,092 `__SHIFT` constants and 1,088 `_MASK` constants. The small imbalance is caused by chunk boundaries: the range begins after the `BIFPLR1_2_PCIE_DPC_STATUS` shifts and ends before all `BIFPLR2_2_PCIE_ESM_CAP_5` masks.

## APIs And Data Defined

The public API surface is generated preprocessor data. Consumers use macros shaped like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with register offsets from `nbio_7_7_0_offset.h` and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, and PCIe-port accessors.

Visible `BIFPLR1_2` groups cover the tail of one PCIe port/function register set:

- DPC status/error and RP PIO reporting: `PCIE_DPC_STATUS`, `PCIE_DPC_ERROR_SOURCE_ID`, `PCIE_RP_PIO_STATUS`, `MASK`, `SEVERITY`, `SYSERROR`, `EXCEPTION`, four TLP header logs, and four TLP prefix logs.
- ESM capability and control: `PCIE_ESM_CAP_LIST`, `ESM_HEADER_1`, `ESM_HEADER_2`, `ESM_STATUS`, `ESM_CTRL`, and `ESM_CAP_1` through `ESM_CAP_7`.
- 16 GT/s and 32 GT/s link capability/control/status registers.

Visible `BIFPLR2_2` groups start a new `nbio_pcie0_bifplr2_cfgdecp` address block and include:

- Conventional PCI config header fields: vendor/device IDs, command/status, revision/class fields, cache/latency/header/BIST, bus numbering, IO/memory/prefetchable bridge windows, interrupt fields, and bridge control.
- Power management and PCIe capabilities: PMI capability/status, PCIe capability header, device/link/slot/root capability, control, and status registers, plus device/link/slot generation-2 registers.
- MSI, SSID, MSI mapping, vendor-specific extended capabilities, virtual-channel capabilities/resources, device serial number, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substates, DPC/RP PIO, ESM, and the beginning of ESM capability bitmap 5.

Common bitfield patterns in this slice include single-bit flags such as `BUS_MASTER_EN`, `FATAL_ERR_DETECTED`, `LINK_TRAINING`, `DPC_INTERRUPT_ENABLE`, and `ESM_ENABLED`; packed numeric fields such as `MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, `LINK_SPEED`, `NEGOTIATED_LINK_WIDTH`, `NEXT_PTR`, `CAP_VER`, and `RP_PIO_FIRST_ERROR_POINTER`; full-width log payload fields such as `TLP_HDR`, `TLP_PREFIX`, and serial-number dwords; and large ESM speed-support bitmaps named by tenths of GT/s, for example `ESM_8P0G` through `ESM_40P0G` in the visible `BIFPLR1_2` range and `ESM_8P0G` through `ESM_20P9G` in the visible `BIFPLR2_2` range.

## Control Flow

There is no runtime control flow in this header chunk. The only "flow" is compile-time macro expansion:

1. NBIO code includes `nbio_7_7_0_offset.h` and `nbio_7_7_0_sh_mask.h`.
2. A consumer reads a register using a generated `reg...` offset macro from the offset header.
3. It extracts or updates fields using the corresponding `__SHIFT` and `_MASK` macros from this header, commonly through AMDGPU helper macros.
4. The resulting value is written back to hardware or used to interpret PCIe/NBIO status.

The chunk influences executable behavior indirectly. Incorrect masks or shifts would make otherwise valid C control paths test, clear, or program the wrong hardware bits, especially around PCIe link configuration, error reporting, DPC containment, ACS/multicast controls, L1 PM substates, and ESM equalization/speed-mode capabilities.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes by itself. Its constants describe hardware state layout.

Consumer-visible state includes PCI config-space command/status bits, bridge-window programming fields, PCIe power management state, device/link/slot/root capability and status, MSI addressing/data fields, AER correctable and uncorrectable error state, AER masks and severities, root error command/status, lane equalization controls for lanes 0-15, ACS control bits, multicast address/block/overlay BAR registers, L1 PM substate timing/control, DPC state, RP PIO error reporting/logging, and ESM capability/control/status bitmaps.

Several registers intentionally share the same offset in the matching offset header, so the masks in this chunk describe different portions or views of the same config dword. Examples visible through the paired offset data include `BIFPLR2_2_COMMAND` and `BIFPLR2_2_STATUS`, `BIFPLR2_2_DEVICE_ID` and `BIFPLR2_2_VENDOR_ID`, `BIFPLR2_2_PCIE_DPC_CAP_LIST` and `BIFPLR2_2_PCIE_DPC_CNTL`, and `BIFPLR2_2_PCIE_ESM_HEADER_2` and `BIFPLR2_2_PCIE_ESM_STATUS`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header and the matching offset header for NBIO 7.7.0 register access.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies the `regBIFPLR1_2_*` and `regBIFPLR2_2_*` register offsets and `_BASE_IDX` values. The visible matching offsets use base index `5`.
- AMDGPU register helpers outside this chunk perform the actual masking and shifting. The usual dependency is exact name matching between `reg<REGISTER>` offset macros and `<REGISTER>__<FIELD>` shift/mask macros.
- The field semantics correspond to PCI/PCIe capability structures and AMD NBIO-specific generated register maps. Similar generated data exists in neighboring NBIO variants such as `nbio_7_0_sh_mask.h`, but this file is the ASIC-specific contract for NBIO 7.7.0.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently corrupt PCIe capability programming or misreport hardware errors.
- Macro names are part of the API. Token-pasting helper macros and hand-written register code depend on exact register and field names.
- Shift/mask pairs must remain consistent: for single-bit fields the mask should equal `1 << shift`, while packed fields must cover the documented width at the documented shift.
- Chunk-local completeness checks are misleading at both boundaries. `BIFPLR1_2_PCIE_DPC_STATUS` has only its mask lines here because its shift lines are in the previous chunk, and `BIFPLR2_2_PCIE_ESM_CAP_5` has its remaining masks after line 125643.
- Duplicate offsets in the matching offset header are normal for config-space subfields and capability/control pairs. A duplicate offset is not automatically a bug.
- RP PIO status/mask/severity/syserror/exception groups repeat the same bit layout for config, IO, and memory unsupported-request/completer-abort/completion-timeout conditions. Copy/paste or generator drift in one group would compile but change error routing semantics.
- ESM capability bitmaps are dense and repetitive. Missing one speed bit or shifting the decimal-like field name sequence would be hard to catch by ordinary compilation.
- `BIFPLR1_2` and `BIFPLR2_2` blocks are structurally similar but address different PCIe config decode regions. Reusing one block's register prefix in the other would target the wrong hardware instance.

## Unresolved Cross-Chunk References

- Lines before 123266 contain the start of `BIFPLR1_2_PCIE_DPC_STATUS`, including its `__SHIFT` definitions, and the preceding `BIFPLR1_2` DPC capability/control fields.
- Lines after 125643 contain the rest of `BIFPLR2_2_PCIE_ESM_CAP_5`, then `BIFPLR2_2_PCIE_ESM_CAP_6`, `ESM_CAP_7`, later 16 GT/s and 32 GT/s link fields, and the file's later NBIO blocks and closing include guard.
- Absolute register addressing cannot be derived from this chunk alone; it requires `nbio_7_7_0_offset.h`, the SOC15 base tables, and the MMIO/PCIe-port access helpers.
- Runtime meaning depends on caller policy in NBIO/AMDGPU code: this chunk defines what bits mean, but not when PCIe error masks, DPC controls, ESM fields, ACS, multicast, L1 PM substate, or link-speed fields are read or written.


### chunk_b7ad44e05a2b_0053 lines 125644-128040

# Chunk Research: chunk_b7ad44e05a2b_0053

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 125644-128040

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped by generated `//<register>` comments. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this line range.

The slice covers 2,397 source lines, including 2,181 `#define` lines: 1,090 shift constants and 1,091 mask constants. It starts in the tail masks for `BIFPLR2_2_PCIE_ESM_CAP_5`, continues through the end of the visible `BIFPLR2_2` 16 GT/s and 32 GT/s link capability/status groups, covers a large complete `addressBlock: nbio_pcie0_bifplr3_cfgdecp` block, then begins `addressBlock: nbio_pcie0_bifplr4_cfgdecp` and ends partway through `BIFPLR4_2_DEVICE_CNTL`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU register access code and generated register helpers:

- `BIFPLR2_2_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR2_2_<REGISTER>__<FIELD>_MASK` describe the tail of a PCIe root-port/bridge function's ESM and high-speed link fields.
- `BIFPLR3_2_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR3_2_<REGISTER>__<FIELD>_MASK` define the full visible field map for the `nbio_pcie0_bifplr3_cfgdecp` address block.
- `BIFPLR4_2_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR4_2_<REGISTER>__<FIELD>_MASK` define the beginning of the corresponding `nbio_pcie0_bifplr4_cfgdecp` address block.
- `//BIFPLR*` comments name the register whose fields follow. `// addressBlock:` comments identify generated hardware address-block boundaries but do not emit C symbols.

The `BIFPLR2_2` portion includes:

- Tail `BIFPLR2_2_PCIE_ESM_CAP_5` masks for `ESM_21P0G` through `ESM_21P9G`; the register marker and earlier fields are outside the chunk.
- Complete `BIFPLR2_2_PCIE_ESM_CAP_6` and `BIFPLR2_2_PCIE_ESM_CAP_7` field maps, covering ESM data-rate/precision capability bits from `22P0G` through `28P0G`.
- `BIFPLR2_2_LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, `LINK_CAP_32GT`, `LINK_CNTL_32GT`, and `LINK_STATUS_32GT` masks/shifts for PCIe high-speed equalization, modified TS modes, precoding, and no-equalization-needed status.

The `BIFPLR3_2` portion is the main body of the chunk. It starts at `nbio_pcie0_bifplr3_cfgdecp` and includes:

- Basic PCI configuration identity/control/status fields: vendor/device ID, command/status, revision/class codes, cache/latency/header/BIST, bridge bus numbering, I/O and memory windows, prefetchable windows, capability pointer, interrupt line/pin, and bridge control.
- Power Management Interface capability and status/control fields for power state, PME, data select/scale, B2/B3 support, bus power, and PMI data.
- PCIe capability groups for device, link, slot, root, and version 2 registers, including payload/read request sizing, error enables/status bits, link speed/width and training controls, slot hotplug/presence/interlock/power indicators, PME/root error status, and autonomous bandwidth-related fields.
- MSI, SSID, MSI-map, vendor-specific, virtual-channel, VC0/VC1 resource, and device-serial-number capability fields.
- Advanced Error Reporting fields: uncorrectable/correctable error status, masks, severities, AER control, header logs, root error command/status, error source ID, and TLP prefix logs.
- PCIe secondary enhanced capability fields: link control 3, lane error status, and per-lane equalization control registers for lanes 0-15.
- ACS and multicast capability/control fields, including source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, and multicast address/blocking/overlay registers.
- L1 PM substates fields for ASPM L1.1/L1.2, PCI-PM L1.1/L1.2, common-mode restore times, LTR thresholds, T_POWER_ON scale/value, and control enables.
- Downstream Port Containment and Root Port PIO fields, including DPC trigger/reason/interlock, RP PIO status/mask/severity/system-error/exception, and PIO header/prefix logs.
- Extended Speed Mode capability fields (`PCIE_ESM_*`), including ESM headers/status/control and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`.
- PCIe 16 GT/s and 32 GT/s link capability/control/status fields, including equalization phase status, link equalization requests, modified TS modes, enhanced link behaviour control receipt, transmitter precoding state/request, and no-equalization-needed indications.

The `BIFPLR4_2` portion begins a new generated address block and covers the same early PCI/PCIe register pattern up to a partial `DEVICE_CNTL`:

- Basic PCI identity/control/status, revision/class, bridge window, interrupt, bridge-control, PMI, PCIe capability, and device capability fields.
- The chunk ends after only three `BIFPLR4_2_DEVICE_CNTL` masks (`CORR_ERR_EN`, `NON_FATAL_ERR_EN`, and `FATAL_ERR_EN`), so the rest of this register's masks continue in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The only operational behavior is compile-time macro substitution. External driver code reads or writes a hardware register value, applies a `_MASK` constant to isolate or preserve bits, and applies the matching `__SHIFT` constant to pack or unpack a field.

The generated layout follows a regular pattern:

1. A register comment identifies the logical register.
2. Field `__SHIFT` macros are listed in bit-position order.
3. Matching `_MASK` macros follow in the same field order.
4. A new register comment or address-block comment starts the next group.

Runtime sequencing is implied by the PCI/PCIe hardware domains represented here, not implemented in this header. Callers may use these fields while programming bridge apertures, enabling PCI command bits, configuring PME/MSI/root-error interrupts, handling AER/DPC/RP PIO error reporting, adjusting ACS or multicast routing controls, reading slot/link status, or managing PCIe link equalization and ESM/high-speed link capability status.

## State And Data Semantics

This header owns no mutable software state. The state described by the macros lives in NBIO PCI/PCIe configuration registers for AMD GPU bridge/root-port functions.

Important state domains visible in this chunk include:

- PCI configuration identity and command/status state: vendor/device identity, class/revision, I/O and memory space enables, bus mastering, parity/SERR controls, interrupt disable, capability-list presence, and detected error bits.
- PCI bridge routing state: primary/secondary/subordinate bus numbers, I/O base/limit, memory and prefetchable memory windows, upper address pieces, and secondary status/bridge controls.
- PCIe device/link/slot/root state: payload and read request sizes, relaxed ordering, no-snoop, extended tag, link speeds and widths, retraining, slot hotplug/presence/power indicators, root error enables, PME request IDs, and bandwidth notification state.
- Power-management state: PCI power state, PME enable/status, data select/scale, bus power enable, auxiliary-current capability, and L1 PM substate capability/control fields.
- Interrupt and capability metadata: MSI address/data/control fields, subsystem ID capability, MSI map capability, vendor-specific capability headers/data, capability IDs/versions/next pointers, and device serial-number words.
- Error containment and diagnostics state: AER uncorrectable/correctable status, masks and severities, ECRC controls, AER header/TLP prefix logs, DPC trigger/reason/status/control, RP PIO masks/severity/system-error/exception selection, and PIO header/prefix logs.
- PCIe fabric feature state: virtual channels, VC arbitration tables, ACS controls, multicast address/blocking/overlay controls, per-lane equalization controls, ESM capability bitmaps, 16 GT/s and 32 GT/s link equalization/modified-TS/precoding/no-equalization-needed state.

Many fields represent status or capability bits rather than writeable controls. Some status fields are likely sticky or write-one-to-clear in hardware, and some control/mask/severity fields affect interrupt or error-propagation behavior. This chunk does not encode access mode, reset value, legal enumerations, reserved-bit preservation rules, or required programming order; those details must come from hardware documentation, generated address headers, and the AMDGPU call sites.

## Dependencies

The direct language dependency is only the C preprocessor. The constants become useful when paired with:

- The matching NBIO 7.7.0 register address header that defines offsets or indexed addresses for `BIFPLR2_2_*`, `BIFPLR3_2_*`, and `BIFPLR4_2_*` registers.
- AMDGPU NBIO/SOC15 register access helpers that read and write PCIe configuration or NBIO register spaces.
- Generic or AMD-local bitfield helper patterns that combine a field mask and shift, such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or equivalent macros.
- PCI/PCIe architectural semantics for standard configuration space, PCIe capabilities, MSI, PME, AER, ACS, VC, multicast, L1 substates, DPC, RP PIO, ESM, and 16/32 GT/s link training behavior.

This chunk also depends structurally on neighboring chunks because the source file is one very large generated header. The BIFPLR blocks are repeated and prefix-sensitive; correctness depends on matching the right register-address macro with the same `BIFPLR*_2` mask/shift prefix.

## Risks

- The chunk starts mid-register. `BIFPLR2_2_PCIE_ESM_CAP_5` comments, shifts, and earlier masks are above line 125644, so this slice only shows the final `ESM_21P*` masks.
- The chunk ends mid-register. `BIFPLR4_2_DEVICE_CNTL` masks continue after line 128040, so this slice does not include masks for `USR_REPORT_EN`, `RELAXED_ORD_EN`, `MAX_PAYLOAD_SIZE`, `EXTENDED_TAG_EN`, `PHANTOM_FUNC_EN`, `AUX_POWER_PM_EN`, `NO_SNOOP_EN`, `MAX_READ_REQUEST_SIZE`, or `BRIDGE_CFG_RETRY_EN`.
- The `BIFPLR2_2`, `BIFPLR3_2`, and `BIFPLR4_2` blocks are highly repetitive. C macros provide no type safety, so a caller can accidentally combine a `BIFPLR3_2` field mask with a `BIFPLR4_2` register address or use a field from a similar but non-identical register.
- Error status, mask, severity, system-error, and exception registers use adjacent names. AER/DPC/RP PIO code must distinguish status-clearing values from masking or severity-programming values.
- Bridge aperture and PCI command fields are routing- and security-sensitive. Incorrect bus-number, I/O window, memory window, bus-master, memory-space, or I/O-space programming can break enumeration or expose unintended address ranges.
- Link equalization, ESM, 16 GT/s, and 32 GT/s fields are timing-sensitive hardware controls/status indicators. Using masks outside the expected hardware sequence can cause link training failures or misleading diagnostics.
- Capability-list and enhanced-capability fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` are layout metadata. Treating them as ordinary writeable controls would be incorrect unless hardware documentation explicitly allows writes.
- Reserved-bit requirements are not expressed by these macros. Read/modify/write call sites must preserve reserved bits and avoid assuming a full-width mask is safe to write merely because it is defined here.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIFPLR2_2_PCIE_ESM_CAP_5`, including its register comment and shift macros, is above line 125644.
- Previous chunks likely contain the earlier `BIFPLR2_2` PCI/PCIe capability fields needed to understand the full generated block before the ESM and high-speed link tail shown here.
- Next chunk: the rest of `BIFPLR4_2_DEVICE_CNTL` and later `BIFPLR4_2` device/link/slot/root/capability groups continue after line 128040.
- Register address definitions are outside this mask header slice; without them, this report cannot map these masks to offsets or identify the exact access path for each hardware register.
- Runtime users and required sequencing are outside this chunk. AER clearing, DPC handling, RP PIO reporting, MSI/PME setup, bridge aperture programming, ACS/multicast enablement, L1 PM substate setup, and link equalization/ESM handling must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.


### chunk_8becbf29fd4b_0054 lines 128041-130446

# Chunk Research: chunk_8becbf29fd4b_0054

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 128041-130446

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped by generated `//<register>` comments. There are no functions, structs, enums, runtime branches, loops, variables, or direct hardware reads/writes in this line range.

The slice covers 2,406 source lines and contains 2,178 `#define` lines: 1,090 shift constants and 1,126 mask constants. It starts in the middle of `BIFPLR4_2_DEVICE_CNTL`, covers the remaining and extended PCIe capability surface for `BIFPLR4_2`, then switches at line 129730 into `addressBlock: nbio_pcie1_bifplr0_cfgdecp`. From there it defines compact PCI bridge/root-port capability groups for `BIFPLR0_3`, `BIFPLR1_3`, `BIFPLR2_3`, and `BIFPLR3_3`, and begins `BIFPLR4_3` before ending inside `BIFPLR4_3_SLOT_CAP`.

## APIs And Macro Surface

The exported API is a flat C macro namespace consumed by AMDGPU NBIO/PCIe register access code and generated register helpers:

- `BIFPLR4_2_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR4_2_<REGISTER>__<FIELD>_MASK` describe bit positions and raw masks for the tail of PCIe root-port/function 4 instance 2 configuration fields.
- `BIFPLR0_3_...` through `BIFPLR4_3_...` describe equivalent PCI bridge/root-port fields for the `nbio_pcie1_bifplr*_cfgdecp` address blocks.
- `//BIFPLR...` comments name the register whose field macros follow; `// addressBlock:` comments mark generated register address-block boundaries. These comments do not emit C symbols.

The `BIFPLR4_2` portion includes:

- Tail `DEVICE_CNTL` masks, then `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, and `ROOT_STATUS`.
- PCIe extended capability groups for `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI, SSID, MSI map, vendor-specific capability, virtual-channel capability/control/status, VC0/VC1 resource capability/control/status, and device serial number fields.
- Advanced Error Reporting fields: uncorrectable status/mask/severity, correctable status/mask, AER capability/control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- Secondary PCIe capability fields including link control 3, lane error status, and per-lane 8 GT/s equalization controls for lanes 0-15.
- ACS capability/control, Multicast capability/control/address/receive/block/overlay BAR fields, L1 PM substate capability/control fields, DPC capability/control/status/error-source fields, root-port PIO status/mask/severity/system-error/exception fields, and PIO header/prefix logs.
- ESM capability list, headers, status, control, and large ESM support bitmaps across `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, representing supported signaling/data-rate points.
- 16 GT/s and 32 GT/s link capability/control/status fields, including equalization completion phases, link equalization request, modified TS usage, transmitter precoding, and no-equalization-needed indications.

The `BIFPLR0_3`, `BIFPLR1_3`, `BIFPLR2_3`, and `BIFPLR3_3` portions are repeated compact bridge-window groups. Each defines fields for:

- `SUB_BUS_NUMBER_LATENCY`: primary, secondary, subordinate bus number, and secondary latency timer fields.
- `IO_BASE_LIMIT`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, `PREF_BASE_UPPER`, `PREF_LIMIT_UPPER`, and `IO_BASE_LIMIT_HI`: downstream I/O, memory, and prefetchable memory aperture fields.
- `SECONDARY_STATUS`: PCI bridge error/status bits such as parity, target abort, master abort, system error, and DEVSEL timing.
- `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`: hotplug/slot presence, indicator, power controller, interlock, in-band presence-detect, and reserved slot-2 fields.
- `SSID_CAP_LIST` and `SSID_CAP`: capability-list metadata and subsystem vendor/device ID fields.

The visible `BIFPLR4_3` portion starts the same compact bridge group with bus numbering, I/O/memory/prefetchable windows, secondary status, and the beginning of `SLOT_CAP`.

## Control Flow

There is no runtime control flow in this chunk. The operational pattern is compile-time macro substitution:

1. A register comment identifies the register group.
2. Field `__SHIFT` macros appear in bit-position order.
3. Matching `_MASK` macros follow in the same field order.
4. A new register comment starts the next register group.

Runtime sequencing is implied by the represented hardware features, not implemented here. External code reads or writes a hardware register value, masks and shifts fields with these constants, and uses register access helpers outside this header. Likely call-site workflows include PCIe link configuration, hotplug/slot status handling, root error reporting, AER status clearing or masking, ACS enablement, DPC handling, L1 PM substate setup, bridge-window programming, and link equalization diagnostics.

## State And Data Semantics

This header owns no mutable software state. The state described by the macros lives in NBIO PCI/PCIe configuration registers for AMD GPU PCIe root-port/link blocks.

Important state domains visible in this chunk include:

- PCIe device/link/slot/root state: payload and read request sizing, relaxed ordering, no-snoop, error reporting enables, PME, CRS visibility, link speed/width, retrain controls, ASPM-like power controls, slot hotplug bits, and link bandwidth notifications.
- PCIe capability metadata: standard and enhanced capability IDs, versions, next pointers, MSI, SSID, vendor-specific blocks, virtual channels, device serial numbers, ACS, multicast, L1 PM substates, DPC, ESM, and 16 GT/s or 32 GT/s capability groups.
- Error and diagnostics state: AER uncorrectable/correctable statuses, masks, severity bits, ECRC controls, root error status, error source IDs, header logs, TLP prefix logs, DPC status, root-port PIO status/mask/severity/system-error/exception fields, and PIO logs.
- Link training and equalization state: 8 GT/s per-lane downstream/upstream port numbers and transmit presets, 16 GT/s phase completion flags, and 32 GT/s modified TS and transmitter precoding status/control bits.
- Bridge routing state for `BIFPLR*_3`: primary/secondary/subordinate buses, I/O windows, memory windows, prefetchable windows including upper 32-bit ranges, and secondary status/error bits.
- Slot state for each compact bridge block: capability flags, interrupt enables, attention/power indicator controls, power-controller control, electromechanical interlock, presence detect, hotplug, data-link-state change, and in-band presence-detect disable.

Many fields represent status, sticky error status, interrupt enables, mask bits, capability constants, write-one-to-clear status, or control bits. This chunk does not encode reset values, access permissions, write-one-to-clear behavior, reserved-bit preservation rules, legal field values, or required hardware programming order.

## Dependencies

The direct language dependency is only the C preprocessor. The constants become useful when paired with:

- The matching NBIO 7.7.0 register address header that defines offsets or indexed addresses for the same `BIFPLR4_2` and `BIFPLR*_3` register names.
- AMDGPU/SOC15/NBIO register access helpers that read or write NBIO and PCIe configuration spaces.
- AMDGPU bitfield helper idioms such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or local equivalents that combine a register value with a `*_MASK` and `__SHIFT`.
- PCI/PCIe architectural semantics for device/link/slot/root capabilities, MSI, AER, ACS, VC, multicast, L1 PM substates, DPC, ESM, bridge apertures, and link equalization.

The chunk also depends structurally on adjacent chunks because this generated header is split through long repeated register blocks. The macro names here assume that the register address macros and neighboring field definitions remain aligned with the same generated register model.

## Risks

- The chunk starts mid-register. `BIFPLR4_2_DEVICE_CNTL` register comment and all `__SHIFT` definitions are above line 128041; this slice begins with only the later `_MASK` definitions for that register.
- The chunk ends mid-register. `BIFPLR4_3_SLOT_CAP` continues after line 130446 with additional mask definitions, so the visible slice alone does not contain the complete slot capability register group.
- The repeated `BIFPLR0_3` through `BIFPLR4_3` blocks are visually similar and differ mainly by prefix. C macros provide no type safety, so code can accidentally combine one block's mask with another block's register address.
- AER, DPC, root-port PIO, and secondary status fields mix status, mask, severity, clear, and reporting-control concepts in adjacent macro names. Confusing these can suppress faults, misclassify errors, or clear diagnostics unexpectedly.
- Bridge aperture fields are routing-sensitive. Incorrect bus-number, I/O base/limit, memory base/limit, or prefetchable-window programming can break enumeration or expose unintended downstream address ranges.
- Link training, ESM, 16 GT/s, and 32 GT/s equalization fields are timing- and sequence-sensitive. The masks do not document required handshakes, polling conditions, or hardware errata.
- Slot and PME/interrupt control fields can affect interrupt delivery. Incorrect enable/disable or clear sequencing may lose hotplug/error events or create repeated interrupts.
- Capability-list and enhanced capability fields are layout metadata; treating `CAP_ID`, `CAP_VER`, or `NEXT_PTR` as generic writable controls would be a misuse unless a hardware-specific path explicitly allows it.
- Reserved fields and full-width log fields lack access-mode annotations in this header. Read/modify/write users must preserve reserved bits and follow hardware-defined side effects outside this chunk.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `BIFPLR4_2_DEVICE_CNTL`, including its register comment and shift definitions, is above line 128041.
- Next chunk: the rest of `BIFPLR4_3_SLOT_CAP`, followed by likely `BIFPLR4_3_SLOT_CNTL`, `SLOT_STATUS`, slot-2, and SSID fields, continues after line 130446.
- Earlier chunks are needed to reconstruct the beginning of the `BIFPLR4_2` PCIe/root-port configuration block before `DEVICE_CNTL`.
- Later chunks are needed to confirm whether `BIFPLR4_3` completes the same compact bridge register pattern as `BIFPLR0_3` through `BIFPLR3_3`.
- Register address macros are outside this mask-header slice, so this report cannot map field groups to exact register offsets or direct/indirect access paths.
- Runtime users and sequencing are outside this chunk. AER clearing, DPC handling, PIO logging, ACS setup, L1 PM substate programming, ESM/link equalization, and bridge-window setup must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.


### chunk_43814b6edb57_0055 lines 130447-132856

# Chunk Research: chunk_43814b6edb57_0055

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 130447-132856

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped by generated `//<register>` comments. There are no functions, structs, enums, variables, branches, loops, or direct hardware accesses in this range.

The slice covers 2,410 source lines, including 2,172 `#define` lines and 236 generated comment lines. It starts inside the mask half of `BIFPLR4_3_SLOT_CAP`, completes the remaining `BIFPLR4_3` slot and subsystem-ID capability fields, then switches at line 130525 to `addressBlock: nbio_pcie1_bifplr5_cfgdecp`. Most of the chunk describes the `BIFPLR5_1` PCI/PCIe configuration and enhanced capability register field surface. It ends inside `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL`, before that register's final `MARGIN_PAYLOAD_MASK` and before lane 15 margining status.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU register access code and generated register helpers:

- `BIFPLR4_3_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR4_3_<REGISTER>__<FIELD>_MASK` define bit positions and raw masks for the tail of a previous PCIe port/logical-root block.
- `BIFPLR5_1_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR5_1_<REGISTER>__<FIELD>_MASK` define bit positions and raw masks for the `nbio_pcie1_bifplr5_cfgdecp` address block.
- `//BIFPLR*` comments name the register whose fields follow, while the `// addressBlock:` line identifies the generated register address block. These comments do not emit C symbols.

The `BIFPLR4_3` portion visible here covers:

- Slot capability masks such as power controller, MRL sensor, attention/power indicators, hotplug flags, slot power limit value/scale, electromechanical interlock, no-command-completed support, and physical slot number.
- Slot control/status fields for hotplug, attention button, power fault, MRL sensor, presence-detect, command-completed, data-link-state change, controller/indicator control, in-band presence-detect disable, and auto slot power limit disable.
- Slot capability/control/status 2 reserved or in-band presence-detect support fields.
- Subsystem ID capability list and subsystem vendor/device ID fields.

The `BIFPLR5_1` portion includes a broad PCI bridge/root-port style configuration surface:

- Basic PCI configuration fields: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bus numbering, I/O and memory base/limit windows, prefetchable memory windows, upper base/limit fields, capability pointer, ROM base, interrupt line/pin, and bridge-specific controls.
- Capability-list entries for vendor, PMI, PCIe, MSI, SSID, MSI map, vendor-specific enhanced capability, virtual channel, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, ESM, Data Link Feature, PCIe PHY 16 GT/s, and PCIe margining.
- Power management and interrupt fields: PMI capability/status-control, MSI enable/multi-message/address/data fields, subsystem IDs, MSI map controls, PME/root controls, and slot/hotplug controls.
- PCIe device/link/slot/root fields: device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, device/link/slot 2 fields, target link speeds, link retraining, bandwidth notification, completion timeout, atomic operations, LTR, OBFF, IDO, emergency power reduction, and in-band presence-detect related bits.
- Virtual channel fields for VC port capabilities, VC arbitration controls/status, and VC0/VC1 resource capabilities, controls, and negotiation status.
- Advanced Error Reporting fields: uncorrectable and correctable error status/mask/severity, ECRC controls, first error pointer, header logs, root error commands/status/source IDs, TLP prefix logs, and downstream port containment/root-port PIO error reporting fields.
- PCIe secondary/enhanced feature fields: link control 3, lane error status, per-lane 8 GT/s equalization controls for lanes 0-15, ACS capability/control, multicast controls and address windows, L1 PM substate capability/control, DPC status/source, ESM capability/control/rate bitmaps, DLF capability/status, PHY 16 GT/s link/parity/equalization fields, and margining port/lane controls/status for lanes 0-15.

## Control Flow

There is no runtime control flow in this chunk. The only operational behavior is compile-time macro substitution. External driver code reads or writes a register value, combines it with a `_MASK`, and uses the matching `__SHIFT` to pack or extract a field.

The generated layout is regular:

1. A register comment identifies the field group.
2. Field `__SHIFT` macros appear in bit-position order.
3. Matching `_MASK` macros follow in the same field order.
4. A new register comment starts the next register group.

Runtime sequencing is implied by the represented hardware features, not implemented here. Outside code may use these fields while configuring PCI bridge apertures, enabling bus mastering or interrupts, programming PCIe link state, managing hotplug and PME, setting MSI message state, enabling ACS or virtual channels, configuring L1 substate/DLF/DPC/ESM features, handling AER status and logs, training/equalizing PCIe lanes, or driving PCIe margining.

## State And Data Semantics

This header owns no mutable software state. The state described by the macros lives in NBIO PCI/PCIe configuration registers for AMD GPU PCIe bridge/root-port logic.

Important state domains visible in this chunk include:

- PCI identity and command state: vendor/device IDs, class/revision fields, I/O and memory access enable, bus master enable, parity/SERR behavior, interrupt disable, and status/error flags.
- Bridge routing state: primary/secondary/subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable memory windows, upper address components, ROM enable/base address, bridge-control behavior, and extension controls.
- PCIe device/link/slot/root state: payload/read-request sizing, relaxed ordering, no-snoop, error-reporting enables, link speed/width, retraining, clock/power-management controls, slot hotplug indicators/status, root PME/error controls, and capability metadata.
- Interrupt and power-management state: PMI support/status/control, PME enable/status, MSI enable/multi-message/address/data fields, extended MSI data fields, subsystem IDs, and MSI mapping.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, ECRC controls, header/TLP-prefix logs, root error command/status/source IDs, DPC trigger and RP PIO status/mask/severity/system-error/exception controls.
- PCIe feature-extension state: virtual channel negotiation, ACS permissions and redirection controls, multicast address/block/overlay registers, L1 PM substate timers, DLF exchange, ESM supported-rate bitmaps from 8.0G through higher rates, 16 GT/s PHY equalization/parity fields, and per-lane margining controls/status.

Many fields represent hardware status bits, sticky error state, interrupt enables, masks, capability constants, or write-one-to-clear style status. The macros do not encode access mode, reset value, legal enumerations, reserved-bit requirements, side effects, or sequencing constraints.

## Dependencies

The direct language dependency is only the C preprocessor. These constants become useful when paired with:

- The matching NBIO 7.7.0 register address header that defines offsets or indexed addresses for `BIFPLR4_3_*` and `BIFPLR5_1_*` registers.
- AMDGPU/SOC15/NBIO register access helpers that read and write PCIe configuration or NBIO register spaces.
- Local bitfield helper patterns such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or generated equivalents that expect separate shift and mask constants.
- PCI/PCIe architectural semantics for bridges, capabilities, MSI, PMI, AER, VC, ACS, multicast, L1 PM substates, DPC, DLF, ESM, 16 GT/s PHY training, and lane margining.

This chunk also depends structurally on neighboring chunks because the source file is one large generated header. The macro names in this range assume that register address definitions, earlier field groups, and later field completions remain consistent across adjacent line ranges.

## Risks

- The chunk starts mid-register. `BIFPLR4_3_SLOT_CAP` field shifts and the first `ATTN_BUTTON_PRESENT_MASK` macro are above line 130447, so this slice alone cannot reconstruct the complete slot capability group.
- The chunk ends mid-register. `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL__LANE_15_MARGIN_PAYLOAD_MASK` and the full `BIFPLR5_1_LANE_15_MARGINING_LANE_STATUS` group continue after line 132856.
- The `BIFPLR5_1` block is highly repetitive and likely mirrors nearby `BIFPLR*` generated blocks. C macros provide no type safety, so call sites can accidentally combine the right-looking field mask with the wrong register address or port prefix.
- Error status, mask, severity, system-error, and exception fields sit near each other with similar names. AER/DPC/RP-PIO code must not confuse status-clearing masks with configuration masks or severity controls.
- Bridge aperture, bus-number, memory-enable, I/O-enable, and bus-master fields affect PCI routing and DMA exposure. Incorrect use can break enumeration or expose unintended address ranges.
- Hotplug, PME, MSI, root error, and DPC fields affect interrupt delivery. Incorrect enable/mask sequencing can lose events, report stale events, or create interrupt storms.
- Link training, equalization, ESM, DLF, 16 GT/s PHY, and margining controls are timing- and hardware-sequence sensitive. The header exposes bit positions only and does not document valid programming order.
- Capability-list `NEXT_PTR`, capability ID, version, and length fields look like normal masks but may be static metadata rather than writable controls.
- Reserved-bit and write-one-to-clear behavior is not represented. Read/modify/write call sites must preserve reserved bits and handle sticky status according to the hardware manual.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIFPLR4_3_SLOT_CAP`, including the register comment, all slot capability shift definitions, and the first capability mask, is above line 130447.
- Previous chunks likely contain the larger `BIFPLR4_3` block needed to understand how this tail maps to the rest of that PCIe port's configuration space.
- Next chunk: the end of `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL`, all `BIFPLR5_1_LANE_15_MARGINING_LANE_STATUS` fields, and any following `BIFPLR5_1` or later address-block definitions continue after line 132856.
- Register address macros are outside this mask header slice; this report cannot map fields to offsets or determine direct versus indirect access paths.
- Runtime users are outside this chunk. Exact flows for bridge-window setup, MSI/PME programming, AER/DPC handling, ACS enabling, L1 PM substates, DLF/ESM/16 GT/s training, and PCIe margining must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.


### chunk_a7468b4375e3_0056 lines 132857-135293

# Chunk Research: chunk_a7468b4375e3_0056

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 132857-135293

## Scope

This chunk is a generated bitfield-shift/mask slice from the AMD NBIO 7.7.0 register header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries.

The range begins at the final mask macro for `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL`, continues through the `BIFPLR5_1` PCIe/CCIX and 32 GT/s fields, then covers most of the root-complex config-space fields for `BIF_CFG_DEV0_RC1` and the beginning of the parallel `BIF_CFG_DEV1_RC1` block. It ends inside `BIF_CFG_DEV1_RC1_DEVICE_CNTL2`, before that register's remaining mask macros.

Within the requested lines there are 2,153 `#define` entries: 1,079 `__SHIFT` constants and 1,074 `_MASK` constants. The small imbalance is caused by the chunk starting and ending mid-register group. The chunk also includes 278 register comment headers and two visible generated address-block comments: `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`.

## APIs And Data Defined

The API surface is the macro namespace exported by this generated header. Consumers use the macros with register access helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, and related SOC15 MMIO helpers.

The bitfield macro convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask at its in-register position.
- Single-bit fields use one-bit masks; multi-bit fields use contiguous masks aligned to the matching shift.

Major visible macro families include:

- `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL` and `BIFPLR5_1_LANE_15_MARGINING_LANE_STATUS` for receiver number, margin type, usage model, and payload/status fields.
- `BIFPLR5_1_PCIE_CCIX_*` for CCIX capability-list, vendor/header, ESM capability, required/optional ESM support, ESM status, and ESM control fields.
- `BIFPLR5_1_ESM_LANE_<0-15>_EQUALIZATION_CNTL_20GT` and `_25GT`, where each lane has downstream/upstream transmit-preset fields using low and high nibbles.
- `BIFPLR5_1_PCIE_CCIX_TRANS_*` and `BIFPLR5_1_LINK_*_32GT` for 32 GT/s link capability, control, and status fields such as equalization request/complete, modified TS behavior, FLIT mode support, and transmitter precoding.
- `BIF_CFG_DEV0_RC1_*` for device 0 root-complex config-space fields: vendor/device IDs, command/status, revision/class/header/BIST, BARs, bus ranges, bridge windows, interrupt/bridge controls, PM capability, PCIe capability, device/link/slot/root capabilities and controls, MSI, subsystem ID, MSI mapping, vendor-specific capability, virtual channels, device serial number, AER, secondary PCIe capability, lane equalization, ACS, data-link feature, 16 GT/s PHY capability, and lane margining for lanes 0-15.
- `BIF_CFG_DEV1_RC1_*` begins the same root-complex config-space shape for device 1 and reaches the first mask subset of `DEVICE_CNTL2`.

The `BIF_CFG_DEV0_RC1` and `BIF_CFG_DEV1_RC1` sections are strongly patterned. Many registers mirror standard PCI/PCIe config-space fields: command bits, status flags, bridge memory/prefetchable windows, link capabilities/status, slot hotplug controls/status, root PME status, completion timeout controls, ARI/atomic/LTR/OBFF fields, MSI control/data, AER status/mask/severity, ACS capability/control, and lane equalization/margining registers.

## Control Flow

There is no local runtime control flow. The file is included into NBIO C code, and the macros participate in compile-time construction of register field operations.

The typical downstream flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio_7_7_0_offset.h` and this `nbio_7_7_0_sh_mask.h`.
2. Code reads a NBIO register through SOC15 helpers such as `RREG32_SOC15`, `RREG32_PCIE_PORT`, or an offset computed from `SOC15_REG_OFFSET`.
3. Helper macros paste or reference the register and field names to apply `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
4. The resulting value is used to test status bits, extract field values, or update a field before writing the register back.

This chunk therefore affects control flow indirectly. If a field mask or shift is wrong, callers may take the wrong branch after a status read or program the wrong hardware field during PCIe/NBIO setup.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit positions for hardware and PCIe configuration state owned by the NBIO block.

Visible state described by these macros includes:

- CCIX ESM support, current data rate, calibration-complete state, calibration trigger, enable, timeout selections, link reach target, retimer presence, and compliance mode.
- Per-lane ESM transmit preset state for 20 GT/s and 25 GT/s operation.
- PCIe 32 GT/s capability, control, and status state, including supported link speeds, FLIT support, equalization state, modified training sequence behavior, and transmitter precoding request/status.
- Root-complex config state for device 0 and device 1: PCI command/status bits, class/revision/header information, bridge bus/window registers, PM control/status, PCIe device/link/slot/root capabilities, MSI programming, virtual-channel resource controls, AER error status/masking/severity, secondary capability controls, lane equalization, ACS controls, data-link feature controls/status, 16 GT/s PHY/lane controls, and lane margining controls/status.

Most `*_STATUS` and `*_CAP` fields are read-oriented from a software perspective, while `*_CNTL`, `*_COMMAND`, mask, severity, MSI, bridge-window, and capability-control fields are commonly used for read-modify-write programming. The header does not encode access permissions; consumers must know which hardware fields are writeable, sticky, write-one-to-clear, or read-only.

## Dependencies

- Direct in-tree consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header along with the matching offset header.
- Matching register-offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk supplies field shifts/masks but not register addresses.
- Register access and field manipulation depend on AMDGPU/SOC15 helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- The macro names must match the register names used by `nbio_v7_7.c` and any generated register tables. The field helpers rely on exact token spelling, including the register prefix, field name, and `__SHIFT`/`_MASK` suffix forms.
- Hardware semantics come from the NBIO 7.7.0 register database and PCIe/CCIX specifications. This header records positions, not meaning beyond symbolic field names.

## Risks And Invariants

- The main invariant is generated bitfield fidelity. Any manual change to a numeric mask or shift can silently corrupt PCIe/NBIO register programming.
- Shift and mask definitions must stay paired. This requested range starts at a lone `LANE_15_MARGIN_PAYLOAD_MASK` whose matching shifts and other masks are in the previous chunk, and it ends before several `BIF_CFG_DEV1_RC1_DEVICE_CNTL2` masks.
- Multi-bit masks must remain aligned with their shifts. Examples include CCIX cap-list pointers, link-speed vectors, bridge-window bases/limits, slot power/physical slot fields, MSI vector fields, VC arbitration tables, AER status sets, and PCIe link/lane equalization nibbles.
- Repeated lane and device blocks are copy-pattern heavy. A lane number, device number, or speed suffix typo can compile while targeting a different field than intended.
- `BIF_CFG_DEV0_RC1` and `BIF_CFG_DEV1_RC1` share many field layouts, but they are separate macro namespaces. Consumers should not assume one device's macros can be substituted for the other without checking the matching offset/register name.
- Several config-space fields may have special write behavior outside the header, especially status, interrupt, AER, hotplug, and margining fields. A mask that identifies a bit is not proof that normal read-modify-write is safe for that bit.
- This header is generated and very large. Formatting-only regeneration can still affect consumers if macro spelling, suffix conventions, or line continuations change.

## Unresolved Cross-Chunk References

- Lines before 132857 contain the rest of `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL`, including its shift macros and earlier masks.
- Lines after 135293 contain the remaining `BIF_CFG_DEV1_RC1_DEVICE_CNTL2` masks, followed by later `BIF_CFG_DEV1_RC1` PCIe capability, MSI, AER, ACS, equalization, and margining definitions.
- The offset header is required to map these bitfields to actual register addresses; this chunk alone cannot identify MMIO offsets.
- The executable call sites in `nbio_v7_7.c` and related AMDGPU helpers determine which fields are actually read or written on this ASIC.
- The authoritative generator/source database for NBIO 7.7.0 is not present in this chunk, so field intent, reset values, write semantics, and PCIe/CCIX compliance details remain external.


### chunk_c4817ebaa841_0057 lines 135294-137728

# Chunk Research: chunk_c4817ebaa841_0057

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 135294-137728

## Scope

This chunk is a slice of the generated NBIO 7.7.0 register field shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in the requested range.

The range contains 2,141 `#define` entries: 1,068 `__SHIFT` constants and 1,073 `_MASK` constants. The dominant naming pattern is `REGISTER__FIELD__SHIFT` for the low bit position and `REGISTER__FIELD_MASK` for the field mask. These macros are the field-layout side of the NBIO/BIF register API; matching register address macros live in `nbio_7_7_0_offset.h`.

## APIs And Data Defined

The chunk exports PCIe/BIF configuration-space field metadata for two root-complex device instances:

- It starts inside `BIF_CFG_DEV1_RC1_DEVICE_CNTL2`, providing the trailing masks for ID-based ordering completion, LTR, emergency power reduction request, 10-bit tag requester enable, OBFF enable, and end-to-end TLP prefix blocking.
- It continues through the remainder of many `BIF_CFG_DEV1_RC1_*` PCIe capability blocks: Device Status 2, Link Cap/Control/Status 2, slot capability/control/status placeholders, MSI and MSI extended data fields, SSID, MSI mapping, vendor-specific enhanced capability headers and scratch registers, virtual channel capability/control/status/resource fields, device serial number, advanced error reporting, secondary PCIe enhanced capability, per-lane 8 GT/s equalization controls for lanes 0-15, ACS, data link feature, PHY 16 GT/s capability/status/parity, per-lane 16 GT/s equalization controls for lanes 0-15, and PCIe margining capability/status plus lane margining control/status for lanes 0-15.
- At line 136396 the chunk crosses an `addressBlock` marker, `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, and begins `BIF_CFG_DEV2_RC1_*`.
- The `BIF_CFG_DEV2_RC1_*` portion repeats the PCI/PCIe root port layout from the beginning of the device configuration space: vendor/device ID, command/status, class/revision, BARs, bridge bus and window registers, bridge control, power management capability, PCIe capability registers, Device/Link/Slot/Root Capabilities and Control, Device/Link/Slot version 2 registers, MSI/SSID/MSI-map/vendor-specific/VC, AER, secondary PCIe, lane equalization, ACS, DLF, 16 GT/s PHY status/parity/equalization, and margining capability/status.
- The range ends inside `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS`; it includes both shift constants and only the `MARGINING_READY_MASK`, while `MARGINING_SOFTWARE_READY_MASK` is outside the requested line range.

These definitions are a public compile-time API for AMDGPU NBIO code and any generated tables that use exact macro token names. The visible constants describe bitfields such as PCI command enables, bridge window bases/limits, interrupt pin/line values, PCIe power management state, link width/speed, AER error status/mask/severity bits, ACS controls, DLF support, 8 GT/s and 16 GT/s equalization status, and margining controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in the header, grouped by register comments.

Typical consuming control flow is indirect:

1. NBIO code includes `nbio_7_7_0_offset.h` for `reg...` address constants and `nbio_7_7_0_sh_mask.h` for field shifts/masks.
2. Driver code reads or builds a register value using helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `REG_SET_FIELD`, or `REG_GET_FIELD`.
3. The helper token-pastes the register and field names to this header's `__SHIFT` and `_MASK` macros to encode or decode the field.

Within the visible repository search, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header and its matching offset header. That source uses the standard AMDGPU register helpers heavily, although the specific `BIF_CFG_DEV1_RC1_*` and `BIF_CFG_DEV2_RC1_*` macros in this chunk were not directly referenced by name in the limited search for this report.

## State And Data Effects

The chunk itself has no mutable state and performs no memory or MMIO access. Its constants describe hardware state that can be read or written elsewhere:

- PCI bridge configuration state: command/status bits, memory and I/O aperture base/limit fields, subordinate bus numbers, bridge control, IRQ line/pin, and ROM/BAR fields.
- PCIe link and device state: completion timeout, relaxed ordering, no-snoop, max payload/read request, link speed/width, slot/root status, link equalization, 16 GT/s status, and crosslink/DRS presence fields.
- Interrupt and identification state: MSI message control/address/data fields, subsystem IDs, serial number dwords, and MSI mapping capability bits.
- Reliability/isolation state: AER uncorrectable/correctable status, masks, severity controls, root error command/status/source ID, TLP prefix logs, ACS capability/control bits, DLF capability/status, and parity mismatch status.
- Per-lane tuning and diagnostics: 8 GT/s equalization presets/hints, 16 GT/s DSP/USP transmit presets, and lane margining control/status payload fields.

If these constants are wrong, the local header does not fail at runtime by itself; the failure appears in consumers as incorrect hardware programming or incorrect decoding of hardware-reported state.

## Dependencies

- Matching register addresses are defined in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`. Examples in the requested range correspond to `regBIF_CFG_DEV1_RC1_DEVICE_CNTL2`, `regBIF_CFG_DEV1_RC1_LINK_STATUS2`, `regBIF_CFG_DEV1_RC1_PCIE_UNCORR_ERR_STATUS`, `regBIF_CFG_DEV1_RC1_PCIE_ACS_CNTL`, `regBIF_CFG_DEV1_RC1_MARGINING_PORT_STATUS`, and their `DEV2_RC1` counterparts.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes both `nbio_7_7_0_offset.h` and `nbio_7_7_0_sh_mask.h`.
- Common AMDGPU register helpers are required to make practical use of these masks and shifts. Their token-pasting behavior depends on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- The constants are ASIC-specific generated contract data. Similar `BIF_CFG_DEV*_RC1_*` layouts also appear in other NBIO generations, but values and offsets must not be assumed interchangeable.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently set, clear, or preserve the wrong PCIe configuration bit.
- Macro names are API surface. Renaming a register or field macro can break token-pasting users even if the numeric value is unchanged.
- Repeated instance blocks must remain aligned. `DEV1_RC1` and `DEV2_RC1` use highly parallel layouts; lane-indexed groups for lanes 0-15 also rely on consistent suffixes and field names.
- Some registers are represented as reserved full-width fields. Consumers should not infer semantic safety from a `RESERVED_MASK`; reserved fields often require hardware-specific preserve/write behavior.
- AER and ACS fields are security and reliability sensitive. Wrong masks can affect PCIe error reporting, isolation, peer-to-peer forwarding, or translated request behavior.
- The chunk starts and ends mid-register-group, so local completeness checks that expect paired shift/mask definitions must account for adjacent chunks.
- Manual edits to this generated-style header risk divergence from the hardware register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines 135275-135293 before this chunk contain the `BIF_CFG_DEV1_RC1_DEVICE_CNTL2` heading, all shift constants, and the first masks through `IDO_REQUEST_ENABLE_MASK`. This chunk starts with the remaining masks for that same register.
- Lines after 137728 complete `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS` with `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS__MARGINING_SOFTWARE_READY_MASK`, then continue into `BIF_CFG_DEV2_RC1_LANE_0_MARGINING_LANE_CNTL` and subsequent lane margining blocks.
- Earlier chunks contain the start of the `BIF_CFG_DEV1_RC1_*` device configuration-space layout, including Device Capabilities 2 immediately before `DEVICE_CNTL2`.
- Later chunks contain the rest of `DEV2_RC1` margining lane control/status groups and any subsequent NBIO register field groups plus the file closing guard.
- Absolute register addresses, base indices, default values, and programming call sites are outside this chunk.


### chunk_dde063ef77ee_0058 lines 137729-140178

# Chunk Research: chunk_dde063ef77ee_0058

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 137729-140178

## Scope

This chunk is a generated shift/mask slice for AMD NBIO 7.7.0 PCIe/NBIO configuration-space registers. It contains only C preprocessor `#define` constants and register/address-block comments. There are no functions, structs, enums, conditionals, includes, or executable statements.

The range starts on the final mask for `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS`, then covers all visible DEV2 RC1 per-lane PCIe margining control/status fields for lanes 0-15. At line 138020 it enters `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` and defines masks/shifts for a large portion of DEV0 EPF0 PCI configuration space, PCIe capabilities, enhanced capabilities, SR-IOV, lane equalization, PCIe margining, VF resizable BARs, and GPU IOV vendor-specific registers. The chunk ends at `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_VCESCH_DW5`, with VCE scheduler DWORDs 6-8 and later GFX scheduler fields immediately after the range.

Within the requested range there are 2,109 visible `#define` lines and 339 visible comment lines. The constants follow the generated convention:

- `REGISTER__FIELD__SHIFT` gives the field starting bit.
- `REGISTER__FIELD_MASK` gives the field mask, usually with an `L` suffix.
- Comment-only register labels group the generated field constants but do not create symbols by themselves.

## APIs And Data Defined

The API surface is a large set of preprocessor symbols used by AMDGPU NBIO register access code. These symbols are field layout data; matching register addresses live in `nbio_7_7_0_offset.h`.

Major visible register families include:

- DEV2 RC1 PCIe margining: `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS` tail plus `LANE_0` through `LANE_15` `MARGINING_LANE_CNTL` and `MARGINING_LANE_STATUS`. Each lane uses receiver number, margin type, usage model, and payload/status payload fields with the same bit layout.
- DEV0 EPF0 conventional PCI config header: vendor/device ID, command, status, revision/class/interface bytes, cache line, latency, header, BIST, BAR1-BAR6, CardBus CIS pointer, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, grant/latency, vendor capability list, and adapter ID write register.
- Power management and PCIe base capabilities: PMI capability/status-control, PCIe capability, device/link capability/control/status, device/link capability/control/status 2, MSI/MSI-X capability list and message address/data/mask/pending fields.
- PCIe enhanced capabilities: vendor-specific, virtual channel resources, device serial number, advanced error reporting, BAR enhanced capability, power budget, dynamic power allocation, secondary PCIe, access control services, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, data link feature, 16GT PHY, PCIe margining, VF resizable BAR, and GPU IOV vendor-specific capability blocks.
- Repeated per-lane fields: lanes 0-15 for normal equalization control, 16GT equalization control, and margining lane control/status. These repeated macros are lane-specific and are not generic aliases.
- SR-IOV and virtualization fields: SR-IOV capability/control/status and VF count/stride/device/page-size/VF BAR/migration fields; GPU IOV VSEC header, SR-IOV shadow, reset control, HVVM mailbox DWORDs, context/FB allocation, per-VF FB size/offset, UVD scheduler DWORDs, and VCE scheduler DWORDs through DW5.

Notable bitfield patterns in this chunk:

- Capability-list headers commonly expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` at shifts `0x0`, `0x10`, and `0x14` with masks `0x0000FFFFL`, `0x000F0000L`, and `0xFFF00000L`.
- PCIe lane margining control/status fields use `RECEIVER_NUMBER` at bits 0-2, `MARGIN_TYPE` at bits 3-5, `USAGE_MODEL` at bit 6, and an 8-bit payload at bits 8-15.
- VF resizable BAR control registers repeat `VF_BAR_INDEX`, `VF_BAR_TOTAL_NUM`, `VF_BAR_SIZE`, and `VF_BAR_SIZE_SUPPORTED_UPPER`.
- GPU IOV scheduler DWORD registers expose full 32-bit `DWn` fields with `0xFFFFFFFFL` masks.

## Control Flow

There is no direct runtime control flow in this chunk. Runtime behavior arises when C code includes this header with `nbio_7_7_0_offset.h` and uses AMDGPU register helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, or related NBIO access paths.

The typical consuming flow is:

1. NBIO 7.7 code includes the offset header and this shift/mask header.
2. A consumer selects a symbolic register address from `nbio_7_7_0_offset.h`.
3. Field values are encoded or decoded with this chunk's `*_MASK` and `*__SHIFT` symbols, often through token-pasting helper macros.
4. The resulting value is read from or written to PCIe/NBIO configuration space or SOC15 MMIO space.

Because these are preprocessor constants, a wrong field name, shift, or mask usually still compiles if the symbol exists. The failure mode is incorrect hardware programming rather than local C control-flow failure.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It describes hardware state fields that other driver code may observe or modify.

Hardware state represented here includes:

- PCI config identity, command/status, BAR, ROM, interrupt, and capability-pointer state for DEV0 EPF0.
- PCIe link/device control and status, including maximum payload/read request, error reporting enables, relaxed ordering/no-snoop, link speed/width, ASPM-related controls, retrain/disable controls, slot clock/link training status, and second-generation device/link feature bits.
- Error handling and diagnostics through AER uncorrectable/correctable status, masks, severity, first-error pointer, header logs, and TLP prefix logs.
- MSI and MSI-X address/data/mask/pending state.
- Virtual channel, DPA, DLF, ACS, ATS, PASID, multicast, LTR, ARI, SR-IOV, and VF BAR/resource state.
- Lane training, equalization, 16GT equalization/parity status, and PCIe lane margining controls/status for lanes 0-15.
- GPU IOV state, including VSEC metadata, SR-IOV shadow VF enable/number, soft PF FLR control, HVVM mailbox transmit/receive bits, context layout, total/per-VF frame-buffer allocation, and scheduler payload DWORDs for UVD and VCE.

Field names ending in `STATUS`, `CAP`, `READY`, `VALID`, `ACK`, `PENDING`, `SUPPORTED`, `VERSION`, or `LOG` are likely status/capability/logging fields by naming, while names ending in `CNTL`, `CONTROL`, `COMMAND`, `MASK`, `ENABLE`, `EN`, `BASE_ADDR`, `SIZE`, `OFFSET`, or `DATA_SELECT` are likely control/configuration fields. This chunk alone does not encode access permissions, reset values, write-one-to-clear behavior, or required sequencing.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes both `nbio/nbio_7_7_0_offset.h` and `nbio/nbio_7_7_0_sh_mask.h`, making this header part of the NBIO 7.7 driver API.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies matching `reg...` addresses and base indexes, for example the DEV2 RC1 lane margining registers and GPU IOV mailbox registers.
- AMDGPU register helper macros outside this chunk provide the actual field composition and MMIO/config-space access behavior.
- Similar definitions exist in other NBIO ASIC versions such as `nbio_7_2_0_sh_mask.h`, `nbio_6_1_sh_mask.h`, and `nbio_4_3_0_sh_mask.h`; those may be useful for cross-version comparison but must not be treated as authoritative for NBIO 7.7.0.
- The authoritative source for these generated constants is likely an ASIC register database or generator outside this repository. This header is a generated contract, not hand-written logic.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any change to a shift or mask can silently corrupt packed PCIe/NBIO fields while leaving the code buildable.
- The range has repeated lane and BAR structures. Search/replace edits can accidentally target lane 10 when lane 1 was intended, or BAR6 when BAR1 was intended, because names differ only by embedded digits.
- Some field names include `_MASK` as part of the register field name, such as AER mask registers, while the generated suffix also ends in `_MASK`. Consumers must distinguish the register's semantic field name from the generated mask suffix.
- PCIe status and AER fields may have write-one-to-clear or hardware-updated semantics in real hardware, but this header does not show that. Consumers should preserve unrelated bits and follow PCIe/NBIO sequencing rules from driver code or hardware documentation.
- SR-IOV and GPU IOV fields affect VF enumeration, BAR sizing, mailbox handshakes, soft PF reset, and frame-buffer partitioning. Misprogramming these fields can affect virtualization isolation or VF visibility.
- The GPU IOV HVVM mailbox has paired transmit/receive valid/ack bits per VF. Incorrect bit selection can acknowledge or signal the wrong VF because DW1 packs two bits per VF across VFs 0-15.
- Full-width scheduler DWORD fields (`UVDSCH_DW*`, `VCESCH_DW*`) have no subfield structure here. Any interpretation of their payload is unresolved in this header and must come from the GPU IOV protocol or driver consumers.
- The chunk starts and ends on partial structures. Chunk-local completeness checks must account for neighboring chunks before flagging missing register comments or continuation fields.

## Unresolved Cross-Chunk References

- Lines 137725-137728 immediately before this chunk define the `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS` comment and the `MARGINING_READY`/`MARGINING_SOFTWARE_READY` shifts plus the `MARGINING_READY_MASK`; this chunk only contains the final `MARGINING_SOFTWARE_READY_MASK`.
- Earlier chunks define the start of the DEV2 RC1 PCIe margining enhanced capability and port capability fields before the lane 0-15 control/status blocks visible here.
- Lines after 140178 continue the GPU IOV VCE scheduler with `VCESCH_DW6` through `VCESCH_DW8`, then define `GFXSCH_DW0` through `GFXSCH_DW8`, and then enter the next address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`.
- Absolute register addresses, base indexes, and address-space distinctions are outside this chunk and require `nbio_7_7_0_offset.h`.
- Access attributes, reset values, write-clear behavior, hardware sequencing, and GPU IOV scheduler payload formats are not encoded in this chunk.


### chunk_c519694e6db0_0059 lines 140179-142644

# Chunk Research: chunk_c519694e6db0_0059

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 140179-142644

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register field header. It contains C preprocessor constants for bit shifts and masks; it does not define functions, structs, executable logic, or storage. The visible range begins mid-table in the `BIF_CFG_DEV0_EPF0_1` GPUIOV vendor-specific capability area, covers a complete `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` address block, and then starts the next `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` block through the `PCIE_UNCORR_ERR_STATUS` comment.

## APIs And Macro Surface

The public API exposed by this slice is the set of `#define` names consumed by register access code. Each register field is represented by a `...__FIELD__SHIFT` constant and a matching `...__FIELD_MASK` constant. These macros are intended to be paired with register addresses from the matching `nbio_7_7_0_offset.h` header and with common AMDGPU bitfield helpers.

At the start, lines 140179-140214 finish part of the EPF0 GPUIOV vendor-specific header layout:

- `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_VCESCH_DW6` through `DW8`
- `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFXSCH_DW0` through `DW8`

All of these expose a single full-width `DWn` field at shift `0x0` with mask `0xFFFFFFFFL`.

Lines 140217-142057 define the EPF1 PCIe configuration/capability field macros. The visible register groups include:

- Standard PCI config header fields: vendor/device IDs, command, status, revision, class, cache line, latency, header type, BIST, BAR1-BAR6, CardBus CIS pointer, subsystem adapter IDs, ROM BAR, interrupt line/pin, min grant, and max latency.
- Conventional capability list entries: vendor capability, power-management capability/status-control, PCIe capability, MSI, and MSI-X.
- PCIe device/link capability and control/status registers: `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe 2.0-style `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X programming fields: MSI enable/multiple-message controls, 32-bit and 64-bit message address/data fields, mask and pending fields, MSI-X table/PBA BIR and offsets.
- Extended capability headers and payloads: vendor-specific extended capability, device serial number, AER, resizable BAR, power budgeting, dynamic power allocation, secondary PCIe, ACS, ATS, PRI/page-request, PASID, multicast, LTR, ARI, SR-IOV, data-link feature, 16 GT/s PHY, margining, and VF resizable BAR.

Lines 142060-142644 begin the EPF2 PCIe config block. This chunk includes EPF2 standard header fields, PM capability fields, USB-related `SBRN`, `FLADJ`, and `DBESL_DBESLD`, PCIe device/link capability fields, MSI/MSI-X fields, SATA capability/IDP fields, vendor-specific extended capability fields, and the AER extended capability header. The range ends at the comment for `BIF_CFG_DEV0_EPF2_1_PCIE_UNCORR_ERR_STATUS`; the actual EPF2 uncorrectable error status shift/mask definitions continue in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor emits constants only. Runtime behavior is determined by other AMDGPU NBIO code that includes this header and uses the constants to compose, extract, or test register bitfields.

The logical ordering is still important: macros are grouped in hardware register order and capability-list order. For example, the EPF1 block proceeds from conventional PCI config header fields into PM/PCIe/MSI/MSI-X capabilities, then into PCIe extended capabilities and SR-IOV/VF capability fields. Code that walks PCIe capabilities or programs virtualization features depends on the matching address and field definitions being aligned across generated offset and shift/mask headers.

## State Model

The state represented here is hardware configuration and status state, not C state. Major state categories visible in the chunk are:

- PCI command/status state: I/O, memory, bus master, SERR, interrupt disable, error flags, and capability-list presence.
- BAR and ROM address state: six physical-function BAR fields and the expansion ROM base field for EPF1 and EPF2.
- PCIe link/device state: max payload/read request sizing, relaxed ordering, no-snoop, extended tags, phantom functions, link speed/width, ASPM, link training, slot clock, equalization, de-emphasis, and retrain-related status bits.
- Interrupt state: MSI/MSI-X enablement, vector count encoding, 64-bit MSI data/address support, per-vector masking, mask/pending bitmaps, MSI-X table and PBA locations.
- Error-reporting state: EPF1 AER uncorrectable/correctable status, masks, severity, header logs, TLP prefix logs, ECRC controls, and first-error pointers.
- Virtualization and isolation state: ACS, ATS, PRI/page-request, PASID, ARI, SR-IOV PF/VF counts and VF BARs, VF migration state array offset, and VF resizable BAR control.
- Link diagnostics and tuning state: secondary PCIe link control, lane error status, 16 GT/s parity/equalization fields, and per-lane margining control/status for lanes 0-15.
- Power and latency state: PM status/control, LTR capability, power budget entries, dynamic power allocation capability/status/control, and DPA per-substate allocation fields.

## Dependencies

This header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`. The macros in this chunk also depend structurally on the matching NBIO 7.7.0 offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; the shift/mask names alone do not identify register addresses.

The naming and bit layouts mirror PCI/PCIe architectural definitions for config space, extended capabilities, AER, MSI/MSI-X, ACS, ATS, PRI, PASID, ARI, SR-IOV, LTR, DPA, data-link feature, 16 GT/s PHY, margining, and resizable BAR capability blocks. Consumers are expected to understand the access width and side effects of the underlying PCI config or memory-mapped register path.

## Risks

- Because this is generated hardware-definition material, manual edits are high risk. A one-bit shift or mask error can silently misprogram PCIe capabilities, interrupts, SR-IOV, ATS/PASID, or error reporting.
- This chunk contains repeated, similarly named EPF1 and EPF2 fields. Copy/paste or search/replace mistakes can easily target the wrong endpoint function prefix.
- Several fields represent write-one-to-clear or hardware-latched status in PCIe/AER-style registers. The header does not encode access semantics, so call sites must know whether reads, writes, and read-modify-write sequences are safe.
- Full-width `0xFFFFFFFFL` masks rely on expected integer widths and unsigned behavior in downstream use. Existing AMDGPU helpers usually handle this pattern, but ad hoc signed arithmetic would be risky.
- The chunk begins and ends inside larger logical tables. Treating this range as complete for EPF0 GPUIOV or EPF2 AER would omit adjacent fields.

## Unresolved Cross-Chunk References

- EPF0 GPUIOV VCESCH `DW0-DW5`, UVDSCH fields, and surrounding vendor-specific capability headers precede line 140179.
- EPF1 address definitions live outside this file in the offset header; this chunk supplies only field shifts and masks.
- EPF2 continues after line 142644 with the actual `BIF_CFG_DEV0_EPF2_1_PCIE_UNCORR_ERR_STATUS` field definitions and the rest of the EPF2 AER/extended capability layout.
- Any generated defaults for NBIO 7.7.0 are not visible in this chunk; only shift/mask definitions are present here.


### chunk_554a91db7ef5_0060 lines 142645-145094

# Chunk Research: chunk_554a91db7ef5_0060

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 142645-145094

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register shift/mask header slice. It contains only C preprocessor `#define` constants plus register/address-block comments. There are no functions, structs, enums, inline helpers, conditionals, loops, or executable statements.

Within the requested 2,450 lines, there are 2,134 visible `#define` lines and 310 visible `//` comment lines. The range starts inside `BIF_CFG_DEV0_EPF2_1_PCIE_UNCORR_ERR_STATUS`, covers the remainder of the visible EPF2 PCIe advanced capability definitions, all visible `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, nearly all visible `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, and ends inside `BIF_CFG_DEV0_EPF5_1_COMMAND`.

Major register families visible in this chunk include:

- EPF2 PCIe AER fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, TLP prefix logs, resizable BAR capability/control, power budget, DPA, ACS, PASID, and ARI fields.
- Complete EPF3 PCI configuration-space style fields: vendor/device IDs, command/status, class/revision/header/BIST, base address registers, ROM/capability/interrupt fields, vendor and adapter capabilities, power management, PCIe capability/link/device controls, MSI/MSI-X, SATA capability/index/data, vendor-specific PCIe capability, AER, BAR, power budget, DPA, ACS, PASID, and ARI fields.
- EPF4 repeats the same broad field set as EPF3 through `PCIE_ARI_CNTL`.
- EPF5 begins at the final boundary with vendor ID, device ID, and the first six `COMMAND` shift definitions.

## APIs

The API surface is a collection of preprocessor symbols used by register access code. Each symbol encodes the endpoint function, register, field, and constant kind:

- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>__SHIFT` gives the starting bit offset.
- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>_MASK` gives the bit mask, usually with an `L` suffix.
- Register comments such as `//BIF_CFG_DEV0_EPF4_1_PCIE_ACS_CAP` delimit generated field groups.
- Address-block comments identify endpoint-function blocks, for example `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, `...epf4...`, and `...epf5...`.

The constants describe PCI/PCIe configuration fields rather than callable APIs. Representative fields include command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`), status bits (`INT_STATUS`, `CAP_LIST`, error status flags), PCIe device/link capability and control fields, MSI/MSI-X table fields, AER error classification fields, full-width header/prefix log dwords, BAR sizing/index fields, and virtualization/isolation capabilities such as ACS, PASID, and ARI.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and mirrors a generated register database:

1. Finish EPF2 advanced PCIe error and extended capability field definitions.
2. Enter the EPF3 address block and define standard PCI configuration header fields.
3. Continue EPF3 through PM, PCIe, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power, DPA, ACS, PASID, and ARI extended capabilities.
4. Repeat the same pattern for EPF4.
5. Start EPF5 and stop partway through its `COMMAND` register.

Consumer control flow lives outside this header. Typical driver code includes this mask header with `nbio_7_7_0_offset.h`, reads or writes a register through AMDGPU MMIO/config helpers, and uses these masks/shifts to encode or decode packed bitfields.

## State

The chunk stores no software state. It defines constants that describe hardware register state in NBIO PCIe endpoint-function configuration spaces.

Visible state categories include:

- PCI command/status state: I/O, memory, bus mastering, parity/SERR, fast back-to-back, interrupt-disable, capability-list, target/master abort, and parity/system-error indication fields.
- Device identity and layout state: vendor/device IDs, revision/class code, cache line, latency, header type, BIST, BARs, ROM BAR, capability pointers, subsystem/adapter IDs, and interrupt line/pin fields.
- PCIe capability state: device/link capabilities, device/link controls, device/link status, second-generation capability/control/status fields, completion timeout, atomic operations, OBFF, LTR, EETLPP, TPH, lane/speed/width indicators, and equalization-related status.
- Interrupt state: MSI and MSI-X capability lists, message control, message address/data, mask/pending fields, table and PBA BIR/offset fields.
- Error-reporting state: AER uncorrectable and correctable error status/mask/severity, ECRC generation/check controls, first-error pointer, header logs, and TLP prefix logs.
- Resource and power-management state: resizable BAR capability/control for BAR1 through BAR6, power budget data selection/data/capability, and DPA substate/latency/power-allocation fields.
- Isolation and address-translation state: ACS capability/control, PASID capability/control, and ARI capability/control fields.

Most fields are paired shift/mask definitions. Full-width log/data fields use `0xFFFFFFFFL`, 16-bit fields use masks such as `0xFFFFL`, and compact PCIe capability fields use narrow masks such as `0x0001L`, `0x0070L`, `0xFF00L`, or `0xFFF00000L`.

## Dependencies

- The matching address definitions are outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk provides field layout only.
- Direct tree usage is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio_7_7_0_offset.h` and `nbio_7_7_0_sh_mask.h`.
- Register access depends on AMDGPU NBIO/MMIO helper code outside this header. Those consumers are responsible for combining masks, shifts, register offsets, and instance/base selection correctly.
- Semantic details such as reset values, read/write permissions, write-one-to-clear behavior, side effects, and hardware sequencing are not encoded here; they come from the ASIC register database/specification and driver usage.
- EPF2, EPF3, EPF4, and EPF5 names imply endpoint-function-specific register layouts. Correct use depends on matching each mask/shift prefix with the corresponding endpoint-function register address prefix.

## Risks

- Numeric fidelity is the central invariant. A wrong shift or mask silently targets the wrong hardware bits while still compiling.
- The repeated EPF3 and EPF4 patterns are highly copy/paste-like. Consumer code can accidentally combine an EPF3 mask with an EPF4 address, or an EPF2/EPF5 boundary symbol with the wrong function, without compiler type protection.
- This chunk includes fields with control side effects by naming, including command enables, bus mastering, MSI/MSI-X enables and masks, AER masks/severity bits, ECRC controls, ACS/PASID/ARI enables, DPA controls, and BAR size/index controls. The header does not express safe update order or read-modify-write requirements.
- Error status fields and header/TLP logs likely have hardware-specific latch/clear semantics. The shift/mask constants alone do not reveal whether bits are read-only, write-one-to-clear, sticky, or destructive-on-read.
- Reserved or omitted bit ranges are implicit when no field macro is present. Whole-register writes using only visible fields must preserve unknown bits unless surrounding driver code or hardware documentation states otherwise.
- The chunk starts and ends mid-register group, so local completeness checks can falsely report missing shift/mask pairs at both boundaries.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF2_1_PCIE_UNCORR_ERR_STATUS` begins before line 142645. This chunk starts at `DLP_ERR_STATUS__SHIFT`; any register comment and earlier fields are in the previous chunk.
- Earlier EPF2 definitions, including the standard PCI header, PCIe capability, MSI/MSI-X, SATA/vendor-specific capability, and the beginning of AER, are outside this line range.
- EPF5 continues after line 145094. This chunk only includes vendor ID, device ID, and `COMMAND` shifts through `PAL_SNOOP_EN__SHIFT`; the remaining `COMMAND` shifts, all `COMMAND` masks, and later EPF5 register groups are in the next chunk.
- Address offsets, register base indexes, endpoint-function instance mapping, reset values, and access permissions require the offset header and/or external register documentation.
- A per-file merged report should reconcile this chunk with adjacent chunks to confirm complete EPF2/EPF5 boundary registers and to determine whether EPF3 and EPF4 are exact generated replicas or have any endpoint-specific differences outside the visible range.


### chunk_1f391f538394_0061 lines 145095-147541

# Chunk Research: chunk_1f391f538394_0061

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 145095-147541

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped under generated `//BIF_CFG_*` register comments and `// addressBlock:` markers. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this line range.

The slice covers PCI/PCIe configuration-space field definitions for embedded functions under `BIF_CFG_DEV0`: the tail of the `EPF5_1` command register and the remainder of the visible `EPF5_1` capability surface, a complete `EPF6_1` block, and the start of the analogous `EPF7_1` block through the first mask of `LINK_STATUS2`. The line range contains 2,144 `#define` lines: 1,074 shift constants and 1,070 mask constants. The shift/mask imbalance is expected because the chunk starts and ends inside register groups.

## APIs And Macro Surface

The exported API is a flat macro namespace consumed by AMDGPU/NBIO register access code and generated bitfield helpers:

- `BIF_CFG_DEV0_EPF5_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF5_1_<REGISTER>__<FIELD>_MASK` describe field positions and raw masks for the `DEV0_EPF5_1` PCI/PCIe config block.
- `BIF_CFG_DEV0_EPF6_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF6_1_<REGISTER>__<FIELD>_MASK` provide the same style of field metadata for the `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` address block.
- `BIF_CFG_DEV0_EPF7_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF7_1_<REGISTER>__<FIELD>_MASK` begin the equivalent metadata for the `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` address block.
- `//BIF_CFG_*` comments identify the register whose fields follow; they are documentation markers only and do not emit C symbols.

The `EPF5_1` portion starts mid-`COMMAND`, then covers standard PCI identity/configuration fields, BARs, subsystem IDs, capability pointers, interrupt line/pin, vendor and power-management capabilities, PCIe capability, device/link capability-control-status groups, MSI/MSI-X fields, SATA capability/index/data fields, vendor-specific enhanced capability fields, Advanced Error Reporting fields, BAR enhanced capabilities, power-budgeting and Dynamic Power Allocation fields, ACS, PASID, and ARI enhanced capability fields.

The `EPF6_1` portion is structurally complete in this range. It begins with `VENDOR_ID`, `DEVICE_ID`, and `COMMAND`, then repeats the same broad PCI/PCIe endpoint-function surface: basic PCI config registers, PM capability/status-control, PCIe device/link capability-control-status groups including PCIe 2.0 fields, MSI/MSI-X, SATA, vendor-specific enhanced capabilities, AER status/mask/severity/logging, BAR enhanced capabilities, power budget, DPA substates, ACS, PASID, and ARI.

The `EPF7_1` portion begins with basic PCI configuration and proceeds through PM and PCIe capability groups up to `LINK_STATUS2`. Its MSI/MSI-X, SATA, AER, BAR, power budget, DPA, ACS, PASID, ARI, and later enhanced capability definitions continue after this chunk.

## Control Flow

There is no runtime control flow in this header slice. The only operational behavior is compile-time macro substitution.

The generated pattern is regular:

1. A register comment names the logical register.
2. One or more `__SHIFT` macros define field bit positions.
3. Matching `_MASK` macros define the raw bit masks for those fields.
4. The next register comment starts another group, or an address-block comment starts another EPF instance.

Runtime control flow is created only by external users. Typical consumers read or write an NBIO/PCIe configuration register, isolate fields with `_MASK`, shift values with `__SHIFT`, and perform read/modify/write updates through AMDGPU register helpers. These fields may be used while enabling PCI command bits, configuring BAR-like resources, reading identity/class information, handling PME/MSI/MSI-X state, programming PCIe link controls, inspecting link training/equalization status, configuring AER masks/severity, using ACS/PASID/ARI controls, or managing DPA/power-budget capabilities.

## State And Data Semantics

This chunk owns no mutable software state. It describes hardware-visible state in NBIO PCI/PCIe configuration registers.

Important state domains visible here include:

- PCI command/status and identity state: I/O, memory, bus master, SERR, interrupt-disable, capability-list, parity/error status, revision/class, header type, BIST, cache line, latency, vendor ID, device ID, and subsystem IDs.
- Resource and interrupt state: six base address registers, ROM base address, CardBus CIS pointer, capability pointer, interrupt line/pin, minimum grant, maximum latency, MSI message address/data/mask/pending fields, and MSI-X table/PBA metadata.
- Power and PM capability state: PMI capability, PME support/status, power state, data select/scale, B2/B3 support, bus-power enable, FLADJ, DBESL/DBESLD, and SATA-related capability/index/data registers.
- PCIe link/device state: device capabilities and controls, max payload/read-request size, relaxed ordering/no-snoop/phantom/extended tag controls, error reporting enables, link speed/width, ASPM-like power controls, retrain/disable/common-clock controls, negotiated link status, equalization status, DRS signaling, and PCIe 2.0 link/device fields.
- Enhanced PCIe capability state: vendor-specific capability metadata, AER uncorrectable/correctable status/mask/severity, ECRC and header-log controls, TLP prefix logs, enhanced BAR controls, power budget, DPA substate allocation, ACS source/translation/P2P controls, PASID execution/privileged-mode controls, and ARI next-function/function-group controls.

Several fields represent capability metadata or status rather than writable controls. This header does not encode access permissions, reset values, write-one-to-clear semantics, reserved-bit behavior, or sequencing requirements; those must be resolved from hardware documentation and the driver call sites.

## Dependencies

- The direct language dependency is the C preprocessor.
- These masks and shifts must be paired with the matching NBIO 7.7.0 address/offset header that defines the actual `BIF_CFG_DEV0_EPF5_1_*`, `BIF_CFG_DEV0_EPF6_1_*`, and `BIF_CFG_DEV0_EPF7_1_*` register addresses.
- Consumers generally depend on AMDGPU/NBIO/SOC15 register helpers and bitfield helper idioms such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or related generated access macros.
- Correct interpretation also depends on PCI and PCIe architectural semantics for configuration space, PM capabilities, MSI/MSI-X, PCIe capability structures, AER, ACS, PASID, ARI, DPA, and SATA capability fields.
- Neighboring chunks are structurally important because this source file is one large generated header with repeated EPF blocks; the register comments and full shift/mask pairs may be split by line-range boundaries.

## Risks And Invariants

- The chunk starts mid-register. Earlier `BIF_CFG_DEV0_EPF5_1_COMMAND` shift macros for `IO_ACCESS_EN` through `PAL_SNOOP_EN`, plus the `EPF5` address-block marker and vendor/device ID groups, are above line 145095.
- The chunk ends mid-register. Most `BIF_CFG_DEV0_EPF7_1_LINK_STATUS2` mask macros are after line 147541, and the later `EPF7_1` capabilities are outside this range.
- EPF5, EPF6, and EPF7 blocks are highly repetitive. C macros provide no type safety, so a caller can accidentally combine an `EPF5` field mask with an `EPF6` or `EPF7` register address and still compile.
- Shift and mask definitions must remain numerically paired. A wrong shift with a correct mask, or vice versa, can silently corrupt adjacent hardware fields during read/modify/write updates.
- Status, mask, severity, and control registers sit close together in the namespace, especially under AER. Confusing an error status field with a mask or severity field can lose diagnostics or change reporting policy.
- Link training, equalization, DRS, power management, and DPA fields are sequencing-sensitive in hardware even though this header only exposes bit positions. External code must preserve required ordering and reserved bits.
- Capability-list `CAP_ID`, `NEXT_PTR`, and enhanced capability header fields describe layout metadata. Treating them as ordinary mutable controls would be risky unless the hardware explicitly allows it.
- Because these are generated constants, manual edits are high risk: naming convention, EPF instance number, field suffix, and numeric mask/shift values are all part of the ABI-like macro contract used by token-pasting consumers.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `BIF_CFG_DEV0_EPF5_1_COMMAND`, including earlier shift fields, and the `EPF5` vendor/device ID definitions appear before line 145095.
- Next chunk: the remaining `BIF_CFG_DEV0_EPF7_1_LINK_STATUS2` masks, `EPF7_1` MSI/MSI-X groups, and later SATA, vendor-specific, AER, BAR, power, DPA, ACS, PASID, and ARI capability definitions continue after line 147541.
- The matching NBIO 7.7.0 register address header is outside this chunk, so this report cannot map these fields to offsets or access spaces by itself.
- Runtime users are outside the slice. Actual flows for PCI command programming, MSI/MSI-X setup, link control, AER handling, ACS/PASID/ARI enablement, and power/DPA behavior must be traced in AMDGPU NBIO/PCIe code.
- Hardware access modes, reset values, reserved-bit rules, and write-one-to-clear behavior are not represented in this generated mask header and remain external to the chunk.


### chunk_0a8a5266351d_0062 lines 147542-150003

# Chunk Research: chunk_0a8a5266351d_0062

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 147542-150003

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It exposes C preprocessor constants only; there are no functions, structs, runtime branches, or data objects. The visible API consists of `#define` names that encode register fields and their `__SHIFT` and `MASK` values for PCI configuration-space registers.

The chunk starts mid-register with `BIF_CFG_DEV0_EPF7_1_LINK_STATUS2` mask definitions, then completes the tail of the `DEV0_EPF7` endpoint/function block. It then introduces `// addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` and covers nearly the full `BIF_CFG_DEV1_EPF0_1_*` register mask surface. It ends after the first `BIF_CFG_DEV1_EPF1_1_PCIE_CAP_LIST` definitions, so the `DEV1_EPF1` block continues beyond this chunk.

## APIs And Constants

Visible exported macros follow the local generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field, typically with an `L` suffix.

Major visible register families:

- `BIF_CFG_DEV0_EPF7_1_*`: continuation of an endpoint/function register block. This chunk covers remaining `LINK_STATUS2` masks, MSI/MSI-X fields, SATA capability/IDP fields, vendor-specific capability headers, AER status/mask/severity/capability fields, header/TLP prefix logs, BAR enhanced capability fields, power budget, DPA, ACS, PASID, and ARI masks.
- `BIF_CFG_DEV1_EPF0_1_*`: a new address block for device 1 endpoint function 0. It includes basic PCI header/configuration fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BARs, ROM, interrupt, min/max latency), standard and extended capability list fields, PCIe device/link capability/control/status fields, MSI/MSI-X, SATA, vendor-specific fields, VC resources, AER, BAR sizing/control, power budget, DPA, secondary PCIe extended capabilities, per-lane equalization, ACS, PASID, LTR, ARI, DLF, 16GT PHY/link/equalization/parity fields, and lane margining control/status fields.
- `BIF_CFG_DEV1_EPF1_1_*`: beginning of the next address block for device 1 endpoint function 1. This chunk covers basic PCI header/configuration fields through `PCIE_CAP_LIST` but ends before the rest of that PCIe capability block.

Examples of specific fields surfaced in this line range include:

- PCI command and status control/status bits such as `IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `SERR_EN`, `INT_DIS`, `CAP_LIST`, abort/error status bits, and parity indicators.
- MSI/MSI-X fields such as enable bits, multi-message capability/enables, 64-bit support, table/PBA BIR and offsets, masks, pending bits, and data/address fields.
- PCIe link fields such as current link speed, negotiated width, training, slot clock configuration, data link active, bandwidth management status, target speed, compliance controls, equalization-complete/phase status, downstream component presence, and DRS received bits.
- AER fields for uncorrectable and correctable error status/masks/severity, plus header logs and TLP prefix logs.
- Capability-list triples for many extended capabilities: `CAP_ID`, `CAP_VER`, and `NEXT_PTR`.
- Resource and tuning fields for BAR sizing, VC/TC mapping, power budget data, DPA substates, ACS/PASID/ARI/LTR/DLF, 8GT/16GT lane equalization, and PCIe lane margining controls/statuses.

## Control Flow

There is no executable control flow. Inclusion-time behavior is purely preprocessor substitution. Downstream C code can include this header and use the macros to construct or decode hardware register values. The logical flow in the chunk is generated register order:

1. Finish an in-progress `DEV0_EPF7` link-status/misc capability sequence.
2. Emit all visible masks for several `DEV0_EPF7` PCIe capabilities.
3. Switch to the `DEV1_EPF0` address block at line 148102.
4. Emit standard PCI config header masks, then capability and extended capability masks for `DEV1_EPF0`.
5. Switch to the `DEV1_EPF1` address block at line 149802.
6. Begin emitting standard PCI config header masks for `DEV1_EPF1`, ending at `PCIE_CAP_LIST`.

## State

This header defines no mutable state. The constants encode hardware register layout state: bit positions, bit widths, and legal extraction/update masks. Runtime state lives in the NBIO hardware registers and in driver code that reads or writes those registers using these macros.

The most state-sensitive groups visible here are:

- PCI command/status masks that gate memory, I/O, bus mastering, interrupt disable, and error reporting.
- Link training/equalization/status masks, including 8GT and 16GT equalization and lane-level tuning fields.
- AER error status/mask/severity fields, where incorrect masking can hide or misclassify hardware errors.
- MSI/MSI-X masks and pending vectors, which affect interrupt routing.
- ACS, PASID, ARI, VC, LTR, DPA, DLF, and margining fields, which affect isolation, addressing, power/latency behavior, traffic classes, and PCIe link diagnostics.

## Dependencies

This chunk depends on the surrounding generated register-header convention used by AMDGPU ASIC register headers. It assumes downstream code understands the paired `__SHIFT`/`MASK` naming scheme and combines these constants with register address definitions from adjacent AMD NBIO headers, likely the corresponding offset header for `nbio_7_7_0`.

No local includes or type dependencies appear in this chunk. The macros are consumed indirectly by kernel C code through preprocessor inclusion, and they are tied to PCI/PCIe specification field layouts plus AMD NBIO device/function naming.

## Risks

- The chunk boundaries split logical register groups. The first visible lines are only the mask half of `BIF_CFG_DEV0_EPF7_1_LINK_STATUS2`; the matching shift definitions are in a previous chunk. The final visible lines begin `BIF_CFG_DEV1_EPF1_1_PCIE_CAP_LIST`, while subsequent `DEV1_EPF1` PCIe fields are outside this chunk.
- Because the file is generated and macro-heavy, naming mistakes are hard to catch at compile time if downstream code uses a wrong but still-defined register macro from another device/function block.
- Many fields have repeated layouts across `DEV0_EPF7`, `DEV1_EPF0`, and `DEV1_EPF1`. Manual edits could easily copy a correct mask under the wrong prefix or apply one function's register to another.
- Wide masks such as `0xFFFFFFFFL`, `0xFFF00000L`, and lane/vector masks rely on callers doing appropriate shifts and preserving unrelated bits during read-modify-write operations.
- Security/isolation-related fields (`ACS`, `PASID`, `ARI`) and interrupt-related fields (`MSI`, `MSI-X`) are especially sensitive. Misuse could change peer-to-peer routing, address-space tagging, function grouping, or interrupt delivery behavior.
- Link/equalization/margining masks describe hardware tuning and diagnostics. Applying an incorrect field width or lane number could affect PCIe training, telemetry, or recovery logic.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF7_1_LINK_STATUS2__*__SHIFT` definitions for the masks at lines 147542-147551 are before this chunk.
- The beginning of the `DEV0_EPF7` block, including its addressBlock marker and standard PCI header fields, is before this chunk.
- The `DEV1_EPF1` block continues after line 150003. This report only sees its standard PCI header fields through `PCIE_CAP_LIST`; downstream PCIe capability, MSI/MSI-X, AER, link, and extended capability masks for `DEV1_EPF1` must be resolved in later chunks.
- Register address macros are not visible here. Consumers need the matching offset/header definitions elsewhere in the same ASIC register include tree to pair these masks with actual MMIO/config offsets.
- The generation source is not visible in this chunk, so the authoritative schema for field widths, duplicated endpoint/function blocks, and addressBlock ordering must be inferred from surrounding generated output or upstream register XML/spec inputs.


### chunk_f0187fee3762_0063 lines 150004-152439

# Chunk Research: chunk_f0187fee3762_0063

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 150004-152439

## Scope

This chunk is a generated AMD NBIO 7.7.0 register field mask/shift header segment. It contains C preprocessor constants only: no functions, structs, executable statements, or runtime branches. The range defines 2,132 `#define` macros under 302 register comments.

The visible register namespace starts with `BIF_CFG_DEV1_EPF1_1_*` PCIe capability and enhanced-capability fields, then switches at line 150809 to the `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` address block and defines `BIF_CFG_DEV2_EPF0_1_*` PCI configuration-space and PCIe extended-capability fields. The range ends on the `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` comment; that register's field macros are outside this chunk.

## APIs And Register Families

The exported API is the macro namespace consumed by AMDGPU/NBIO code and generated register-access helpers. Each register comment is followed by paired field macros of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these constants with register offsets from related `*_offset.h` headers to extract or update individual fields in NBIO PCI configuration registers.

The `BIF_CFG_DEV1_EPF1_1_*` portion covers the endpoint/function's PCIe capability and extended capability field layouts:

- PCIe capability, device capability/control/status, link capability/control/status, and PCIe capability 2 registers.
- MSI and MSI-X capability list, message-control, address/data, mask, pending, table, and PBA fields.
- SATA capability, index/data, vendor-specific PCIe extended capability, advanced error reporting, header/TLP-prefix logs, BAR capability/control, power budget, dynamic power allocation, ACS, PASID, and ARI fields.

The `BIF_CFG_DEV2_EPF0_1_*` portion starts with conventional PCI config header fields and then repeats many PCIe capability groups for device 2 endpoint function 0:

- Vendor/device ID, command/status, revision/class codes, cache/latency/header/BIST, BARs, ROM, capability pointer, interrupt, adapter ID, vendor capability, and PMI fields.
- PCIe capability, device/link capability/control/status, MSI/MSI-X, vendor-specific extended capability, VC/VC0/VC1 resources, AER status/mask/severity/logging, BAR, power budget, DPA, ACS, PASID, LTR, ARI, and data-link feature fields.
- Secondary PCIe extended capability fields for link control 3, lane error status, and 8 GT/s equalization control for lanes 0 through 15.
- 16 GT/s PHY capability fields including link capability/control/status, parity mismatch status, and lane 0 through 15 16 GT/s equalization controls.
- PCIe margining fields including port capability/status and lane margining control/status pairs for lanes 0 through 13, plus the `LANE_14_MARGINING_LANE_CNTL` fields and the trailing `LANE_14_MARGINING_LANE_STATUS` register comment.

## Control Flow

There is no runtime control flow. The effective structure is declarative:

1. A `//<REGISTER>` comment identifies a PCI config-space register.
2. One or more `__SHIFT` macros declare bit positions.
3. Matching `_MASK` macros declare the field bit masks.
4. Repeated PCIe capability layouts are emitted under different function prefixes, mainly `DEV1_EPF1` and `DEV2_EPF0`.
5. Per-lane groups repeat identical field layouts across lane numbers for equalization and margining.

The chunk boundary is semantically important: it starts cleanly at the `BIF_CFG_DEV1_EPF1_1_PCIE_CAP` comment, but ends immediately after the `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` comment and before that status register's field definitions.

## State

This header has no mutable state. Its compile-time state is the set of preprocessor symbols injected into each translation unit that includes it.

The encoded state is hardware register field metadata:

- Field positions, such as PCIe link speed at low bits, device-control enables, AER error bits, capability-list IDs/versions/next pointers, and lane equalization presets.
- Field masks, with both 16-bit PCI config-style masks such as `0x8000L` and 32-bit extended-capability masks such as `0xFFF00000L`.
- Repeated capability structures across `BIF_CFG_DEV1_EPF1_1` and `BIF_CFG_DEV2_EPF0_1`, where many fields have the same shifts/masks but different macro prefixes.
- Per-lane state descriptions for PCIe equalization and margining. Equalization groups encode downstream/upstream TX preset and RX preset hint fields; margining groups encode receiver number, margin type, usage model, and payload fields or corresponding status fields.

Because these are global preprocessor names, an incorrect generated value changes every consumer that uses the affected symbolic field.

## Dependencies

This chunk depends on the surrounding generated ASIC register header set:

- Earlier lines define the header guard, generation context, preceding NBIO register families, and any address block metadata before `BIF_CFG_DEV1_EPF1_1_PCIE_CAP`.
- Later lines complete the `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` fields and likely continue lane margining/status definitions.
- Related `nbio_7_7_0_offset.h` or similar offset headers provide register addresses; this `*_sh_mask.h` chunk only provides bit shifts and masks.
- AMDGPU NBIO code and generated register access macros provide the runtime read/modify/write behavior that uses these constants.
- Hardware semantics, reset values, access permissions, and write-one-to-clear behavior are not encoded here and must come from the hardware register database or driver code that uses the fields.

## Risks And Edge Cases

- The final register is incomplete in this chunk: `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` appears only as a comment at line 152439, with no visible `__SHIFT` or `_MASK` macros until the next chunk.
- Repeated register layouts invite copy/paste or generator drift. A single lane or function with a mismatched shift/mask would compile normally but corrupt field extraction or updates.
- Masks use mixed apparent widths. Some PCI capability fields are 16-bit, while extended capability and status fields are 32-bit; consumers must apply them to the correct register width.
- Error-status and control fields may have side effects when written at runtime, but this chunk does not mark access mode or write semantics. Driver code must not infer write safety from the presence of a mask.
- Capability-list `NEXT_PTR` fields define PCIe extended capability traversal data. Incorrect values here would break capability discovery or table construction in generated consumers.
- Per-lane equalization and margining macros encode lane numbers in both register and field names. Any table-building code that derives symbols or indices must preserve lane-to-register alignment, especially around the chunk boundary between lane 14 and later lanes.

## Unresolved Cross-Chunk References

- The full file header, include guard, generator metadata, and earlier register blocks are outside this chunk.
- The register offsets matching these mask/shift macros are outside this file and need the corresponding NBIO offset header.
- The continuation of `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS`, plus later lane margining definitions if present, is in the next chunk.
- The start and complete context for the `BIF_CFG_DEV1_EPF1_1` device/function family are before this chunk; this range starts at its PCIe capability section rather than at the conventional PCI config header.
- Runtime users in AMDGPU/NBIO code, including any generated register tables, access helpers, or PCIe feature setup paths, are outside this header segment.


### chunk_c222fcb3c785_0064 lines 152440-154426

# Chunk Research: chunk_c222fcb3c785_0064

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 152440-154426

## Scope

This chunk is generated-style preprocessor register metadata for AMD NBIO 7.7.0 BIF/PCIe configuration space masks and shifts. It contains no functions, structs, or executable statements. Its public surface is a large set of `#define` constants with names of the form:

- `BIF_CFG_DEV2_EPF*_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV2_EPF*_1_<REGISTER>__<FIELD>_MASK`

The chunk starts in the middle of the `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` field list, completes EPF0 lane 15 margining control/status masks, then defines the complete visible address block for `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`. It then defines the visible `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` block and ends at the file-level `#endif`.

## APIs And Register Surfaces

The exposed API is macro-only. Consumers include this header and use the constants to compose, extract, or update register fields in NBIO/BIF configuration registers.

Visible EPF0 tail:

- `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` status field masks/shifts for receiver number, margin type, usage model, and margin payload.
- `BIF_CFG_DEV2_EPF0_1_LANE_15_MARGINING_LANE_CNTL` control field masks/shifts for receiver number, margin type, usage model, and margin payload.
- `BIF_CFG_DEV2_EPF0_1_LANE_15_MARGINING_LANE_STATUS` readback/status field masks/shifts mirroring lane 15 control semantics.

EPF1 address block, beginning at line 152468:

- PCI configuration identity and command/status registers: vendor ID, device ID, command bits, status bits, revision ID, programming interface, subclass, base class, cache line, latency, header, and BIST.
- BAR and identification fields: base address registers 1-6, CardBus CIS pointer, adapter/subsystem IDs, ROM base address, capability pointer, interrupt line/pin, minimum grant, and maximum latency.
- Standard capability structures: vendor capability, power management capability/status-control, PCIe capability, device capability/control/status, link capability/control/status, device/link capability 2 and control/status 2.
- MSI/MSI-X structures: MSI capability list, MSI message control, 32-bit and 64-bit MSI address/data/ext-data/mask/pending fields, MSI-X capability list, message control, table pointer, and PBA pointer.
- PCIe extended capability structures: vendor-specific enhanced capability, AER enhanced capability, uncorrectable error status/mask/severity, correctable error status/mask, AER capability control, TLP header logs, TLP prefix logs, BAR enhanced capability, power budget, dynamic power allocation, ACS, PASID, and ARI.

EPF2 address block, beginning at line 153447:

- Mirrors the same PCI configuration, standard capability, interrupt, AER, BAR, power budget, DPA, ACS, PASID, and ARI register-mask surface as EPF1.
- Ends with `BIF_CFG_DEV2_EPF2_1_PCIE_ARI_CNTL` field masks/shifts at lines 154417-154423.

## Control Flow

There is no C control flow in this chunk. Ordering is declarative and follows hardware register layout:

1. A remaining EPF0 lane-margining sequence.
2. The EPF1 PCI config header and capability chain, from base identity registers through advanced PCIe capabilities.
3. The EPF2 PCI config header and capability chain, with the same pattern as EPF1.
4. The header terminator `#endif`.

The only control-like concept present is capability-list linkage through `NEXT_PTR` fields in capability-list macros. Those constants do not perform traversal themselves; traversal and register I/O happen in consumers outside this chunk.

## State Model

These macros describe hardware-backed register state rather than allocate software state.

- Control fields include enable/request/configuration bits such as `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `PME_EN`, `INITIATE_FLR`, `RETRAIN_LINK`, MSI/MSI-X enables, AER mask bits, ACS/PASID/ARI enables, and DPA substate controls.
- Status fields expose hardware-observed state such as PCI status errors, interrupt status, PME status, device/link status, link training state, AER correctable/uncorrectable error status, DPA substate status, and lane margining status payloads.
- Capability fields describe supported hardware features: payload sizes, link speeds/widths, power-management support, LTR, atomic operations, 10-bit tags, OBFF, DRS, MSI/MSI-X capabilities, AER/ECRC capabilities, ACS, PASID, ARI, power budget, and DPA.
- Log fields such as `PCIE_HDR_LOG*` and `PCIE_TLP_PREFIX_LOG*` expose full 32-bit captured TLP header/prefix words.

All constants are fixed compile-time integers. Most masks use an `L` suffix and cover 8-bit, 16-bit, or 32-bit fields depending on the underlying PCI/PCIe register.

## Dependencies

This chunk depends on no local C symbols, but it is coupled to several external contracts:

- The surrounding header guard and earlier generated register definitions in this same file. This chunk closes that guard with `#endif` at line 154426.
- Register offset/address headers or tables elsewhere in the AMDGPU NBIO ASIC register set. This file supplies masks and shifts only; it does not define the register addresses used to read/write the fields.
- AMDGPU register access helpers outside this chunk, typically patterns that combine a register value with `*_MASK` and `*_SHIFT` constants to extract or update fields.
- PCI/PCIe architectural layout. Many fields correspond directly to standard PCI configuration space and PCIe extended capability definitions, so consumers must preserve the semantics and access rules for write-one-to-clear status bits, read-only capability bits, and enable/control bits.

## Risks And Notes

- The line range begins inside an EPF0 register definition. The comment naming `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` is outside this chunk, so a merged report should connect these first eight lines to the previous chunk.
- The EPF1 and EPF2 blocks are highly repetitive. Manual edits are error-prone because a single wrong suffix, mask width, or shift value can silently target the wrong field.
- Some names intentionally contain repeated words, for example `*_MASK__..._MASK_MASK`, because the register field is itself named `*_MASK`. These are not necessarily typographical errors.
- Several registers contain fields with hardware side effects when written by consumers, especially command/control bits, PME status, AER status/mask/severity, FLR initiation, link retraining, MSI/MSI-X enable/mask, ACS/PASID/ARI controls, and DPA controls.
- The chunk ends the whole header. Any generated-content validation should confirm that no expected EPF2 lane-margining or later address block definitions are supposed to follow before `#endif`.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` and likely the earlier EPF0 lane-margining series. This chunk only sees the final field masks/shifts for lane 14 status.
- The file-level opening guard, include context, and any comments describing generation source/version are outside this range.
- Register address definitions paired with these masks are not visible here and must be resolved in adjacent ASIC register headers or earlier/later per-file research.
- Runtime users of these macros are outside this chunk. The report cannot determine whether each field is read-only, write-one-to-clear, or writeable from this header alone; names and PCIe convention provide only partial guidance.

