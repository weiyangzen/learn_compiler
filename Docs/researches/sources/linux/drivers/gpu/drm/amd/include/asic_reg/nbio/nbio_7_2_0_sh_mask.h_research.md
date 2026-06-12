# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_eca1317b48bb_0001: lines 1-2446
- chunk_2f53cf04f58d_0002: lines 2447-4912
- chunk_67049041e440_0003: lines 4913-7362
- chunk_cc481f3fdb15_0004: lines 7363-9824
- chunk_4ca1b005a5ec_0005: lines 9825-12321
- chunk_1d72bf1cb5d3_0006: lines 12322-14805
- chunk_fe7276987a42_0007: lines 14806-17224
- chunk_821369ec6230_0008: lines 17225-19650
- chunk_98ca0833ce7e_0009: lines 19651-22079
- chunk_2da69ec505a3_0010: lines 22080-24508
- chunk_51127ec836ca_0011: lines 24509-26933
- chunk_0b1836b63945_0012: lines 26934-29363
- chunk_5049386e7de0_0013: lines 29364-31802
- chunk_3c221b14318f_0014: lines 31803-34283
- chunk_79980dc78f36_0015: lines 34284-36724
- chunk_d6b2752a4d05_0016: lines 36725-39169
- chunk_cc243ae43b3a_0017: lines 39170-41612
- chunk_ed60598222f3_0018: lines 41613-43978
- chunk_e6dc2530492c_0019: lines 43979-46447
- chunk_bb4fd61654ef_0020: lines 46448-48790
- chunk_d650ba7a111b_0021: lines 48791-51197
- chunk_a7bdc8df6bc3_0022: lines 51198-53640
- chunk_5f20c1401575_0023: lines 53641-56083
- chunk_2affe0095af3_0024: lines 56084-58566
- chunk_7caf4e4367e4_0025: lines 58567-61060
- chunk_161454591ad7_0026: lines 61061-63541
- chunk_7ee3aa12361a_0027: lines 63542-66005
- chunk_fedbe8c1e4d7_0028: lines 66006-68487
- chunk_0d920520b6db_0029: lines 68488-70949
- chunk_481abed8e9ca_0030: lines 70950-73398
- chunk_ffd17a5239ad_0031: lines 73399-75822
- chunk_30ce5e906164_0032: lines 75823-78257
- chunk_b5b5859f92f3_0033: lines 78258-80691
- chunk_351d55f00dcc_0034: lines 80692-83126
- chunk_34f52d9f0cfc_0035: lines 83127-85550
- chunk_15a194a0dbe2_0036: lines 85551-87978
- chunk_0440d2796420_0037: lines 87979-90356
- chunk_0ad252b4f7a4_0038: lines 90357-92703
- chunk_0fab97d59852_0039: lines 92704-95025
- chunk_9048af589d2f_0040: lines 95026-97375
- chunk_bc344289084b_0041: lines 97376-99695
- chunk_37cf3c586f1e_0042: lines 99696-102096
- chunk_c43b5c30ebcd_0043: lines 102097-104511
- chunk_b621e017a61d_0044: lines 104512-106923
- chunk_4a14bf06c06f_0045: lines 106924-109394
- chunk_5b0072d3c822_0046: lines 109395-111825
- chunk_4d65099fcc72_0047: lines 111826-114249
- chunk_adc3021bf901_0048: lines 114250-116668
- chunk_7fa5fdc0adaa_0049: lines 116669-119083
- chunk_4d6b44b4f8fb_0050: lines 119084-121504
- chunk_1afb0f851846_0051: lines 121505-123929
- chunk_e22313cd5277_0052: lines 123930-126354
- chunk_89e52d6e8f0f_0053: lines 126355-128802
- chunk_02f597825762_0054: lines 128803-131225
- chunk_353ca17346a9_0055: lines 131226-133680
- chunk_5b208574c9a3_0056: lines 133681-136126
- chunk_b98cd954c8e0_0057: lines 136127-138578
- chunk_b0233dd1ccb4_0058: lines 138579-141068
- chunk_3103e621460a_0059: lines 141069-143556
- chunk_cc17e7090adf_0060: lines 143557-146030
- chunk_ea1be69960e2_0061: lines 146031-148504
- chunk_201a0060c2b7_0062: lines 148505-150975
- chunk_2d43dbe524d4_0063: lines 150976-152483

## Synthesized Findings

### chunk_eca1317b48bb_0001 lines 1-2446

# Chunk Research: chunk_eca1317b48bb_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 1-2446

## Scope

This chunk is the opening portion of a generated AMDGPU NBIO 7.2.0 register shift/mask header. It contains the copyright/license banner, the `_nbio_7_2_0_SH_MASK_HEADER` include guard, and C preprocessor constants for PCI/PCIe root-complex configuration-space fields under `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and the beginning of `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`.

The content is declarative: every exported item is a `#define` for a field bit shift or field mask. There are no functions, structs, enums, inline helpers, includes, conditional feature branches, or executable statements in this line range.

## APIs And Macro Surface

The public API is a large global macro namespace following this pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position of a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted bit mask for the same field.

The first address block covers `BIF_CFG_DEV0_RC_*` from line 26 through line 1638. It is complete within this chunk and includes:

- Basic PCI config identity/header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class codes, cache/latency/header/BIST, BARs, ROM BAR, interrupt line/pin, and bridge control.
- Bridge aperture and bus-number fields: subordinate/secondary/primary bus numbers, I/O base/limit, memory base/limit, prefetchable base/limit, upper prefetchable registers, and high I/O base/limit.
- Power management capability registers: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, device/link/slot/root capability, control, and status registers, plus PCIe capability v2 fields for completion timeout, ARI, atomic operations, IDO, LTR, OBFF, DRS, 8 GT/s equalization, and reserved slot/status v2 registers.
- MSI and subsystem capability fields: MSI control, message address/data registers including 64-bit and extended data variants, SSID, MSI map, and vendor-specific enhanced capability registers.
- Virtual Channel capability fields: VC enhanced capability list, port VC capabilities/control/status, and VC0/VC1 resource capability/control/status.
- Device serial number and Advanced Error Reporting fields: serial-number dwords, AER capability list, uncorrectable/correctable error status/mask/severity, AER capability/control, header logs, root error command/status, source IDs, and TLP prefix logs.
- Secondary PCIe, ACS, Data Link Feature, 16 GT/s PHY, and margining enhanced capabilities, including repeated lane-specific macros for lanes 0-15.

The second address block starts at line 1639 for `BIF_CFG_DEV1_RC_*`. This chunk contains the DEV1 mirror of the same register families through most of `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS`, ending at line 2446. Visible DEV1 coverage includes:

- Basic PCI/bridge configuration and apertures.
- Power-management, PCIe device/link/slot/root, MSI, SSID, MSI-map, vendor-specific, VC, serial-number, and AER capability-list/register masks.
- The DEV1 `PCIE_UNCORR_ERR_STATUS` shift definitions and most of its mask definitions.

## Control Flow

There is no runtime control flow. The only preprocessing flow is the include guard:

- `#ifndef _nbio_7_2_0_SH_MASK_HEADER`
- `#define _nbio_7_2_0_SH_MASK_HEADER`

The chunk does not reach the closing `#endif`; that must appear in a later chunk. Apart from the guard, consumers see all macros unconditionally.

Conceptually, the file is ordered by hardware address blocks and then by register layout. For each register, all `__SHIFT` definitions precede corresponding `_MASK` definitions. Repeated lane groups are emitted in numeric lane order. DEV1 repeats DEV0 naming and layout with the device number changed in the macro prefix.

## State Model

This header holds no C state, but it describes hardware-visible state fields:

- PCI configuration state: command bits, status/error latches, class/header metadata, BAR/aperture registers, bridge controls, interrupt routing, and capability pointers.
- PCIe link/device state: payload/read-request sizing, tags, relaxed/no-snoop ordering, link speed/width, ASPM/power-management controls, retrain/link-disable controls, negotiated link status, data link active state, slot power/hotplug controls, and PME/root status.
- Error state: PCI status bits, PCIe device status bits, AER uncorrectable/correctable status/mask/severity bits, root error status, source IDs, header logs, and TLP prefix logs.
- Capability state: PM, PCIe, MSI, SSID, MSI map, vendor-specific, VC, device serial number, AER, secondary PCIe, ACS, DLF, 16 GT/s PHY, and margining capability registers.
- Per-lane state: equalization controls for 8 GT/s and 16 GT/s lanes 0-15, plus margining lane control/status fields for lanes 0-15 in DEV0.

The macros encode masks only; access width, address, reset value, read/write permissions, and side effects are not represented in this chunk.

## Dependencies

Visible dependencies are minimal:

- The file depends only on the C preprocessor and standard integer literal parsing.
- It has no `#include` dependencies in this range.
- Practical consumers must pair these shift/mask macros with register address definitions from sibling AMDGPU ASIC register headers, plus register access helpers elsewhere in the driver.
- The address block comments imply generation from AMD register metadata and tie the macros to NBIO/NBIF PCIe root-complex config-space layout.

The macro names are globally visible once included, so consumers depend on the exact generated naming convention and on the one-to-one relationship between `_SHIFT` and `_MASK` definitions.

## Risks And Edge Cases

- The file is generated-style data; manual edits can silently desynchronize fields from hardware documentation or from address/offset headers.
- Masks such as `0x80000000L`, `0xFFFFFFFFL`, and `0xFFF00000L` use a `L` suffix. Depending on compile target and expression context, consumers should avoid relying on signed interpretation of these values and should cast/use unsigned storage as needed.
- Register names that already contain `MASK` produce macros like `BIF_CFG_DEV0_RC_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. This is noisy but intentional under the generator convention; simplifying names would break consumers.
- DEV0 and DEV1 are near-duplicates. Any future correction must be applied consistently across both device blocks and probably across later DEV blocks, not only to one prefix.
- The chunk line range ends inside `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS`. A merged per-file analysis must reconcile the continuation of that register in the next chunk before treating DEV1 AER as complete.
- Several reserved registers are represented as full-width or 16-bit `RESERVED` masks. Code should not infer that all reserved bits are safe to write just because a full mask exists.
- The macros do not document read/clear, write-one-to-clear, sticky, reset, or privilege semantics. That behavior must come from hardware documentation or surrounding driver usage.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is not visible in this chunk.
- The DEV1 address block continues beyond line 2446. The final visible line is `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS__TLP_PREFIX_BLOCKED_ERR_STATUS_MASK`; the corresponding `POISONED_TLP_EGRESS_BLOCKED_STATUS` mask is implied by the visible shift at line 2430 but not present within this requested range.
- DEV1 AER continuation likely includes uncorrectable error mask/severity, correctable error fields, header/root/source logs, secondary PCIe, ACS, DLF, 16 GT/s PHY, margining, and any later NBIO address blocks, but those are outside this chunk.
- Actual register offsets, accessors, reset values, and call sites are outside this chunk and must be covered by sibling source/header research.


### chunk_2f53cf04f58d_0002 lines 2447-4912

# Chunk Research: chunk_2f53cf04f58d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 2447-4912

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.2.0 shift/mask register header. It provides C preprocessor constants for PCI/PCIe configuration-space bit fields. Each register field is represented by a `__SHIFT` macro and a matching `_MASK` macro, with one boundary carry-in line at the beginning.

The range contains 2,123 `#define` lines: 1,062 `__SHIFT` definitions and 1,061 `_MASK` definitions. There are no functions, structs, enums, runtime branches, loops, or storage definitions.

The chunk starts mid-register at the final mask for `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS`, then covers most of the `DEV1_RC` PCIe capability fields and a large prefix of the `DEV0_EPF0` endpoint function 0 configuration/capability fields. It ends mid-margining sequence at `BIF_CFG_DEV0_EPF0_LANE_4_MARGINING_LANE_STATUS`, before the remaining lane margining fields and file footer.

## APIs And Data Defined

The exported API surface is the macro namespace for register-field extraction and construction. Consumers combine these macros with AMDGPU helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, direct mask operations, or generated register offsets from the matching offset header.

Visible register families include:

- Boundary carry-in from `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS`: the last `POISONED_TLP_EGRESS_BLOCKED_STATUS_MASK` line belongs to a register whose shifts and earlier masks are outside this chunk.
- `BIF_CFG_DEV1_RC_PCIE_*` advanced error reporting fields: uncorrectable error mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- `BIF_CFG_DEV1_RC_PCIE_SECONDARY_*`, `LINK_CNTL3`, lane error status, per-lane equalization control for lanes 0-15, ACS enhanced capability/control, data-link feature capability/status, 16 GT/s PHY/link status, per-lane 16 GT/s equalization controls, and per-lane PCIe margining controls/status for lanes 0-15.
- `BIF_CFG_DEV0_EPF0_*` conventional PCI configuration header fields: vendor/device IDs, command/status, revision/class fields, cache/latency/header/BIST, BARs, CardBus CIS pointer, adapter/ROM/capability pointers, interrupt/min-grant/max-latency, and vendor/PM capability blocks.
- `BIF_CFG_DEV0_EPF0_PCIE_*` PCIe capability fields: device/link capability/control/status, second-generation device/link capability/control/status, MSI/MSI-X controls and tables, vendor-specific capability, virtual channel resources, device serial number, AER status/mask/severity/log fields, BAR enhanced capability, power budget, dynamic power allocation, secondary PCIe extended capability, lane error/equalization, ACS, ATS, Page Request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16 GT/s PHY/link, and lane margining prefix.

Common field groups are PCIe-standard bit positions: AER bits such as DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic egress blocked, TLP prefix blocked, and poisoned egress blocked; link/device controls such as max payload/read request, error reporting enables, relaxed ordering, no-snoop, LTR, OBFF, completion timeout, and atomic operation controls; virtualization/IOMMU features such as ATS, Page Request, PASID, ARI, SR-IOV, and TPH requester fields.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual: comments name a register, followed by all visible `__SHIFT` definitions for that register and then its `_MASK` definitions.

The indirect consuming flow is:

1. NBIO 7.2.0 implementation code includes this header alongside `nbio_7_2_0_offset.h`.
2. Driver code reads or prepares a PCIe/NBIO register value using SOC15, PCIE, or PCIE_PORT register helpers.
3. Field helpers or bitwise operations apply the `__SHIFT` and `_MASK` constants from this header.
4. The resulting value is written back to hardware, or decoded for status/error reporting.

`sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes this header. In the visible driver file, many active uses are for other NBIO fields, but the include exposes the `BIF_CFG_DEV*_...` field macros in this chunk to the NBIO 7.2.0 translation unit and any future code using these PCIe configuration registers.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware reads or writes. Its constants describe the layout of mutable PCIe/NBIO configuration and status registers.

State represented by these fields includes:

- PCIe AER status, masking, severity, header logs, root error command/status, and source IDs.
- Per-lane equalization, 16 GT/s equalization status, parity mismatch status, lane error status, and lane margining controls/status.
- Endpoint command/status capabilities such as memory/IO/bus-master enable, interrupt disable, error status bits, BAR decode layout, ROM BAR, and capability-list linkage.
- MSI and MSI-X message controls, addresses, data, masks, pending bits, table offsets, PBA offsets, and enable/mask-all controls.
- Power management, link power, LTR, DPA, power budget, and data-link feature state.
- ACS, ATS, Page Request Interface, PASID, multicast, ARI, SR-IOV, and TPH requester configuration state.

The shift/mask pairs are not defaults. They are bit-field layout metadata. A field may be read-only status, write-one-to-clear status, read/write control, capability advertisement, address/table encoding, or reserved hardware-defined state depending on the corresponding register semantics.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. Examples visible for this chunk include `cfgBIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_MASK` at `0x0158`, `cfgBIF_CFG_DEV1_RC_PCIE_LINK_CNTL3` at `0x0274`, `cfgBIF_CFG_DEV0_EPF0_DEVICE_CNTL2` at `0x008c`, `cfgBIF_CFG_DEV0_EPF0_PCIE_LTR_CAP` at `0x0324`, and `cfgBIF_CFG_DEV0_EPF0_MARGINING_PORT_STATUS` at `0x0446`.
- Direct include consumer for this exact header in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`.
- Field helper dependencies are provided elsewhere in AMDGPU register helper infrastructure, especially `REG_SET_FIELD` and `REG_GET_FIELD`, plus low-level accessors such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT`.
- This header is part of a generated ASIC-register family. Correct use depends on keeping offset, shift/mask, and any default/header variants generated from the same NBIO 7.2.0 source database.
- Similar macro families exist in other NBIO/NBIF versions (`nbio_7_7_0_sh_mask.h`, `nbio_7_9_0_sh_mask.h`, `nbio_7_11_0_sh_mask.h`, `nbif_6_3_1_sh_mask.h`). They are useful for comparison but are not interchangeable ABI contracts.

## Risks And Invariants

- Every numeric value is a hardware ABI contract. A one-bit shift or mask error can silently program or decode the wrong PCIe field while compiling cleanly.
- The macro naming pattern is part of the API. Consumers may rely on exact register and field tokens through helper macros, so renaming `BIF_CFG_DEV0_EPF0_*`, `BIF_CFG_DEV1_RC_*`, `__SHIFT`, or `_MASK` forms is risky.
- This range mixes root-complex `DEV1_RC` and endpoint `DEV0_EPF0` fields. The same-looking PCIe feature names may map to different device/function/register offsets; consumers must pair a field macro with the matching offset namespace.
- Some registers are narrower than 32 bits but represented with `L` masks such as `0x0001L`, `0xFFFFL`, or `0xFF00L`. Callers must preserve surrounding bits when updating subfields in shared config words.
- Full-width masks such as `0xFFFFFFFFL` appear for header logs, TLP prefix logs, BARs, MSI addresses, serial-number dwords, and multicast/block registers. These are intentional payload/address fields, not indicators that all bits are always writable.
- Repeated lane families are index-sensitive. Lanes 0-15 have near-identical equalization and margining fields; copy/paste or generated-order mistakes can target the wrong lane while retaining plausible names and masks.
- Capability-list fields use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layouts repeatedly. These define linked capability chains; corrupting either the field layout or the matching offset can make PCIe capability discovery inconsistent.
- The chunk boundaries are arbitrary. The first line belongs to a register started in the previous chunk, and the ending register family continues after this chunk. Chunk-local validation should not assume section completeness.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS` begins before line 2447. This chunk only includes its final `POISONED_TLP_EGRESS_BLOCKED_STATUS_MASK`; the register comment, shifts, and earlier status masks are in the previous chunk.
- Earlier `DEV1_RC` conventional config and PCIe capability fields are outside this chunk, so the full `DEV1_RC` capability path and preceding address-block context must be merged from adjacent research.
- `BIF_CFG_DEV0_EPF0_LANE_4_MARGINING_LANE_STATUS` is complete within this chunk, but lanes 5-15 margining control/status definitions continue after line 4912, along with later file content and the closing include guard.
- Offset interpretation for all macros requires `nbio_7_2_0_offset.h`; this chunk only defines bit positions and masks, not register addresses.
- Runtime behavior for write-one-to-clear status bits, read-only capability bits, reserved fields, and PCIe side effects is not encoded in this generated header. That requires hardware documentation or consumers in driver code.


### chunk_67049041e440_0003 lines 4913-7362

# Chunk Research: chunk_67049041e440_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 4913-7362

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range begins inside the `BIF_CFG_DEV0_EPF0_LANE_4_MARGINING_LANE_STATUS` field definitions, continues through the end of the `DEV0_EPF0` PCIe margining, VF resizable BAR, and GPU IOV vendor-specific capability field macros, then opens the `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` section for `DEV0_EPF1`. It covers most EPF1 PCI configuration, PCIe capabilities, MSI/MSI-X, AER, BAR, power/DPA, secondary PCIe, ACS/ATS/PRI/PASID/MC/LTR/ARI/SR-IOV/TPH/DLF/16GT capability field macros, and ends inside `BIF_CFG_DEV0_EPF1_LANE_3_MARGINING_LANE_STATUS`.

## APIs And Data Defined

- The visible API surface is 2,098 `#define` constants exposed to C translation units that include `nbio_7_2_0_sh_mask.h`.
- Constants follow the generated AMD register-field naming convention: `<REGISTER>__<FIELD>__SHIFT` gives the bit offset and `<REGISTER>__<FIELD>_MASK` gives the bit mask. This chunk contains 1,049 visible `__SHIFT` macros and 1,049 visible `_MASK` macros. The overall count is balanced, but the boundaries still split two individual register definitions.
- `BIF_CFG_DEV0_EPF0_LANE_5_MARGINING_LANE_CNTL` through `LANE_15_MARGINING_LANE_STATUS` define repeated PCIe margining fields: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload/status payload at bits 8-15. The line range also includes the tail of lane 4 status from the previous chunk.
- `BIF_CFG_DEV0_EPF0_PCIE_VF_RESIZE_BAR*_CAP/CNTL` defines SR-IOV VF resizable BAR capability and control fields for VF BARs 1-6, including supported sizes, BAR index, total number, selected size, and upper supported-size bits.
- `BIF_CFG_DEV0_EPF0_PCIE_VENDOR_SPECIFIC_*_GPUIOV` defines GPU IOV vendor-specific capability fields: capability headers, SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/UVD1/VCE command/hang/VM-busy events, reset control, HVVM mailbox bits for VFs and PF, context location/offset, total frame-buffer accounting, scheduler offsets, region and P2P-over-XGMI controls, per-VF frame-buffer size/offset fields for VF0-VF30, and raw scheduler DWORD payload fields for UVD/VCE/GFX/UVD1.
- The EPF1 address block starts at line 5727 and mirrors a PCI endpoint function configuration space. It defines field macros for vendor/device IDs, command/status, revision/class codes, BARs, capability pointers, interrupts, power management, PCIe device/link capabilities and controls, MSI/MSI-X structures, vendor-specific capability headers, virtual channels, serial number, advanced error reporting, resizable BARs, power budgeting, dynamic power allocation, PCIe secondary/link equalization, ACS, ATS, page request interface, PASID, multicast, latency tolerance reporting, ARI, SR-IOV, TPH requester, data link feature, 16GT PHY status, and the beginning of PCIe margining lane controls/statuses.
- Repeated EPF1 lane equalization macros appear for lanes 0-15 in both 8GT-style fields and 16GT transmit-preset fields.

## Control Flow

There is no runtime control flow in this chunk. The macros participate in control flow only through compile-time expansion by register access helpers.

Typical consuming flow:

1. NBIO code includes `nbio_7_2_0_offset.h` for register addresses and this file for field shifts/masks.
2. Driver code reads or writes an NBIO/PCIe register through `RREG32*`, `WREG32*`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, or SOC15 helpers.
3. Field helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD` paste the register and field tokens into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
4. The generated mask/shift values isolate, clear, or position hardware register fields before the value is written back or interpreted.

The chunk therefore shapes behavior indirectly. Incorrect values can change how the driver enables PCIe features, reports AER status, configures SR-IOV and BAR sizing, decodes MSI/MSI-X state, manages link equalization and margining, or parses GPU IOV mailbox/frame-buffer fields.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Constants in this range describe hardware state layout for NBIO PCIe endpoint functions EPF0 and EPF1.
- EPF0-visible state includes lane margining command/status fields, VF BAR resizing, GPU IOV interrupt state, hypervisor/VM mailbox acknowledgements and valid bits, per-VF FB size/offset accounting, scheduler-offset blocks, P2P-over-XGMI enable bits, and raw scheduler payload DWORDs.
- EPF1-visible state includes PCI config command/status bits, BARs, power-management state, PCIe link/device control and status, MSI/MSI-X message/mask/pending data, AER status/mask/severity/logging, virtual channel resources, resizable BAR control, power budgeting, DPA substates, link equalization, ACS/ATS/PRI/PASID/MC/LTR/ARI/SR-IOV/TPH/DLF feature state, 16GT link status, and margining controls.
- Some fields are write-control bits (`*_EN`, `*_ENABLE`, `*_CNTL`, `*_CONTROL`), some are read/status bits (`*_STATUS`, `*_CAP`, `*_SUPPORTED`), and some are raw full-register payloads (`DW*`, `TLP_HDR`, `TLP_PREFIX`, receive/block bitmaps). The header does not encode access permissions; consumers must know whether a field is RO, RW, W1C, or side-effecting.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h` and uses generated field macros through `REG_SET_FIELD` in NBIO initialization and doorbell/interrupt control paths.
- Matching register address definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`; this chunk supplies only bit positions and masks, not register offsets.
- Field extraction and insertion depend on AMDGPU helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`, which require exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` token names.
- Register access depends on SOC15/NBIO access helpers and the NBIO IP version dispatch in the AMDGPU driver. This header is the generated field contract for NBIO 7.2.0-like hardware.
- Neighbor NBIO headers such as `nbio_7_0_sh_mask.h`, `nbio_7_4_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, `nbio_7_9_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h` provide similar but ASIC-specific layouts; values must not be assumed interchangeable.

## Risks And Invariants

- Exact generated-map fidelity is the primary invariant. A single wrong shift or mask can silently corrupt field programming while still compiling.
- Token names are an API. Consumers use token pasting, so spelling, endpoint/function prefixes (`EPF0` vs `EPF1`), lane numbers, and suffix forms must remain exact.
- Repeated lane and VF blocks are highly regular. Copy/paste or generation errors are easy to miss because most lanes share identical bit positions; the lane/register prefix is what differentiates them.
- SR-IOV, ACS, ATS, PRI, PASID, and GPU IOV fields have virtualization and isolation consequences. Misinterpreting these masks can affect VF enablement, address translation, peer-to-peer routing, page requests, or guest/host mailbox signaling.
- AER status/mask/severity fields include error reporting and logging bits. Wrong masks can hide real PCIe faults, report false errors, or classify severity incorrectly.
- Several fields span high bits, including masks such as `0x80000000L`, `0xFFE00000L`, `0xFFF00000L`, and `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations; sign extension or narrow integer assumptions would be risky outside the macro definitions.
- The chunk starts and ends inside register definitions. Chunk-local completeness checks must allow partial register groups at boundaries.
- The header is generated C preprocessor content; manual edits should be avoided unless regenerated from the authoritative register database or verified against hardware documentation.

## Unresolved Cross-Chunk References

- Lines before 4913 contain the start of `BIF_CFG_DEV0_EPF0_LANE_4_MARGINING_LANE_STATUS`; this chunk sees only the usage model and payload shift plus masks for lane 4 status.
- Lines after 7362 contain the remaining `BIF_CFG_DEV0_EPF1_LANE_3_MARGINING_LANE_STATUS` macros: usage-model status shift, payload status shift, and all four status masks, followed by EPF1 lane 4 and later margining definitions.
- The surrounding file contains the include guard, earlier NBIO root-complex/EPF0 blocks, later device/function blocks, and the closing `#endif`; this chunk is not standalone.
- Register offsets for every field family in this chunk are outside this file and must be reconciled with `nbio_7_2_0_offset.h`.
- Actual read/write call sites for many EPF1 PCIe, AER, SR-IOV, margining, and GPU IOV fields are not visible in this chunk; the report infers their role from generated names and standard AMDGPU register-helper conventions.


### chunk_cc481f3fdb15_0004 lines 7363-9824

# Chunk Research: chunk_cc481f3fdb15_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 7363-9824

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, conditionals, storage, or executable statements are defined in this range.

The public surface is `#define` macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These macros describe bit positions and bit masks for NBIO/BIF PCI configuration registers under `BIF_CFG_DEV0_EPF1`, `BIF_CFG_DEV0_EPF2`, and the beginning of `BIF_CFG_DEV0_EPF3`. In this range there are 2,108 `#define` lines and 350 comment/register-group lines. The chunk starts in the middle of `BIF_CFG_DEV0_EPF1_LANE_3_MARGINING_LANE_STATUS` and ends in the middle of `BIF_CFG_DEV0_EPF3_LINK_CNTL`.

## APIs And Data Defined

The API is a compile-time bitfield namespace for AMDGPU NBIO 7.2.0 register access. Consumers combine these constants with register addresses from sibling offset/SMN headers and with AMDGPU field helpers to extract, compose, or update PCIe/NBIO configuration fields.

Major visible groups:

- Lines 7363-7580 cover the tail of EPF1 PCIe lane-margining state. The chunk begins with the remaining `LANE_3_MARGINING_LANE_STATUS` status fields, then defines lane 4 through lane 15 `*_MARGINING_LANE_CNTL` and `*_MARGINING_LANE_STATUS` fields. Each lane uses the same four-field layout: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload at bits 8-15.
- Lines 7581-7663 define EPF1 VF resizable BAR capability/control fields. The enhanced capability-list header exposes `CAP_ID`, `CAP_VER`, and `NEXT_PTR`; each VF BAR1 through VF BAR6 capability exposes `VF_BAR_SIZE_SUPPORTED`, and each control register exposes `VF_BAR_INDEX`, `VF_BAR_TOTAL_NUM`, `VF_BAR_SIZE`, and `VF_BAR_SIZE_SUPPORTED_UPPER`.
- Lines 7664-8215 define EPF1 GPUIOV vendor-specific capability fields. These include VSEC list/header fields, SR-IOV shadow state, interrupt enable/status bits for GFX command completion and hang self-recovery, reset control, HVVM mailbox DWORDs, GPUIOV context, total framebuffer, offsets/region controls, peer-to-peer over XGMI enable, per-VF framebuffer size/offset pairs for VF0 through VF30, and scheduler data windows for UVD, VCE, GFX, and UVD1.
- Lines 8216-9369 define the full visible `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block. It starts with conventional PCI config-space fields such as vendor/device IDs, command/status, revision/class codes, BARs, adapter IDs, ROM, capability pointer, interrupt/min-grant/max-latency fields, vendor capability, PM capability, SBRN/FLADJ/DBESL, and PCIe capability registers.
- The EPF2 PCIe capability portion defines device/link capability, control, and status fields, including error-reporting enables, relaxed ordering, payload/read-request sizing, FLR initiation, current/negotiated link speed/width, ASPM and power-management fields, atomic/ARI/LTR/OBFF/TPH capabilities, and Gen2+ link-control/status fields.
- The EPF2 interrupt portion defines MSI and MSI-X fields: capability list pointers, MSI enable/multiple-message/64-bit/per-vector/extended-data bits, message address/data fields, masks/pending bits, MSI-X table size/function-mask/enable bits, and table/PBA BIR plus offset fields.
- The EPF2 advanced error reporting portion defines uncorrectable status/mask/severity fields, correctable status/mask fields, advanced error capability/control fields, header logs, and TLP prefix logs.
- The EPF2 enhanced capability portion defines resizable BAR, power budgeting, dynamic power allocation, ACS, PASID, ARI, and TPH requester structures, ending with TPH steering table entries 0 through 63. Repeated table entries use lower and upper 8-bit steering-tag entry fields.
- Lines 9370-9824 begin the `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` address block. The visible EPF3 portion covers conventional PCI config fields through PCIe device/link capability and part of `LINK_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The file is ordered as generated register metadata:

1. Finish an EPF1 lane-margining status register started before this chunk.
2. Emit EPF1 VF resizable BAR and GPUIOV vendor-specific capability fields.
3. Emit one complete EPF2 PCI config/enhanced capability block.
4. Start the next endpoint function block, EPF3, with the same PCI config-space pattern until the chunk boundary cuts through `BIF_CFG_DEV0_EPF3_LINK_CNTL`.

Runtime control flow lives in AMDGPU NBIO and PCIe consumers that include this header. Those consumers decide when to read status registers, write control fields, mask or clear error bits, configure MSI/MSI-X, size BARs, or expose virtualization state.

## State And Data Effects

This header slice has no direct state effects. It does not read or write hardware registers, allocate memory, mutate driver state, take locks, or perform I/O.

The constants indirectly describe hardware state layouts. If used by register programming code, the fields can affect or decode:

- PCIe lane-margining command/status payloads for EPF1 lanes.
- VF BAR sizing and advertised VF BAR capabilities.
- GPUIOV virtualization state, mailbox payloads, per-VF framebuffer allocation, reset/interrupt signaling, and scheduler descriptor windows.
- EPF2/EPF3 PCI config identity, command/status, BARs, power management, PCIe capability, link training state, payload/read-request limits, FLR, MSI/MSI-X programming, AER status/mask/severity, ACS/PASID/ARI/TPH behavior, and power-budget/DPA data.

Most masks are 16-bit or 32-bit hexadecimal literals with an `L` suffix. The `__SHIFT` constants are bit indices used with the matching masks. Many PCI capability registers share a 32-bit register word between two logical 16-bit PCI config registers, so consumers must use both the register address/offset metadata and the appropriate mask width.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_sh_mask.h`; this is the visible NBIO 7.2.0 C consumer in the AMDGPU tree.
- Sibling register-address metadata is required to use these fields. The matching NBIO 7.2.0 offset/SMN headers provide register tokens and base indices, while this file provides only bit layout.
- AMDGPU register helpers and field macros from common AMDGPU headers are the likely consumers for these `__SHIFT`/`_MASK` constants. This chunk itself does not call helpers such as register reads/writes or field encode/decode macros.
- The EPF2/EPF3 names mirror PCI/PCIe architectural capability layouts, so semantic interpretation also depends on PCIe configuration-space rules: capability-list chaining, MSI/MSI-X layout, AER write-clear status semantics, BAR sizing rules, ACS/PASID/ARI/TPH enhanced capability behavior, and power-management state rules.
- GPUIOV fields depend on AMD-specific virtualization protocols outside this header. Names such as `HVVM_MBOX_DW*`, `VF*_FB`, scheduler `*_SCH_DW*`, and `P2P_OVER_XGMI_ENABLE` expose field layouts but not ownership, sequencing, or privilege rules.

## Risks And Invariants

- Naming synchronization is the main invariant. Every mask/shift macro must align with the same register token in sibling address headers and with any default-value or generated metadata for NBIO 7.2.0.
- The chunk is generated and highly repetitive. Manual edits can compile cleanly while silently changing hardware interpretation, especially in lane-indexed fields, VF framebuffer index fields, TPH steering entries, and repeated EPF2/EPF3 config-space blocks.
- Lane margining layouts should remain structurally identical across lanes. This chunk starts after the first half of lane 3, so comparing lane 3 completeness requires the previous chunk.
- GPUIOV per-VF framebuffer registers must keep VF index, size, and offset naming aligned. A copy/paste drift such as a `VF<n>` field inside a `VF<m>` register would be difficult to catch at compile time.
- MSI and MSI-X fields include overlapping 32-bit/64-bit forms such as message-data, mask, and pending registers. Consumers must choose the correct field set based on MSI 64-bit capability and config-space layout.
- AER status, mask, and severity registers intentionally use similar field names with different suffixes. Mixing `STATUS`, `MASK`, and `SEVERITY` macros would produce valid bit operations with incorrect side effects.
- Some register fields represent side-effecting or write-one-to-clear hardware status outside the knowledge encoded here. The header defines bit positions only; it does not encode read-only, write-clear, sticky, privilege, or reset behavior.
- PCIe enhanced capability headers use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields. Incorrect `NEXT_PTR` interpretation can break capability-list traversal even if individual field masks are correct.
- EPF2 appears complete in this chunk, while EPF1 and EPF3 are partial. Merged analysis should avoid treating this chunk as the complete per-file view.

## Unresolved Cross-Chunk References

- Lines before 7363 contain the start of `BIF_CFG_DEV0_EPF1_LANE_3_MARGINING_LANE_STATUS`, the preceding lane 3 control register, lanes 0-2, and earlier EPF1 PCIe capability content.
- Lines before this chunk also contain the address-block context for EPF1; this chunk only shows the tail of that block before moving into VF resizable BAR and GPUIOV fields.
- Lines after 9824 contain the remaining `BIF_CFG_DEV0_EPF3_LINK_CNTL` masks, `BIF_CFG_DEV0_EPF3_LINK_STATUS`, later EPF3 PCIe enhanced capability fields, and likely later endpoint-function blocks.
- Exact register addresses and base indices for the field macros are outside this shift/mask chunk and must be resolved through matching NBIO 7.2.0 offset/SMN headers.
- Runtime users that decide whether these fields are read, written, cleared, virtualized, or merely dumped are outside this chunk. The visible include in `nbio_v7_2.c` identifies a consumer file but not every call site or register access path.
- Hardware protocol details for GPUIOV mailbox/scheduler data, VF framebuffer allocation units, and P2P-over-XGMI enablement are not encoded in these masks and must be researched in adjacent chunks or AMDGPU virtualization code.


### chunk_4ca1b005a5ec_0005 lines 9825-12321

# Chunk Research: chunk_4ca1b005a5ec_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 9825-12321

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 shift/mask header for AMDGPU. It contains C preprocessor constants for PCIe/NBIO BIF configuration-space bitfields under `BIF_CFG_DEV0_EPF*` endpoint-function blocks.

The range is data-only macro content. It has no functions, structs, enums, inline helpers, or executable statements. The visible content starts inside the `BIF_CFG_DEV0_EPF3_LINK_CNTL` register definition, continues through the rest of EPF3's PCIe capability and extended-capability field definitions, covers a complete large EPF4 block, and ends inside the `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` register definition.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `BIF_CFG_DEV0_EPF4_DEVICE_CNTL__BUS_MASTER_EN__SHIFT` and `BIF_CFG_DEV0_EPF4_DEVICE_CNTL__BUS_MASTER_EN_MASK`.
- `__SHIFT` macros give the starting bit position of a field. `MASK` macros give the field mask in the register value, usually with an `L` suffix.
- This chunk contains 2,123 visible `#define` lines: 1,063 `__SHIFT` macros and 1,126 `_MASK` matches by text scan. The counts are not expected to pair exactly inside this slice because the requested range starts and ends mid-register.
- EPF3 coverage begins with remaining `LINK_CNTL` masks, then defines `LINK_STATUS`, PCIe capability 2 registers, MSI/MSI-X registers, vendor-specific extended capability, advanced error reporting, BAR extended capability, power budget, DPA, ACS, PASID, ARI, TPH requester capability, and TPH steering table entries 0-63.
- EPF4 coverage is the largest portion. It includes conventional PCI config fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BARs, subsystem IDs, ROM, interrupt metadata), vendor and power-management capabilities, PCIe capability registers, MSI/MSI-X, vendor-specific extended capability, AER, BAR extended capability, power budget, DPA, ACS, PASID, ARI, TPH requester capability, and TPH steering table entries 0-63.
- EPF5 coverage starts at the address block marker `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` and includes the conventional PCI config header plus vendor capability, adapter ID, PM capability list, PM capability, and the beginning of PM status/control.

Major register families visible in this range include:

- PCI command/status and identity fields: vendor/device IDs, revision/class code, header/BIST, BAR1-BAR6, subsystem adapter IDs, ROM base, capability pointers, interrupt line/pin, min grant, and max latency.
- PCI power management: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL` fields such as `POWER_STATE`, `PME_EN`, `DATA_SELECT`, `DATA_SCALE`, `PME_STATUS`, and `PMI_DATA`.
- PCIe device/link capability and control: `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capabilities: MSI address/data/mask/pending fields and MSI-X message control, table, and PBA fields.
- PCIe AER: uncorrectable error status/mask/severity fields, correctable error status/mask fields, advanced error capability/control, header logs, and TLP prefix logs.
- Optional PCIe extended capabilities: vendor-specific, BAR, power budget, dynamic power allocation, access control services, PASID, ARI, and TPH requester/ST table fields.

## Control Flow

There is no runtime control flow in this chunk. It is a declarative bitfield map consumed by driver code at compile time.

The typical consuming flow is:

1. AMDGPU NBIO or PCIe code includes `nbio_7_2_0_sh_mask.h` alongside matching offset/base headers.
2. Register access helpers read or update a hardware/config-space register using an offset macro from another generated header.
3. The code extracts fields with `(value & FIELD_MASK) >> FIELD__SHIFT`, or constructs writes by shifting values into place and masking them.
4. Higher-level driver paths use those extracted or programmed fields to configure PCIe link behavior, power-management state, interrupt delivery, error reporting, and optional PCIe capabilities for a particular endpoint function.

This chunk therefore affects control flow indirectly: an incorrect field position or mask can make later branch decisions and register updates operate on the wrong PCIe/NBIO field.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants describe hardware/configuration state exposed by NBIO BIF configuration-space registers for EPF3, EPF4, and the start of EPF5.
- Consumers may use these fields to observe or change PCI command enablement, bus mastering, interrupt disablement, power state, PME state, PCIe link speed/width/training status, completion timeout behavior, atomic operation controls, LTR/OBFF settings, MSI/MSI-X programming, AER status/masks/severity, ACS/PASID/ARI enablement, DPA power allocation, and TPH steering entries.
- Status fields such as `DL_ACTIVE`, link bandwidth status, MSI pending bits, AER error status, PME status, and DPA status represent hardware-updated state. Control fields such as `BUS_MASTER_EN`, `MEM_ACCESS_EN`, `CPL_TIMEOUT_DIS`, `LTR_EN`, MSI enablement, AER masks, ACS controls, PASID enablement, and TPH requester control can be written by consumers.
- The repeated EPF3/EPF4/EPF5 naming is part of the API. It lets token-pasting or table-based driver code select the same conceptual register layout for different endpoint functions.

## Dependencies

- This header depends on C preprocessor semantics only; the macros are plain numeric constants.
- Correct use depends on matching NBIO 7.2.0 register offset/address definitions from sibling generated headers. This file supplies bit positions and masks, not register addresses.
- Consumers must know the register width and access path. Many fields are 16-bit PCI config-space style values, while AER, BAR, DPA, and other extended-capability fields are commonly 32-bit masks.
- The field names follow PCI/PCIe capability terminology, so semantic interpretation depends on the PCI and PCI Express specifications as implemented by this AMD NBIO generation.
- The EPF blocks are generated copies with function-specific prefixes. Cross-checking against neighboring EPF definitions is useful for detecting copy/generation drift, but identical shape across functions is not proof that every numeric field should always match.

## Risks And Invariants

- The key invariant is exact hardware contract fidelity. Changing any shift or mask can silently corrupt reads or writes to PCIe configuration fields.
- Shift/mask pairs must describe the same field width and position. Chunk-local validation must account for boundaries because this slice starts after the `BIF_CFG_DEV0_EPF3_LINK_CNTL` shifts and stops before all `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` masks are visible.
- Several fields are multi-bit ranges, such as link widths/speeds, timeout values, PME support, OBFF, DPA substate counts, ACS vectors, TPH table locations/sizes, and error pointer fields. Treating them as booleans would lose information.
- Some status/error bits may be write-one-to-clear or hardware-updated in consuming code. The macros do not encode access type, side effects, reset values, or volatility.
- Repeated EPF3 and EPF4 blocks invite mechanical edits, but endpoint-function prefixes are semantically significant. Accidentally mixing an EPF3 mask with an EPF4/EPF5 register can compile while targeting the wrong function's config block.
- Literal widths vary between 8-bit, 16-bit, and 32-bit style masks. Consumers must avoid truncating 32-bit masks such as AER status fields, MSI masks, BAR fields, and capability headers.
- The generated naming convention with double underscores before field names is part of the compile-time API. Renaming or normalizing macro spelling would break token-pasting users.

## Unresolved Cross-Chunk References

- Lines before 9825 contain the opening part of `BIF_CFG_DEV0_EPF3_LINK_CNTL`, including its register comment and field shifts for the two masks visible at the start of this chunk.
- Lines before 9825 also contain earlier EPF3 conventional PCI config, PM, and first-generation PCIe capability fields that this chunk continues from.
- Lines after 12321 contain the remaining `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` masks, the rest of EPF5's PCIe/MSI/AER/extended capability definitions, and later file content.
- The matching offset/address header for NBIO 7.2.0 is outside this chunk, so absolute register locations cannot be resolved here.
- Driver source files that include and apply these masks are outside this range; this chunk alone cannot prove which fields are actively used by Linux AMDGPU paths versus generated but unused.
- Access-type metadata, reset values, and authoritative generation inputs are not visible in this header slice.


### chunk_1d72bf1cb5d3_0006 lines 12322-14805

# Chunk Research: chunk_1d72bf1cb5d3_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 12322-14805

## Scope

This chunk is part of the AMD NBIO 7.2.0 generated register shift/mask header. It contains only C preprocessor constants and register-section comments; there are no functions, structs, enums, storage definitions, includes, or executable statements.

The range starts in the middle of the endpoint-function 5 power-management status/control register, `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL`, containing only the final mask constants for that register. It then continues through the remaining `BIF_CFG_DEV0_EPF5_*` PCIe endpoint-function capability blocks, including MSI/MSI-X, vendor-specific enhanced capability, AER, enhanced BAR control, power budget, DPA, ACS, PASID, ARI, TPH requester control, and TPH steering table entries 0-63.

At line 13459 the chunk switches to `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` and defines the corresponding `BIF_CFG_DEV0_EPF6_*` endpoint-function configuration fields from vendor/device ID through TPH steering table entries 0-63.

At line 14775 it switches again to `// addressBlock: nbio_pcie0_bifplr0_cfgdecp`, begins the `BIFPLR0_*` PCIe/PCI bridge-like configuration namespace, and defines `VENDOR_ID`, `DEVICE_ID`, and `COMMAND` fields. The range ends on the `//BIFPLR0_STATUS` comment before the status field definitions.

## APIs And Exposed Interface

The exposed interface is a generated set of `#define` constants. The naming convention is consistent with other AMD ASIC register headers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field inside a hardware register.
- `<REGISTER>__<FIELD>_MASK` gives the corresponding unshifted bit mask.

Within this line range there are 2127 `#define` entries: 1061 shift constants and 1066 mask constants across 351 register-name groups. The imbalance is caused by the chunk starting in the middle of `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL`, where only trailing masks are present inside this chunk.

Major macro families visible in this chunk include:

- `BIF_CFG_DEV0_EPF5_*`: endpoint-function 5 PCIe capability and enhanced capability metadata, starting with the tail of power-management status/control and continuing through TPH steering table entry 63.
- `BIF_CFG_DEV0_EPF6_*`: endpoint-function 6 PCI header, power management, PCIe device/link capability, MSI/MSI-X, vendor-specific, AER, enhanced BAR, power budget, DPA, ACS, PASID, ARI, and TPH requester/steering-table metadata.
- `BIFPLR0_*`: the beginning of a separate `nbio_pcie0_bifplr0_cfgdecp` address block, with vendor/device ID and command-register field masks/shifts.

The PCI/PCIe semantic areas represented are broad:

- PCI identity/header fields: vendor ID, device ID, command, status, revision ID, class code fields, cache line, latency, header type, BIST, BARs, ROM base, capability pointer, interrupts, min grant, max latency, adapter ID, and vendor capability entries.
- Power management capability fields: capability IDs and pointers, version/support bits, current power state, PME enable/status, data select/scale, and power data.
- PCIe capability fields: device capabilities/control/status, link capabilities/control/status, and PCIe capability 2/link capability 2/control 2/status 2 fields.
- Interrupt capability fields: MSI and MSI-X capability list, message control, message address/data, mask/pending data, MSI-X table, and pending bit array descriptors.
- PCIe enhanced capabilities: vendor-specific, AER, enhanced BAR, power budget, DPA, ACS, PASID, ARI, and TPH requester/steering tables.

The constants are intended to be consumed by register-access and bitfield helper code elsewhere in the driver, typically with companion address definitions from generated `*_d.h` style headers.

## Control Flow

There is no runtime control flow in this chunk. The only sequence is textual grouping:

1. A comment names a hardware register or address block.
2. The register's `__SHIFT` constants are emitted first.
3. The register's `_MASK` constants follow.
4. The next comment starts a new register group.

The main visible boundary transitions are:

- Lines 12322-13452: tail of `BIF_CFG_DEV0_EPF5_*`.
- Lines 13459-14768: `BIF_CFG_DEV0_EPF6_*`.
- Lines 14775-14805: start of `BIFPLR0_*`.

Any runtime behavior is imposed by C files that include this header and use these constants when reading, composing, masking, or writing MMIO/PCI configuration values.

## State And Data Model

This header does not store state. It describes how external hardware state is packed into register bitfields.

The `BIF_CFG_DEV0_EPF5_*` and `BIF_CFG_DEV0_EPF6_*` groups model endpoint PCIe configuration state, including:

- Device identity and PCI command/status state, such as access enablement, bus mastering, parity/SERR response, interrupt disable, capability-list presence, abort/error reporting, and DEVSEL timing.
- BAR sizing/control state for BAR1-BAR6 through enhanced BAR capability/control fields, with support for BAR sizing availability, sizing disables, current BAR size, resize commands, and BAR index selection.
- Device/link capability and negotiated link state, such as payload size, read request size, relaxed ordering, no snoop, FLR, completion timeout, atomic operation support, LTR/OBFF/TPH support, link speed/width, ASPM, retraining, common clock, bandwidth notification, and equalization-related status bits.
- Power-management and dynamic power-allocation state, including D-states, PME, power budgeting, DPA capability, substate power allocation entries 0-7, latency indicator, status, and control.
- Interrupt-delivery state for MSI and MSI-X, including 32-bit and 64-bit message address/data paths, masks, pending bits, MSI-X table offset/BIR, and PBA offset/BIR.
- Error-reporting state through AER uncorrectable error status/mask/severity, correctable error status/mask, ECRC capability/enables, first error pointer, header logs, and TLP prefix logs.
- Access/security/virtualization-adjacent PCIe capabilities, including ACS source validation, translation blocking, P2P request/completion redirect/upstream forwarding/egress control/direct translation, PASID width and enable bits, ARI next-function and function-group fields, and TPH requester/st-table mode fields.
- TPH steering table entries 0-63 for both EPF5 and EPF6, where each table register exposes lower and upper 8-bit steering entries.

The `BIFPLR0_*` tail of the chunk begins modeling a separate PCIe block's configuration state:

- `BIFPLR0_VENDOR_ID` and `BIFPLR0_DEVICE_ID` each expose one 16-bit field.
- `BIFPLR0_COMMAND` exposes standard PCI command bits such as I/O access, memory access, bus mastering, special cycles, memory write invalidate, PAL snoop, parity response, SERR enable, fast back-to-back enable, and interrupt disable.
- `BIFPLR0_STATUS` is named by the final comment, but its field constants are outside this chunk.

## Dependencies

This chunk has no direct textual dependencies such as `#include` lines. Its practical dependencies are external and generated:

- Register address/offset definitions are required from companion generated headers for `nbio_7_2_0`; this file only provides masks and shifts.
- Correct use depends on AMDGPU register access helpers or equivalent kernel code that knows whether a field is read-only, write-one-to-clear, write-preserve, or has side effects.
- The field layout must remain synchronized with the NBIO 7.2.0 hardware specification and with the source generator that emitted both address and shift/mask headers.
- Consumers must use the correct namespace for the targeted function/block. EPF5, EPF6, and BIFPLR0 fields are similar in many places but are not interchangeable symbols.

## Risks

- Bitfield constants are hardware contracts. A wrong shift or mask can silently misprogram PCIe configuration, causing link negotiation issues, interrupt delivery failures, broken power management, incorrect BAR sizing, or incorrect AER reporting.
- EPF5 and EPF6 are highly repetitive. Mechanical generation errors, copy/paste mistakes, or script-level grouping mistakes would be hard to spot by review because many blocks differ only by endpoint-function number.
- The 64-entry TPH steering tables are especially repetitive. An index mismatch would compile normally but could address the wrong steering table slot.
- Some field names include words like `MASK` as part of the hardware field name, and the generated macro suffix adds another `_MASK`, producing identifiers that can be confusing to simple parsers or manual readers.
- The chunk begins and ends on incomplete register groups. Treating this slice as a complete API surface would omit part of `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` and all of the `BIFPLR0_STATUS` field definitions.
- The constants use `L`-suffixed integer literals. This is conventional in these generated headers, but consumers should keep expressions in appropriate unsigned register-width types to avoid sign/width surprises when composing 32-bit masks.

## Unresolved Cross-Chunk References

- Lines before 12322 contain the `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` comment, all of its shift constants, and earlier masks such as `POWER_STATE`, `NO_SOFT_RESET`, `PME_EN`, and `DATA_SELECT`. This chunk starts only with `DATA_SCALE_MASK` and later masks.
- Earlier chunks also contain the beginning of the EPF5 address block, including EPF5 vendor/device/header fields and power-management capability definitions before the status/control tail.
- Lines after 14805 contain the actual `BIFPLR0_STATUS__*` shift and mask definitions and likely continue the rest of the `BIFPLR0_*` configuration-space field map.
- Actual register offsets, reset values, access permissions, and side effects are not present in this `*_sh_mask.h` slice. They require companion address headers, generated register documentation, and the driver access sites that include these macros.
- Runtime use sites are not visible here, so no conclusion can be made from this chunk alone about which EPF5/EPF6/BIFPLR0 fields are programmed by the AMDGPU driver versus merely exposed by generated headers.


### chunk_fe7276987a42_0007 lines 14806-17224

# Chunk Research: chunk_fe7276987a42_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 14806-17224

## Scope

This chunk is a generated C preprocessor register-field definition segment for the NBIO 7.2.0 `nbio_pcie0_bifplr0_cfgdecp` address block. It contains only `#define` macros for `BIFPLR0_*` field shifts and masks, with comment markers naming most registers. There are no functions, structs, enums, runtime branches, or data objects in this range.

The visible range starts at the first `BIFPLR0_STATUS` shift macro. The preceding `BIFPLR0_VENDOR_ID`, `BIFPLR0_DEVICE_ID`, `BIFPLR0_COMMAND`, and the `//BIFPLR0_STATUS` comment are outside this chunk. The range ends after only the first shift for `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT`, so that register's remaining shift and mask macros are outside this chunk.

## APIs And Macro Surface

The exposed API is the generated preprocessor naming contract:

`BIFPLR0_<REGISTER>__<FIELD>__SHIFT`

`BIFPLR0_<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and masks for PCI/PCIe configuration-space fields of the BIFPLR0 root-port-like block. Consumers combine them with matching `cfgBIFPLR0_*` register offsets, usually from `nbio_7_2_0_offset.h`, and AMDGPU register access helpers.

The chunk contains 2,171 `#define` lines across roughly 249 visible register groups. Important visible families are:

- Conventional PCI bridge/config fields from `BIFPLR0_STATUS` through class, header, BIST, bus numbering, I/O and memory windows, prefetchable windows, capability pointer, ROM base, interrupt line/pin, bridge control, and extended bridge control.
- Power management fields in `BIFPLR0_PMI_CAP_LIST`, `BIFPLR0_PMI_CAP`, and `BIFPLR0_PMI_STATUS_CNTL`, including PME support, power state, data select/scale, and PME status/enable.
- Core PCIe capability fields in `BIFPLR0_PCIE_CAP_LIST`, `BIFPLR0_PCIE_CAP`, `BIFPLR0_DEVICE_CAP`, `BIFPLR0_DEVICE_CNTL`, `BIFPLR0_DEVICE_STATUS`, `BIFPLR0_LINK_CAP`, `BIFPLR0_LINK_CNTL`, `BIFPLR0_LINK_STATUS`, `BIFPLR0_SLOT_*`, `BIFPLR0_ROOT_*`, and version-2 device/link/slot capability registers.
- MSI, subsystem ID, and MSI mapping fields in `BIFPLR0_MSI_*`, `BIFPLR0_SSID_*`, and `BIFPLR0_MSI_MAP_*`.
- PCIe enhanced capability families for vendor-specific data, virtual channels, device serial number, Advanced Error Reporting, secondary PCIe/link equalization, Access Control Services, multicast, L1 PM substates, Downstream Port Containment, Root Port PIO, ESM, Data Link Feature, 16GT PHY, lane margining, CCIX, and CCIX ESM control.
- Repeated per-lane groups for PCIe equalization lanes 0-15, 16GT lane equalization lanes 0-15, lane margining control/status lanes 0-15, and 20GT ESM equalization lanes 0-12 plus the partial lane 13 opening at the chunk boundary.

## Control Flow Encoded By Fields

There is no software control flow in the chunk. Hardware and driver sequencing is implied by the field names:

1. PCI/PCIe enumeration and configuration flows use status, command, class/header, bridge window, bus-number, capability pointer, interrupt, and root/slot/device/link control/status fields. This chunk starts after the command register, but status and downstream bridge state are visible.
2. Power-management flow is represented by PM capability and control bits such as PME support, PME enable/status, current power state, bridge support extensions, data select, data scale, and B2/B3 support.
3. Link training and link-management flow is represented by link capability/control/status fields, target link speed, retrain/link disable/common clock controls, ASPM, link bandwidth notification, equalization completion/status, de-emphasis level, and 16GT equalization controls.
4. Error-reporting flow is represented by AER uncorrectable/correctable status, mask, severity, root error command/status, error source ID, header logs, TLP prefix logs, DPC trigger/status fields, and Root Port PIO status/mask/severity/system-error/exception/log fields.
5. Capability-chain traversal is represented by repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields in standard and enhanced capability list registers.
6. Per-lane equalization, margining, and ESM flow is encoded by repeated lane-indexed controls and status fields. Consumers must select the correct lane macro and pair it with the matching lane register offset.
7. CCIX ESM flow is represented by required/optional capability bits, current data rate, calibration complete, enable, calibration trigger, link reach target, retimer present, and equalization timeout fields.

## State Represented

The chunk models the BIFPLR0 PCIe configuration and extended-capability state:

- PCI bridge identity and decode state: revision/class, cache line/latency/header/BIST, primary/secondary/subordinate bus numbers, I/O and memory base/limit windows, prefetchable base/limit upper halves, ROM base, interrupt line/pin, and bridge-control bits.
- Status and error state: PCI status, secondary status, device status, link status, slot status, root status, AER status/masks/severity, DPC status, Root Port PIO status, parity mismatch status, lane error status, and margining status.
- Link and power state: PM capability/control, PCIe device/link/slot/root capability/control, ASPM and L1 PM substate capabilities/controls, data link feature capability/status, and 16GT/20GT/CCIX ESM link-related fields.
- MSI and subsystem metadata: MSI control/address/data fields, subsystem vendor/device identifiers, and MSI mapping support/address fields.
- Enhanced capability metadata: vendor-specific headers, VC resource capability/control/status, device serial number dwords, ACS capability/control, multicast controls and address windows, DLF, 16GT PHY capability, margining capability, and CCIX capability headers.
- Per-lane state: equalization controls for baseline PCIe lanes 0-15, 16GT equalization presets/status fields, lane margining control/status fields, and 20GT ESM DSP/USP transmit preset fields for lanes 0-12, with lane 13 incomplete.

## Dependencies

Visible direct dependencies are the C preprocessor and the inclusion context of the AMDGPU generated ASIC register headers. The macros are not useful by themselves; consumers need:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` for the matching `cfgBIFPLR0_*` register offsets. The offset header contains corresponding names such as `cfgBIFPLR0_STATUS`, `cfgBIFPLR0_LINK_CNTL`, `cfgBIFPLR0_PCIE_CCIX_ESM_CNTL`, and `cfgBIFPLR0_ESM_LANE_*_EQUALIZATION_CNTL_20GT`.
- AMDGPU register read/modify/write helpers and any generated accessor macros that combine offset, mask, and shift values.
- PCIe specification semantics for standard capability fields, AER, ACS, VC, L1 PM substates, DPC, Root Port PIO, lane margining, and link equalization.
- Hardware-generation context. Sibling NBIO headers such as `nbio_7_7_0_sh_mask.h` contain similar `BIFPLR0_*` definitions, but they are separate ASIC contracts and should not be assumed interchangeable.

## Risks And Sharp Edges

- The chunk boundaries are incomplete. `BIFPLR0_STATUS` is missing its local comment marker because the marker is on line 14805, and `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT` is missing its second shift and both masks after line 17224.
- `BIFPLR0_VENDOR_ID`, `BIFPLR0_DEVICE_ID`, and `BIFPLR0_COMMAND` are immediately before this chunk. Any per-file summary of the BIFPLR0 block must include those earlier definitions.
- All symbols are untyped preprocessor macros. A wrong lane, capability, instance, or ASIC-version macro can compile while selecting the wrong hardware field.
- Many repeated fields differ only by lane number, capability family, or speed suffix, for example `PCIE_LANE_*_EQUALIZATION_CNTL`, `LANE_*_EQUALIZATION_CNTL_16GT`, `LANE_*_MARGINING_*`, and `ESM_LANE_*_EQUALIZATION_CNTL_20GT`. Mechanical edits or migrations have high copy/paste risk.
- Status, mask, severity, command, control, and clear-like fields have different hardware semantics even when their bit layouts look parallel. Generic code must not write status or one-shot control bits as if all registers were ordinary read/write storage.
- Reserved-looking full-width fields such as `BIFPLR0_PCIE_CCIX_ESM_OPTL_CAP__RESERVED_MASK` are exposed mechanically by the generator, but should not be treated as supported software controls.
- Mask widths vary between byte, word, and dword shaped registers. Consumers must use the matching register access width/address from the offset layer rather than inferring access size only from the mask literal.

## Unresolved Cross-Chunk References

- Previous lines are required for the full `nbio_pcie0_bifplr0_cfgdecp` opening and for complete `BIFPLR0_VENDOR_ID`, `BIFPLR0_DEVICE_ID`, `BIFPLR0_COMMAND`, and the `BIFPLR0_STATUS` comment marker.
- Next lines are required to complete `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT`, then continue the remaining 20GT ESM lane equalization registers, the 25GT ESM lane equalization series, and later CCIX translation fields visible after this range.
- The offset/address definitions are outside this chunk. The companion offset header is needed to map every `BIFPLR0_*` field macro to a concrete config-space register address.
- Runtime users are outside this chunk. This report cannot determine which of these generated fields are actively programmed by AMDGPU versus included only as a complete hardware register contract.


### chunk_821369ec6230_0008 lines 17225-19650

# Chunk Research: chunk_821369ec6230_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 17225-19650

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It is data-only C preprocessor content: there are no structs, functions, enums, inline helpers, storage definitions, or executable statements.

The range begins in the middle of the `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT` group, continues through the tail of BIFPLR0 20GT lane equalization fields, covers all BIFPLR0 25GT lane equalization groups for lanes 0-15, and then enters `addressBlock: nbio_pcie0_bifplr1_cfgdecp`. Most of the chunk defines `BIFPLR1_*` PCI/PCIe configuration-space field shifts and masks, including conventional PCI header fields, bridge window controls, PCI PM/MSI/SSID capabilities, PCIe base/device/link/slot/root capabilities, advanced error reporting, secondary PCIe features, access control services, multicast, L1 PM substate, DPC, root-port PIO logging, ESM supported-rate capability maps, data-link feature capability, 16GT PHY/equalization fields, lane margining fields, and the start of CCIX capability fields.

The chunk ends at `BIFPLR1_PCIE_CCIX_HEADER_1__CCIX_CAP_REV__SHIFT`, so the rest of `BIFPLR1_PCIE_CCIX_HEADER_1` and later CCIX definitions are outside this range.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The range contains 2,171 `#define` lines: 1,086 visible `__SHIFT` constants and 1,123 visible `_MASK` constants. The mismatch is caused by the requested boundaries starting and ending mid-register group, plus a few groups with only one side visible in this chunk.
- Shift constants specify field bit positions, for example BIFPLR1 command bits at shifts 0-10, PCIe capability-list fields at shifts 0, 16, and 20, and lane-margining payload fields at shift 8.
- Mask constants specify the corresponding bit windows, generally with `L` suffixes such as `0x00000001L`, `0x0000FFFFL`, or `0xFFF00000L`.
- BIFPLR0 lane equalization definitions at the start expose downstream/upstream transmitter preset nibbles for 20GT lanes 13-15 and 25GT lanes 0-15. These consistently use DSP shift 0/mask `0x0F` and USP shift 4/mask `0xF0`.
- BIFPLR1 conventional PCI/bridge definitions include vendor/device IDs, command/status bits, revision/class fields, header/BIST, bus numbers, I/O and memory base/limit windows, prefetchable windows, ROM base, interrupt line/pin, bridge controls, and extension controls.
- BIFPLR1 capability definitions cover vendor capability, adapter ID, power-management capability/status/control, PCIe capability structures, MSI message control/address/data, subsystem ID, MSI map, vendor-specific enhanced capability, virtual channel resources, device serial number, AER, ACS, multicast, L1 PM substate, DPC, data-link feature, 16GT PHY, lane equalization, lane margining, and the beginning of CCIX.
- The ESM capability maps are broad bitmaps of supported explicit speed mode rates. `BIFPLR1_PCIE_ESM_CAP_1` maps 8.0G-10.9G, `CAP_2` maps 11.0G-13.9G, `CAP_3` maps 14.0G-15.9G, `CAP_4` maps 16.0G-18.9G, `CAP_5` maps 19.0G-21.9G, `CAP_6` maps 22.0G-24.9G, and `CAP_7` maps 25.0G-28.0G.
- Repeated lane groups are intentionally regular: PCIe lane equalization for lanes 0-15 uses downstream/upstream port transmit preset and preset-hint fields, 16GT equalization uses DSP/USP transmit preset nibbles, and margining lane control/status uses receiver number, margin type, usage model, and payload fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register-access code and macro helpers elsewhere.

The typical consuming flow is:

1. A C source includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field placement.
2. Code reads a register through SOC15/NBIO helpers or PCIe-port helpers.
3. Field helper macros such as `REG_SET_FIELD` or direct mask/shift expressions use these definitions to isolate or update bitfields.
4. The modified value is written back to the same hardware register, or decoded fields are used to decide feature availability, error state, link state, power-management state, or lane-training state.

No in-tree C reference to these specific `BIFPLR1_*` symbols was visible in the checked AMD driver paths, but `amdgpu/nbio_v7_2.c` includes this header for the NBIO 7.2 implementation and uses the same shift/mask convention for related NBIO fields. These definitions therefore remain part of the generated ABI-like macro surface for token-pasting, debug, and out-of-tree consumers even when not directly referenced by current source text.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to interpret and modify hardware state in NBIO PCIe configuration and capability registers.
- State affected by consumers can include PCI command/status enables, bridge aperture programming, interrupt routing, MSI setup, PCIe device/link/slot/root controls, AER status/masks/severity, root-port PIO error reporting, DPC control/status, L1 PM substate controls, ACS/multicast policy, lane equalization presets, lane margining commands/status, explicit-speed-mode capability reporting, and CCIX capability discovery.
- Mask/shift pairs must agree exactly. For example, a field shifted to bit 20 must pair with a mask covering the same field width at bits 20 and above; otherwise read-modify-write helpers can corrupt adjacent hardware bits.
- Repeated lane fields encode per-lane hardware state. A copy/paste or generation error in a lane number would compile but would make symbolic diagnostics or token-pasted access target the wrong lane field.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header and the matching offset header for the NBIO 7.2 implementation.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies register offsets; this chunk supplies only field shifts and masks.
- Register access depends on AMDGPU helpers and macros such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, and `REG_SET_FIELD`.
- NBIO dispatch comes through `nbio_v7_2_funcs`, selected from discovery and platform code for matching NBIO IP versions.
- Display resource files for DCN 3.0.1 and DCN 3.1 include the NBIO 7.2 offset header; field-level use of this exact BIFPLR1 slice was not visible in the checked display paths.
- Neighbor generated NBIO headers, especially `nbio_7_4_sh_mask.h`, contain closely related PCIe/ESM capability shapes. They can help compare generated patterns but are separate ASIC contracts.

## Risks And Invariants

- This file is generated hardware contract data. Manual edits to a mask, shift, field name, lane number, or register prefix can silently change hardware programming or break token-pasting consumers.
- The chunk starts mid-group: the `BIFPLR0_ESM_LANE_13_EQUALIZATION_CNTL_20GT` comment and some shift definitions are outside the requested range, so local pair-count checks must not treat the partial group as a source defect.
- The chunk ends mid-group at `BIFPLR1_PCIE_CCIX_HEADER_1`; the remaining shifts and masks are in the next chunk, so this requested range is not complete enough for standalone validation of that register.
- Several fields are multi-bit windows rather than single bits, including bus numbers, aperture base/limit values, payloads, ESM timing values, and capability-list pointers. Consumers must not treat every mask as boolean.
- PCIe status and AER fields often have write-one-to-clear or hardware-updated semantics in actual registers. Using these masks in generic write paths without preserving hardware semantics can clear latched errors or acknowledge events unintentionally.
- Lane equalization, ESM, 16GT, 20GT, 25GT, and margining definitions are tightly tied to PCIe/CCIX link-training behavior. Wrong presets, payloads, or status decoding can destabilize link training or produce misleading diagnostics.
- Prefixes matter. Similar field names exist under BIFPLR0, BIFPLR1, and later BIFPLR instances in the same large header; copying a mask from another prefix can compile while addressing a different port or function.

## Unresolved Cross-Chunk References

- Lines before 17225 contain the beginning of the BIFPLR0 20GT lane equalization set, including earlier lanes and the start of lane 13's group.
- Lines after 19650 contain the rest of `BIFPLR1_PCIE_CCIX_HEADER_1`, `BIFPLR1_PCIE_CCIX_HEADER_2`, CCIX capability/control/status fields, and later BIFPLR1 groups.
- Absolute register addresses and address blocks require the matching `nbio_7_2_0_offset.h`; this chunk alone only gives bitfield layout.
- Default/reset values require `nbio_7_2_0_default.h` or another generated source if present; they are not encoded in this shift/mask range.
- Actual hardware side effects require consumer paths in NBIO, PCIe, firmware, and platform initialization code. This chunk does not reveal which of these BIFPLR1 fields are programmed on each ASIC revision.


### chunk_98ca0833ce7e_0009 lines 19651-22079

# Chunk Research: chunk_98ca0833ce7e_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 19651-22079

## Scope

This chunk is a data-only slice of the generated NBIO 7.2.0 shift/mask header. It defines C preprocessor constants for register bitfield positions (`__SHIFT`) and masks (`_MASK`) in PCIe/CCIX/ESM and BIFPLR2 PCI configuration-space registers.

The chunk starts inside `BIFPLR1_PCIE_CCIX_HEADER_1`: the first two shifts for `CCIX_VENDOR_ID` and `CCIX_CAP_REV` are immediately before the requested range, while this chunk begins at `CCIX_CAP_LEN`. It then finishes the visible BIFPLR1 CCIX/ESM group, enters the `nbio_pcie0_bifplr2_cfgdecp` address block, and covers BIFPLR2 standard PCI/PCIe capabilities, advanced PCIe capabilities, ESM capability bitmaps, 16 GT equalization, and the start of PCIe margining lane controls. The chunk ends inside `BIFPLR2_LANE_9_MARGINING_LANE_STATUS`, before that register's mask definitions.

There are no functions, structs, enums, inline helpers, runtime statements, or include directives in this requested range. The visible API is 2,168 `#define` constants.

## APIs And Data Defined

- The public macro API follows the generated naming pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros encode the field's least-significant bit position as a small hexadecimal integer, for example `BIFPLR2_LINK_STATUS__CURRENT_LINK_SPEED__SHIFT 0x0`.
- Mask macros encode the field's bit coverage in the register, for example `BIFPLR2_LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK 0x03F0L`.
- The initial BIFPLR1 part covers CCIX extended speed mode metadata: CCIX headers, ESM capability, required/optional capability, ESM status/control, per-lane 20 GT and 25 GT transmit presets for lanes 0-15, and CCIX transition capability/control.
- The BIFPLR2 `cfgdecp` block starts at line 19877 and defines masks for PCI bridge configuration registers: vendor/device IDs, command/status, class/revision, bridge bus numbering, I/O/memory/prefetch windows, ROM base, interrupt line/pin, bridge control, and vendor/adapter/PMI capability registers.
- The BIFPLR2 PCIe capability set includes device/link/slot/root capability, control, and status registers, plus PCIe Capability 2, Device Control/Status 2, Link Capability/Control/Status 2, and Slot 2 registers.
- Message-signaled interrupt and identity capability macros are present for MSI, SSID, and MSI mapping capability/list registers.
- PCIe extended capability macros cover vendor-specific, virtual channel, device serial number, Advanced Error Reporting, secondary PCIe, ACS, multicast, L1 PM substate, DPC, ESM, data link feature, PHY 16 GT, and margining capability blocks.
- Lane-repeated register families appear in regular sequences: PCIe equalization controls for lanes 0-15, 16 GT equalization controls for lanes 0-15, BIFPLR1 CCIX ESM 20 GT/25 GT per-lane presets for lanes 0-15, and margining control/status pairs for lanes 0-9 partially visible in this range.
- `BIFPLR2_PCIE_ESM_CAP_1` through `BIFPLR2_PCIE_ESM_CAP_7` define dense capability bitmaps for ESM data rates from 8.0G through 28.0G, with one bit per 0.1G step in the visible naming.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly when AMD GPU driver code includes this generated header and uses the constants in register read, write, field extraction, or register-update macros.

Typical consuming flow is:

1. A source file includes the NBIO 7.2.0 register offset header and this matching shift/mask header.
2. Driver code reads or writes a BIFPLR/PCIe register using the generated offset macro from the companion offset header.
3. Field helpers use the `__SHIFT` and `_MASK` constants from this file to compose a field value, extract a field, or update selected bits without disturbing neighboring fields.
4. Hardware state changes through MMIO/config-space access in the consumer; this header only supplies compile-time constants.

Because many registers are capability/status/control pairs, a wrong mask or shift can change driver decisions in later control flow, such as link retraining, power-management feature enablement, AER/DPC handling, ACS/multicast routing, ESM support detection, or PCIe margining handling.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes.
- Its constants describe hardware register layout for BIFPLR1 and BIFPLR2 PCIe-facing NBIO state.
- Consumer-visible hardware state includes PCI command/status bits, bridge window decoding, MSI enablement and message data/address fields, device/link/slot/root status, error-reporting state, virtual-channel resource controls, ACS permissions, multicast controls, L1 PM substate controls, DPC/RP PIO error state, ESM enable/status/capability bitmaps, data link feature state, 16 GT equalization, and PCIe margining controls/status.
- Repeated lane macros are state-indexed by name, not by arrays. Consumers that build per-lane tables rely on exact lane numbers embedded in macro names.
- Several registers expose write-sensitive control/status bits, including command enables, interrupt enables, retrain/control bits, error status/mask/severity bits, DPC software trigger/control, ESM enable/control, and margining command payload fields. This file does not encode access type, side effects, or clear-on-write behavior.

## Dependencies

- This header is generated for AMD NBIO 7.2.0 and must match the corresponding register offset definitions, likely in the companion NBIO 7.2.0 offset header under the same `asic_reg/nbio` tree.
- Consumers depend on AMD register helper macros that pair a register offset with these field masks/shifts, commonly through generated `REG_FIELD`, `REG_GET_FIELD`, `REG_SET_FIELD`, or related bitfield helpers in the AMDGPU/DRM codebase.
- The BIFPLR2 macros mirror PCI/PCIe architectural capability layouts, but their authoritative contract here is the ASIC-generated header, not generic PCI headers.
- The BIFPLR1 CCIX/ESM portion depends on definitions that start before line 19651, especially the beginning of `BIFPLR1_PCIE_CCIX_HEADER_1` and the earlier CCIX capability-list block.
- The margining lane status block depends on lines after 22079 for completion of lane 9 and the later lane entries.
- Semantic interpretation of masks such as DPC trigger reason values, ESM rate support bits, PCIe link speed encodings, and margining command payloads requires PCIe/CCIX specifications or driver code that names the enumerated values; this header only provides bit locations.

## Risks And Invariants

- The primary invariant is exact bitfield fidelity. A one-bit shift or mask error compiles cleanly but can read the wrong status bit or write the wrong control bit in hardware.
- Shift and mask pairs must remain consistent. For a field at shift `n`, the mask must cover the intended width at that position; generated consumers often assume both macros exist and agree.
- Macro names are part of the compile-time API. Token-pasting register helpers can fail to compile if a field name, lane number, speed suffix, or register prefix is changed even when the numeric value is unchanged.
- Repeated per-lane definitions are easy to corrupt by copy/paste. Lane numbers in the register name and field name must match, and the bit positions must remain identical across lanes where the hardware block is uniform.
- The chunk boundaries create false incompleteness if analyzed alone: `BIFPLR1_PCIE_CCIX_HEADER_1` starts before this range, and `BIFPLR2_LANE_9_MARGINING_LANE_STATUS` finishes after this range.
- Several related register families repeat field names across status, mask, severity, syserror, and exception registers. Automated deduplication must preserve register-specific prefixes because identical fields intentionally target different hardware registers.
- Full-width masks such as `0xFFFFFFFFL` and compact low-width masks such as `0xFFFFL`, `0xFF00L`, or `0x0FL` are intentional for raw log, payload, ID, and preset fields; they should not be normalized without checking the generated source.
- Control bits for error handling, DPC, ACS, ESM, and margining can affect link availability or error containment when used by driver code. This header does not document safe programming order, polling requirements, or required read-modify-write rules.

## Unresolved Cross-Chunk References

- Lines before 19651 contain the start of `BIFPLR1_PCIE_CCIX_HEADER_1` and earlier BIFPLR1 CCIX capability-list definitions needed to see the full BIFPLR1 CCIX block.
- Lines after 22079 contain the remaining masks for `BIFPLR2_LANE_9_MARGINING_LANE_STATUS`, subsequent margining lane definitions, and the rest of the generated NBIO header.
- The companion offset header is needed to map these bitfield macros to register addresses.
- Driver call sites that consume these macros are outside this chunk, so exact runtime paths for PCIe initialization, link management, AER/DPC handling, ESM programming, and margining are not visible here.
- Access semantics such as read-only, write-one-to-clear, sticky status, reserved bits, reset values, and required sequencing are not encoded in this chunk and must be recovered from adjacent generated metadata, hardware specifications, or the consumer code.


### chunk_2da69ec505a3_0010 lines 22080-24508

# Chunk Research: chunk_2da69ec505a3_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 22080-24508

## Scope

This chunk is a generated AMD NBIO 7.2.0 register bitfield mask header segment. It contains C preprocessor constants only: 2,168 visible `#define` entries in the requested line range, split into 1,082 `__SHIFT` constants and 1,086 `_MASK` constants. There are no functions, structs, enums, executable statements, local includes, or runtime side effects in this chunk.

The range starts inside the `BIFPLR2_LANE_9_MARGINING_LANE_STATUS` register block with the final four mask definitions. It then completes the tail of the `BIFPLR2` PCIe margining and CCIX/ESM field area, crosses an address-block comment at line 22428 into `nbio_pcie0_bifplr3_cfgdecp`, and defines most of the `BIFPLR3` PCI/PCIe configuration-space capability map through `BIFPLR3_LANE_2_MARGINING_LANE_STATUS`.

## APIs And Exported Surface

The public API is a macro namespace for register field packing and extraction:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.

The visible `BIFPLR2` surface covers:

- PCIe lane margining control/status for lanes 10-15, plus the tail masks for lane 9 status. Each lane uses the repeated fields `RECEIVER_NUMBER`, `MARGIN_TYPE`, `USAGE_MODEL`, and `MARGIN_PAYLOAD`, with matching status fields.
- CCIX capability headers and payloads: `BIFPLR2_PCIE_CCIX_CAP_LIST`, `HEADER_1`, `HEADER_2`, `CAP`, required/optional ESM capabilities, ESM status, ESM control, transfer capability, and transfer control.
- CCIX/ESM equalization controls for lanes 0-15 at 20GT and 25GT. Each per-lane register exposes downstream-port and upstream-port transmit preset fields.

The visible `BIFPLR3` surface covers a PCI bridge/root-port style configuration namespace:

- Standard PCI config header fields: vendor/device IDs, command/status, revision/class code fields, cache-line/latency/header/BIST, secondary/subordinate bus numbering, I/O and memory base/limit fields, prefetchable base/limit upper fields, ROM base, capability pointer, interrupt fields, bridge control, and extended bridge control.
- Vendor, adapter, power management, PCIe, MSI, SSID, MSI-map, vendor-specific, virtual-channel, and device-serial-number capability blocks.
- PCIe device/link capability, control, and status groups: `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe capability version 2 groups `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Advanced Error Reporting groups: uncorrectable/correctable status, masks, severities, AER capability/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- Secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, Downstream Port Containment, root-port PIO, ESM, Data Link Feature, 16GT PHY, and PCIe margining capability blocks.

## Control Flow

There is no C control flow in this chunk. The only ordering is declarative and follows the generated hardware register layout:

1. Complete the remaining `BIFPLR2` lane margining status/control macros and CCIX/ESM capability macros.
2. Begin the `BIFPLR3` address block at line 22428.
3. Define standard PCI configuration fields, then PCIe base capabilities, then extended PCIe capabilities.
4. Continue through repeated per-lane blocks for equalization, 16GT PHY equalization, and margining.

All runtime behavior is supplied by external AMDGPU/NBIO code that includes this header and combines these constants with register-address macros and MMIO/config-space access helpers.

## State And Data Model

This chunk models hardware register state indirectly. It does not allocate, own, or mutate software state.

Important state domains represented here include:

- PCI command/status and bridge state: I/O and memory enable, bus mastering, parity/SERR handling, capability-list presence, bridge bus windows, interrupt line/pin, and bridge control bits.
- PCIe device/link negotiation and control state: payload size, read request size, error reporting enables, relaxed ordering, no-snoop, FLR initiation, link speed/width, ASPM, retraining, slot clock, bandwidth notification, target link speed, compliance, equalization requests, and negotiated link status.
- Interrupt and MSI state: MSI capability metadata, enablement, multiple-message fields, address/data payload fields, and MSI-map support.
- Error reporting state: AER uncorrectable/correctable status, masks, severity classification, ECRC controls, header/TLP prefix logs, root error status, DPC controls/status, and root-port PIO masks/severity/sys-error/exception fields.
- Power and low-power state: PMI capability/status/control, L1 PM substate capabilities and controls, common-mode restore timing, power-on timing, LTR L1.2 thresholds, and PME-related fields.
- Lane training and margining state: per-lane 8GT/16GT equalization controls, 16GT link equalization status/parity mismatch fields, margining port readiness, and per-lane margining request/status fields.
- ESM/CCIX state: ESM data rates, calibration and enable controls, PHY reach/retimer/timeout selections, ESM capability bitmaps, CCIX capability headers, ESM required/optional capability fields, current data-rate status, and CCIX transfer support/control.
- PCIe extended feature state: ACS capabilities/control, multicast controls and address windows, virtual-channel resource capabilities/control/status, data-link feature exchange, and vendor-specific extended capability headers.

Masks use the generated `L` suffix and are intended for register-width integer operations. Some masks occupy high bits such as bit 31, so callers should preserve the existing unsigned register access and bitfield idioms used by the driver.

## Dependencies

- The include guard, file-level provenance, and earlier generated context for `nbio_7_2_0_sh_mask.h` are outside this chunk.
- This file supplies field shifts and masks only. Register offsets/addresses are expected from matching NBIO 7.2.0 offset headers or other generated ASIC register headers.
- Consumers are expected to be Linux AMDGPU/NBIO code using MMIO or PCI config-space access helpers with these generated constants.
- Semantic interpretation depends on AMD NBIO/PCIe/CCIX hardware documentation and on PCI/PCIe capability specifications. This chunk does not encode read-only, write-one-to-clear, sticky, firmware-owned, or sequencing rules.
- The address-block transition at line 22428 shows the `BIFPLR3` macros belong to `nbio_pcie0_bifplr3_cfgdecp`; preceding `BIFPLR2` macros belong to an earlier address block defined outside the requested range.

## Risks And Review Notes

- This is generated hardware contract data. Manual edits are high risk because a wrong mask or shift can compile cleanly while causing incorrect PCIe capability reporting, broken link training, bad error handling, or unintended control writes.
- The range begins mid-register. `BIFPLR2_LANE_9_MARGINING_LANE_STATUS` is incomplete here; only its masks are visible.
- The range ends cleanly after `BIFPLR3_LANE_2_MARGINING_LANE_STATUS`, but the margining lane series clearly continues after this chunk for later lanes.
- Many blocks are mechanically repeated across lanes 0-15 and across speeds such as 16GT, 20GT, and 25GT. These are efficient to audit by pattern, but generator or copy drift in one lane could be hard to spot in normal code review.
- Similar register names appear under `BIFPLR2` and `BIFPLR3`. The prefix is the main namespace boundary; accidental prefix substitution would target a different PCIe logical register block.
- Operationally sensitive fields are present, including `INITIATE_FLR`, `RETRAIN_LINK`, DPC controls, AER masks/severity, ACS control, L1 PM substate control, ESM calibration/enable, CCIX ESM controls, and lane margining/equalization controls. Consumers must respect hardware sequencing and access semantics outside this header.

## Unresolved Cross-Chunk References

- Previous chunk: contains the `//BIFPLR2_LANE_9_MARGINING_LANE_STATUS` comment and its `__SHIFT` definitions before the first visible masks at lines 22080-22083.
- Previous chunk or earlier context: contains the address-block comment and earlier `BIFPLR2` capability and lane margining definitions for lanes before the visible tail.
- Next chunk: likely continues `BIFPLR3` PCIe margining lane control/status definitions beginning with lane 3 and the remaining lanes.
- Other generated headers: matching offset/address definitions for these field masks are not present in this chunk.
- External driver code and hardware documentation are required to determine actual read/write permissions, reset defaults, side effects, firmware ownership, and required sequencing for each field.


### chunk_51127ec836ca_0011 lines 24509-26933

# Chunk Research: chunk_51127ec836ca_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 24509-26933

## Scope

This chunk is a generated NBIO 7.2.0 register bitfield mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,170 `#define` entries across 2,425 source lines. The exported macro convention is the standard AMD register-header shape:

- `REGISTER__FIELD__SHIFT` gives the low bit position for a hardware register field.
- `REGISTER__FIELD_MASK` gives the packed mask for that field.

The chunk starts at the `BIFPLR3_LANE_3_MARGINING_LANE_CNTL` block and continues through the first two field macros of `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT`. It also introduces a new visible address block comment, `addressBlock: nbio_pcie0_bifplr4_cfgdecp`, for the `BIFPLR4_*` PCIe bridge/root-port configuration register namespace.

## APIs And Data Defined

The visible API is a compile-time register-field metadata surface for NBIO PCIe configuration and extended capability blocks.

The first portion completes part of the `BIFPLR3` PCIe logical root block:

- `BIFPLR3_LANE_3_MARGINING_LANE_CNTL` through `BIFPLR3_LANE_15_MARGINING_LANE_STATUS` define per-lane margining command/status fields. Each lane uses the same shape: receiver number, margin type, usage model, and payload, with matching status variants.
- `BIFPLR3_PCIE_CCIX_CAP_LIST`, `BIFPLR3_PCIE_CCIX_HEADER_1`, `BIFPLR3_PCIE_CCIX_HEADER_2`, `BIFPLR3_PCIE_CCIX_CAP`, `BIFPLR3_PCIE_CCIX_ESM_REQD_CAP`, `BIFPLR3_PCIE_CCIX_ESM_OPTL_CAP`, `BIFPLR3_PCIE_CCIX_ESM_STATUS`, and `BIFPLR3_PCIE_CCIX_ESM_CNTL` expose CCIX/ESM capability, status, and control bit layouts.
- `BIFPLR3_ESM_LANE_0_EQUALIZATION_CNTL_20GT` through lane 15, and the parallel `25GT` lane family, expose DSP/USP TX preset fields for high-speed equalization.
- `BIFPLR3_PCIE_CCIX_TRANS_CAP` and `BIFPLR3_PCIE_CCIX_TRANS_CNTL` expose optimized TLP-format support and enable fields.

The majority of the chunk defines the start and most of the extended capability space for `BIFPLR4`:

- PCI-compatible header/configuration fields: vendor/device IDs, command/status, revision/class/prog-interface/cache/latency/header/BIST, bus numbering, IO/memory/prefetch windows, ROM base, interrupt line/pin, bridge control, external bridge control, vendor capability, and subsystem adapter ID.
- Power-management and base PCIe capability fields: `PMI_*`, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root capability-control-status blocks, and PCIe capability version 2 blocks (`DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and empty slot v2 status/cap/control placeholders).
- MSI and vendor-specific capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data fields, `SSID_*`, `MSI_MAP_*`, and `PCIE_VENDOR_SPECIFIC_*`.
- Virtual channel fields: `PCIE_VC_ENH_CAP_LIST`, port VC capability/control/status, and VC0/VC1 resource capability/control/status blocks.
- Device serial number and Advanced Error Reporting fields: device serial enhanced capability, AER capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability-control, header logs, root error command/status, error source ID, and TLP prefix logs.
- PCIe secondary, lane equalization, ACS, multicast, L1 PM substate, and DPC/RP PIO fields: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, `PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15, ACS capability/control, multicast address/block/overlay registers, L1 PM substate capability/control, DPC capability/control/status/source, RP PIO status/mask/severity/system-error/exception, and RP PIO header/prefix logs.
- ESM and data-link-feature fields: `PCIE_ESM_CAP_LIST`, ESM headers/status/control, `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7` bitmap fields covering advertised ESM rates from 8.0G through 28.0G, `PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, and `DATA_LINK_FEATURE_STATUS`.
- 16 GT PHY fields: `PCIE_PHY_16GT_ENH_CAP_LIST`, reserved `LINK_CAP_16GT` and `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, parity mismatch status registers, and the beginning of per-lane `LANE_n_EQUALIZATION_CNTL_16GT` definitions for lanes 0 through 4.

Several visible register families are intentionally repeated by lane, virtual channel, log index, or capability-number suffix. These repeated names are part of the macro API because generated driver code and token-pasting helpers often depend on exact suffix spelling.

## Control Flow

There is no runtime control flow in this chunk. The macros participate in driver control flow indirectly when AMDGPU/NBIO code assembles or decodes hardware register values.

Typical consuming flow:

1. A C file includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field positions/masks.
2. Driver code reads or writes the matching config-space/MMIO register address, often through AMDGPU register helpers.
3. Helper macros or direct mask/shift expressions use the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` definitions to preserve, set, clear, or decode individual fields.

The visible fields describe PCIe bridge/root-port behavior rather than a local software algorithm. They cover link training, bridge windows, MSI, power management, AER, virtual channels, ACS, multicast, L1 substates, DPC, CCIX/ESM, DLF, and per-lane equalization/margining state.

## State And Data Effects

The header chunk has no mutable C state and performs no reads or writes. Its constants describe mutable hardware state:

- `BIFPLR3_LANE_*_MARGINING_*` fields describe lane-margining command and status payloads.
- `BIFPLR3_PCIE_CCIX_*` and `BIFPLR4_PCIE_ESM_*` fields describe capability and control state for CCIX/extended speed-mode negotiation.
- `BIFPLR4_COMMAND`, `STATUS`, bridge-window, IRQ bridge-control, and root/slot/link/device fields describe standard PCI/PCIe configuration state that affects enumeration, memory/IO forwarding, bus-mastering, reset, link control, and error visibility.
- AER/DPC/RP PIO fields describe error status, masking, severity routing, source identification, and captured packet/header logs.
- VC, ACS, multicast, L1 PM substate, DLF, and lane-equalization fields describe negotiated features and lane/link behavior.

The failure mode of an incorrect macro is not local memory corruption in this file. It is silent hardware misprogramming or misdecoding in consumers: a wrong shift or mask may alter the wrong PCIe capability bit, hide an error, misread a status field, or program a different lane/preset than intended.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h`, making it the direct NBIO 7.2 C consumer visible in this tree.
- Display resource files `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` include the matching offset header, but the focused search found no direct inclusion of this mask header from those files.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, supplies `cfgBIFPLR3_*` and `cfgBIFPLR4_*` register-address constants. Examples visible in the matching offset header include `cfgBIFPLR3_PCIE_CCIX_CAP_LIST`, `cfgBIFPLR4_VENDOR_ID`, `cfgBIFPLR4_PCIE_ESM_CAP_LIST`, `cfgBIFPLR4_DATA_LINK_FEATURE_CAP`, and `cfgBIFPLR4_LINK_CNTL_16GT`.
- Register access depends on AMDGPU's common register-field helper conventions, which expect exact macro names and pair shift/mask definitions with register symbols.
- Similar generated NBIO headers exist for other ASIC versions, for example `nbio_7_0_*` and `nbio_7_7_0_*`. Their presence is useful for comparison, but this chunk's NBIO 7.2.0 values must be treated as hardware-specific contract data.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any changed hex mask or shift can compile cleanly while changing how the driver programs PCIe bridge, link, error, DPC, or lane-equalization state.
- Macro names are API. Renaming or changing suffixes such as lane numbers, VC indices, error-status names, or capability numbers can break token-pasting consumers or generated tables even if numeric values remain unchanged.
- Repeated lane families must stay aligned. `BIFPLR3_LANE_3` through `15`, `BIFPLR4_PCIE_LANE_0` through `15`, and `BIFPLR4_LANE_0_EQUALIZATION_CNTL_16GT` onward use regular layouts; a copy/paste mismatch could affect only one lane and be difficult to detect.
- Status/mask/severity register families share similar field names with different semantic roles. For example, uncorrectable error status, mask, and severity use parallel fields; confusing them would alter reporting policy rather than observed status.
- Several fields are full-register masks such as header logs, prefix logs, serial-number words, and reserved 16 GT link-cap/control registers. Consumers must not assume all fields are narrow subfields.
- Some names contain `MASK` both as part of the register or field name and as the generated suffix, for example AER mask registers. These produce macros ending in forms like `_MASK_MASK`; that is expected generated naming, not a duplicate typo.
- This is generated-style hardware data. Manual edits risk divergence from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before this chunk contain `BIFPLR3_LANE_2_MARGINING_LANE_CNTL` and `BIFPLR3_LANE_2_MARGINING_LANE_STATUS`, ending at line 24508. This chunk starts with lane 3, so the full margining-lane family is split across chunks.
- The matching address definitions for the visible macros are outside this file in `nbio_7_2_0_offset.h`; absolute register offsets cannot be derived from this chunk alone.
- The chunk ends mid-register at `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT`, with only `LANE_4_DSP_16GT_TX_PRESET` and `LANE_4_USP_16GT_TX_PRESET` shift definitions visible. The masks for lane 4 and the subsequent 16 GT lane-equalization registers continue after line 26933.
- Later chunks likely continue the `BIFPLR4` 16 GT PHY/lane capability space and may add 32 GT or other higher-speed capability definitions visible in related NBIO generated headers.
- The actual runtime code paths that program or decode these PCIe fields are outside this header chunk. The direct include in `nbio_v7_2.c` establishes availability, but this chunk alone does not show which specific `BIFPLR3` or `BIFPLR4` fields are actively used by the driver.


### chunk_0b1836b63945_0012 lines 26934-29363

# Chunk Research: chunk_0b1836b63945_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 26934-29363

## Scope

This chunk is a generated-style register field mask header segment for AMD NBIO 7.2.0 PCIe/BIFPLR register blocks. It contains preprocessor constants only: no functions, types, executable statements, or inline helpers. The visible API surface is the set of `#define` names consumed by driver code to encode and decode hardware register fields.

The chunk contains 2,170 `#define` entries: 506 under the `BIFPLR4_` prefix and 1,664 under `BIFPLR5_`. Most definitions appear as paired field constants:

- `...__FIELD__SHIFT` gives the bit offset.
- `...__FIELD_MASK` gives the field mask, generally with an `L` integer suffix.

## Register API Surface

The first lines are a partial continuation of `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT`; only the lane 4 DSP/USP 16GT TX preset masks are visible in this chunk. Complete `BIFPLR4_LANE_5_EQUALIZATION_CNTL_16GT` through `BIFPLR4_LANE_15_EQUALIZATION_CNTL_16GT` blocks follow, each exposing downstream and upstream 16GT TX preset fields at shifts `0x0` and `0x4`, with masks `0x0f` and `0xf0`.

The `BIFPLR4_PCIE_MARGINING_ENH_CAP_LIST`, `BIFPLR4_MARGINING_PORT_CAP`, and `BIFPLR4_MARGINING_PORT_STATUS` blocks expose PCIe margining enhanced-capability metadata and readiness bits. Per-lane `BIFPLR4_LANE_N_MARGINING_LANE_CNTL` and `BIFPLR4_LANE_N_MARGINING_LANE_STATUS` blocks cover lanes 0-15. Each lane has receiver number, margin type, usage model, and margin payload fields in both command/control and status form.

The `BIFPLR4_PCIE_CCIX_*` blocks describe a CCIX extended capability: capability-list linkage, vendor header fields, ESM capability support, required and optional ESM data-rate capability masks, ESM status, ESM control, and transaction capability/control bits. The CCIX ESM control block includes data-rate selectors, calibration request, enable, extended equalization phase timeouts, link reach target, retimer presence, and quick equalization timeout selection.

The `BIFPLR4_ESM_LANE_N_EQUALIZATION_CNTL_20GT` and `BIFPLR4_ESM_LANE_N_EQUALIZATION_CNTL_25GT` blocks cover lanes 0-15 at 20GT and 25GT. Each block mirrors the 16GT equalization shape with DSP and USP TX preset shift/mask pairs.

Line 27530 marks an address-block transition to `nbio_pcie0_bifplr5_cfgdecp`. The remainder of the chunk defines `BIFPLR5_` register fields for a PCI/PCIe bridge-like configuration space and extended capability chain:

- Base PCI config identity and command/status: vendor ID, device ID, command bits, status bits, revision/class code bytes, cache line, latency, header type, and BIST.
- Bridge window and interrupt controls: bus numbering, I/O base/limit, memory base/limit, prefetchable base/limit including upper dwords, ROM base, interrupt line/pin, IRQ bridge control, and extended bridge control.
- Capability headers and common capabilities: vendor capability, adapter ID, power-management capability/status, PCIe capability, MSI, SSID, MSI map, vendor-specific extended capability, VC capability/resource controls, and device serial number.
- PCIe device/link/slot/root capability and control/status registers, including Device Cap/Control/Status, Link Cap/Control/Status, Slot Cap/Control/Status, Root Control/Capability/Status, Device Cap2/Control2/Status2, Link Cap2/Control2/Status2, Slot Cap2/Control2/Status2.
- Advanced Error Reporting: extended capability list header, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, root error command/status, error source ID, and TLP prefix logs.
- Secondary PCIe extended capability: link control 3, lane error status, and lane 0-15 equalization controls.
- Access Control Services, multicast, L1 PM substate, Downstream Port Containment, Root Port PIO status/mask/severity/system-error/exception registers, and PIO header/prefix logs.
- PCIe ESM capability list, headers, status/control, and ESM capability bitmap registers. `BIFPLR5_PCIE_ESM_CAP_1` through the visible portion of `BIFPLR5_PCIE_ESM_CAP_7` map per-rate support bits from 8.0G upward.

## Control Flow

There is no C control flow in this chunk. The only sequencing is declaration order, which mirrors hardware register layout:

1. Complete the tail of the `BIFPLR4` PCIe/CCIX/margining/ESM field set.
2. Switch address block to `BIFPLR5`.
3. Enumerate standard PCI config registers.
4. Enumerate PCIe capability and extended-capability field definitions.
5. End mid-register inside `BIFPLR5_PCIE_ESM_CAP_7`.

Any runtime behavior is external: callers include this header and combine these masks/shifts with register read/modify/write helpers elsewhere in the AMDGPU driver.

## State and Data Semantics

The macros encode hardware state fields, not software-owned state. State categories visible here include:

- Link training and equalization state: per-lane TX presets, equalization phase status, link speed controls, link status, and ESM lane equalization at 20GT/25GT.
- PCI bridge configuration state: command enables, bus numbers, address windows, interrupt routing, bridge reset, VGA/ISA routing, parity/SERR behavior, and discard timer status.
- Capability metadata state: `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields used to walk PCI/PCIe capability structures.
- Power-management state: PME, ASPM/L1 substate capabilities and enables, common-mode restore timing, LTR thresholds, and power-on timing.
- Error-reporting state: PCI status bits, AER uncorrectable/correctable status/mask/severity, root error reporting, DPC trigger/status/source ID, Root Port PIO diagnostics, TLP header logs, and TLP prefix logs.
- Isolation/routing state: ACS capability/control, VC resources, multicast window and block controls, MSI/MSI map, and vendor-specific fields.

The mask/shift pair contract is consistent across the chunk: a field value must be shifted by the corresponding `__SHIFT` and masked by the corresponding `_MASK` before use in register writes, and register values must be masked then shifted down for decoding.

## Dependencies

This chunk depends on surrounding generated register headers for complete usability:

- Address constants are not in this `*_sh_mask.h` slice; consumers also need the matching offset/index header for actual register addresses.
- The visible macros are used by AMDGPU/NBIO/PCIe code through ordinary C preprocessor inclusion. There are no local includes or direct references in this chunk.
- Hardware meaning comes from AMD NBIO/PCIe/CCIX register specifications. The header does not validate field values, access permissions, write-one-to-clear behavior, or reset defaults.
- Naming continuity matters: register groups are identified by exact macro spelling such as `BIFPLR5_PCIE_UNCORR_ERR_STATUS__DLP_ERR_STATUS_MASK`. Callers rely on these generated names remaining stable.

## Risks

The chunk is highly repetitive and generated, so copy/paste or generator errors are the main risk. A wrong shift or mask would silently corrupt hardware register programming because no type system checks field widths.

Several fields represent status or error state, including PCI/AER/DPC/PIO status bits. The header only gives bit positions; external code must know whether a bit is read-only, write-one-to-clear, sticky, or side-effecting before writing through a mask.

The line range starts and ends in the middle of logical register families. A per-file report must merge adjacent chunks before making completeness claims for `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT` or `BIFPLR5_PCIE_ESM_CAP_7`.

Some masks use 16-bit, 32-bit, and full-width values with an `L` suffix. Consumers should avoid signed-width assumptions and should use the same integer type conventions as the rest of the AMD register access code.

## Unresolved Cross-Chunk References

The `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT` block begins before this chunk. Its `LANE_4_DSP_16GT_TX_PRESET__SHIFT` and `LANE_4_USP_16GT_TX_PRESET__SHIFT` definitions are outside the requested range.

`BIFPLR4_LANE_0_EQUALIZATION_CNTL_16GT` through `BIFPLR4_LANE_3_EQUALIZATION_CNTL_16GT`, plus the preceding BIFPLR4 link status/parity/equalization context, are outside the lower boundary.

`BIFPLR5_PCIE_ESM_CAP_7` continues after line 29363. This chunk only includes shifts for `ESM_25P0G` through `ESM_26P5G`; later shifts and all visible masks for that register are in the next chunk.

The address and register-offset definitions corresponding to these shift/mask names are not present in this chunk and must be resolved from sibling AMD NBIO register definition headers.


### chunk_5049386e7de0_0013 lines 29364-31802

# Chunk Research: chunk_5049386e7de0_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 29364-31802

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.2.0 shift/mask header. It contains C preprocessor register-field constants for NBIO/PCIe bitfields, not executable C code.

The range starts inside the `BIFPLR5_PCIE_ESM_CAP_7` register field group, continues through the tail of the `BIFPLR5` PCIe extended capability field definitions, then enters the `nbio_pcie0_bifplr6_cfgdecp` address block at line 30081. The `BIFPLR6` portion covers PCI configuration, bridge, PCIe capability, MSI, vendor-specific capability, virtual channel, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC/RP PIO, and early ESM capability field definitions. The range ends inside `BIFPLR6_PCIE_ESM_CAP_5`, before its remaining shifts and masks.

## APIs And Data Defined

- The public surface is a set of `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- This chunk contains 2,166 visible `#define` lines: 1,088 `__SHIFT` constants and 1,078 `_MASK` constants. The mismatch is expected because both ends of the requested range split register-field groups.
- The macros encode bit positions and bit masks for hardware register fields. Consumers use the shift to position field values and the mask to isolate/update fields in MMIO register values.
- The first visible group, `BIFPLR5_PCIE_ESM_CAP_7`, maps ESM advertised data-rate bits from `ESM_26P6G` through `ESM_28P0G` shifts plus masks for `ESM_25P0G` through `ESM_28P0G`; the beginning of that register group is in the previous chunk.
- The `BIFPLR5` tail includes:
  - Data Link Feature capability/status fields and 16 GT PHY capability/list/status/equalization fields.
  - Per-lane 16 GT equalization controls for lanes 0-15, each with downstream/upstream transmit preset fields.
  - PCIe margining capability, port status, and per-lane margining control/status fields for lanes 0-15.
  - CCIX capability/header, required/optional ESM capability, ESM status/control, per-lane 20 GT and 25 GT ESM equalization controls, and CCIX optimized TLP format support/enable fields.
- The `BIFPLR6` block starts with conventional PCI configuration-space fields such as vendor/device IDs, command/status bits, class/revision/header/BIST fields, bus and I/O/memory window fields, bridge control, capability pointers, and interrupt fields.
- The `BIFPLR6` PCIe capability area defines bitfields for power management, PCIe device/link/slot/root capability and control/status registers, Device Capabilities 2/Control 2, Link Capabilities 2/Control 2/Status 2, MSI, SSID, MSI map, vendor-specific extended capability, virtual channel resources, device serial number, and Advanced Error Reporting.
- Later `BIFPLR6` extended capability field groups cover secondary PCIe controls and per-lane equalization, ACS, multicast, L1 PM substates, DPC, Root Port PIO status/mask/severity/system-error/exception fields, and ESM capability/status/control fields.

## Control Flow

There is no runtime control flow in this chunk. It contains only macro definitions.

The indirect consuming flow is:

1. AMDGPU NBIO/PCIe code includes this generated `*_sh_mask.h` header together with matching register-offset headers.
2. Register helper macros use token-pasted names to locate a field's `__SHIFT` and `_MASK` constants.
3. Callers read a register value, mask and shift a field, or build a new field value before writing an MMIO register.
4. Hardware behavior changes according to the touched register, such as PCIe link training/equalization, margining, AER/DPC reporting, MSI capability programming, bridge windows, power management, ACS, multicast, CCIX, or ESM support signaling.

Because the chunk is declarative, all branch decisions, ordering constraints, polling, locking, and actual MMIO side effects are outside this range.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used by consumers to interpret or update hardware register state.
- A correct `MASK`/`SHIFT` pair determines which bits of a 16-bit, 32-bit, or wider logical register field are read or modified.
- The affected hardware state includes PCI command/status enables, bridge bus/window setup, interrupt routing, power management state, PCIe link capability/control/status, slot/root controls, MSI/MSI-map fields, virtual channel resources, AER error status/mask/severity, DPC and RP PIO diagnostics, per-lane equalization controls, margining controls/status, CCIX ESM controls, and ESM data-rate capability bitmaps.
- The generated macro names are part of the ABI between this header and AMDGPU register helper macros; the field constants are not useful independently of the matching register offsets and MMIO access code.

## Dependencies

- This header depends on the generated NBIO 7.2.0 register naming scheme: `BIFPLR5_*` and `BIFPLR6_*` prefixes identify register instances/blocks, and the suffixes identify fields.
- Consumers need the matching NBIO 7.2.0 offset/header definitions that provide register addresses for the same register names. This file supplies only bit positions and masks.
- The macros are intended for AMDGPU/NBIO register access helpers that combine register offsets, masks, and shifts for read/modify/write operations.
- PCIe semantics come from standard PCI/PCIe capability layouts for command/status, bridge configuration, PM, MSI, PCIe capability, VC, AER, ACS, L1 PM substates, DPC, and secondary PCIe capability fields, plus AMD/vendor-specific CCIX/ESM fields.
- The `BIFPLR6` section is introduced by the visible generated comment `addressBlock: nbio_pcie0_bifplr6_cfgdecp`; the surrounding file defines neighboring address blocks and continuation groups outside this chunk.

## Risks And Invariants

- Generated register-map fidelity is the key invariant. A one-bit error in a mask or shift can make consumers read the wrong status bit or write the wrong control bit.
- Shift and mask constants must stay paired by exact macro spelling. Token-pasting consumers generally fail at compile time if names change, but numeric corruption can compile and fail only on hardware.
- Multi-bit masks such as command/status fields, capability version/next-pointer fields, error vectors, and ESM data-rate maps must preserve both width and position.
- Many per-lane groups are intentionally repetitive across lanes 0-15. Copy/paste or generator errors can silently swap lane numbers while retaining plausible masks.
- Some fields use full-register or reserved masks. Tools should not infer that a reserved/full-width mask is dead code; it can still be part of the generated contract.
- The requested line range is not a standalone syntactic unit. It starts after earlier `BIFPLR5_PCIE_ESM_CAP_7` shifts and ends before `BIFPLR6_PCIE_ESM_CAP_5` masks, so local pair-count validation will report false mismatches unless adjacent chunks are included.
- Because these definitions are hardware-facing, safe validation requires comparing against the ASIC register database or exercising the relevant AMDGPU paths on matching hardware; ordinary unit tests are unlikely to cover all bitfields.

## Unresolved Cross-Chunk References

- The start of `BIFPLR5_PCIE_ESM_CAP_7` is before line 29364; this chunk does not show shifts for `ESM_25P0G` through `ESM_26P5G`.
- `BIFPLR5` register groups before this range define earlier ESM capability registers and the broader PLR5 register context.
- `BIFPLR6_PCIE_ESM_CAP_5` continues after line 31802 with additional shifts and the corresponding masks; this chunk stops at `ESM_21P5G__SHIFT`.
- Later chunks likely contain the remainder of `BIFPLR6` ESM capability fields, subsequent address blocks, and the file's closing preprocessor structure.
- The matching offset definitions, base-address tables, MMIO helper implementations, and actual AMDGPU call sites are outside this chunk, so absolute addresses and runtime access order cannot be resolved here.
- The generator/source register database for `nbio_7_2_0_sh_mask.h` is not visible in this range, leaving the authoritative reason for field widths, reserved bits, and repeated per-lane layouts external.


### chunk_3c221b14318f_0014 lines 31803-34283

# Chunk Research: chunk_3c221b14318f_0014

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 31803-34283

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register shift/mask header slice. It contains only C preprocessor constants: `#define <REGISTER>__<FIELD>__SHIFT <bit>` and `#define <REGISTER>__<FIELD>_MASK <mask>`. There are no functions, types, inline helpers, runtime expressions, include directives, or conditional compilation blocks in the selected range.

The range starts inside `BIFPLR6_PCIE_ESM_CAP_5` and ends on the comment for `BIF_BX0_BIF_SLV_TRANS_PENDING_VF`, before that register's field definitions.

## APIs and Defined Surface

The public API surface is the macro namespace exported by this header to AMD GPU driver code that programs NBIO/BIF/RCC PCIe registers. Consumers pair these macros with register-address macros from companion `*_d.h` headers or generated register accessor helpers.

Major macro groups in this chunk:

- `BIFPLR6_PCIE_ESM_CAP_5` through `BIFPLR6_PCIE_ESM_CAP_7`: ESM capability bitmap fields for data-rate steps from 19.0G through 28.0G. The chunk only includes the tail shift definitions for `ESM_21P6G`-`ESM_21P9G` plus all visible masks for `CAP_5`; `CAP_6` covers 22.0G-24.9G; `CAP_7` covers 25.0G-28.0G.
- `BIFPLR6_PCIE_DLF_ENH_CAP_LIST`, `BIFPLR6_DATA_LINK_FEATURE_CAP`, and `BIFPLR6_DATA_LINK_FEATURE_STATUS`: PCIe extended capability list fields, local/remote Data Link Feature support, scaled flow control support, and DLF exchange/valid bits.
- `BIFPLR6_PCIE_PHY_16GT_ENH_CAP_LIST`, `BIFPLR6_LINK_*_16GT`, parity mismatch status, and per-lane `BIFPLR6_LANE_0`-`BIFPLR6_LANE_15_EQUALIZATION_CNTL_16GT`: PCIe 16GT capability/status and lane equalization preset fields.
- `BIFPLR6_PCIE_MARGINING_ENH_CAP_LIST`, `BIFPLR6_MARGINING_PORT_*`, and `BIFPLR6_LANE_0`-`BIFPLR6_LANE_15_MARGINING_LANE_*`: lane margining command/status fields for receiver number, payload, ready status, software control, errors, and margin coordinates.
- `BIFPLR6_PCIE_CCIX_*`: CCIX capability headers, ESM capability/status/control, required/optional data-rate support, ESM calibration/equalization control, 20GT and 25GT per-lane equalization presets, and optimized TLP format support/enable.
- `BIF_BX_PF0_*`: indirect MM and RSMU index/data register fields for the `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1` block.
- `BIF_BX0_*` system decode fields: PCIe index/data windows, SBIOS/BIOS scratch registers, RLC/VCE/UVD interrupt controls, and GFX MMIO register CAM address/remap/completion controls.
- `RCC_STRAP0_*`: strap configuration for BIF, downstream port 0, endpoint function 0, and endpoint function 1. These fields configure link-generation capabilities, VGA/BIOS ROM/memory apertures, SR-IOV/ATS/PASID/MSI/MSI-X/ACS/AER/DPA/PME/FLR capabilities, BAR sizing, class/vendor/device IDs, power-management timers, and link-down behavior.
- `RCC_EP_DEV0_0_*`, `RCC_DWN_DEV0_0_*`, and `RCC_DWNP_DEV0_0_*`: endpoint and downstream PCIe control/status fields for error reporting, interrupt enable/status, hidden configuration decode, DPA, LTR, requester ID, TX/RX overrides, link speed straps, FLR behavior, and downstream link notifications.
- `RCC_DEV0_EPF0_0_*`: endpoint-function RCC error logs, doorbell aperture enable fields, config memory-size/reserved fields, and IOV function identifier/enable fields.
- `RCC_DEV0_0_*`: RCC device-level controls for SR-IOV invalid access interrupts, BACO request disables, reset enable, VDM support, margining parameter capability registers, GPU IOV region/host VM/console IOV settings, peer register ranges, PCIe bus/control sizing, config aperture sizing, XDMA bounds, feature-control exception handling, bus-number lists, peer FB offsets, dev/function lists, link controls, requester ID restore, LTR switch control, and multi-host arbitration.
- `BIF_BX0_*` BIF decode fields near the end: BIF strap, MM indirect-access disable, bus coherency/traffic-class/flush behavior, scratch registers, reset controls, MM config register selector, interrupt control, CLKREQB pad control, BIF feature controls, doorbell control/interrupt control, FB read/write enables, RAS interrupt vector select, and master transaction pending status.

Some comment-only register headings in this range have no field macros in this chunk, including `BIF_BX0_CC_BIF_BX_PINSTRAP0`, `RCC_STRAP0_RCC_BIF_STRAP6`, `RCC_STRAP0_RCC_DEV0_EPF1_STRAP10`, `RCC_STRAP0_RCC_DEV0_EPF1_STRAP11`, `RCC_STRAP0_RCC_DEV0_EPF1_STRAP12`, and `RCC_STRAP0_RCC_DEV0_EPF1_STRAP7`.

## Control Flow

There is no executable control flow. The only ordering is declarative:

1. Register comments identify the current hardware register.
2. One or more `__SHIFT` macros define field start positions.
3. Matching `_MASK` macros define bit masks for those fields.
4. `addressBlock` comments partition register groups by hardware block.

Any runtime control flow is in external driver code that includes this header, reads/writes register values, applies masks, and shifts values into or out of fields.

## State and Hardware Semantics

The state described here is hardware register state, not software-owned state. The macros encode:

- PCIe link capabilities and training state: 16GT link status, lane equalization presets, margining controls/status, CCIX ESM status/control, link speed straps, and link/reset controls.
- PCIe capability advertisement and strap state: device/vendor/class IDs, ACS/AER/ATS/PASID/DPA/MSI/MSI-X/PME/FLR capabilities, BAR/aperture sizing, VGA disable, ROM enable, and SR-IOV VF mapping.
- Interrupt and error-reporting state: RLC/VCE/UVD interrupt controls, endpoint/downstream PCIe interrupt enable/status, AER header-log timer expiration bits, invalid SR-IOV access status, doorbell/RAS interrupt status/clear/disable bits, and RAS vector selection.
- Address translation and aperture state: indirect MM/RSMU windows, PCIe index/data windows, GFX MMIO CAM address/remap/completion tables, doorbell aperture enables, config memory sizes, peer register ranges, peer FB offsets, XDMA lower/upper bounds, GPU IOV regions, and host VM enable.
- Power-management and link-management state: LTR control, PME timer, ASPM/L1/LDN strap timers, emergency power reduction straps, CLKREQB pad fields, immediate PMI disable bits, and BACO request disables.

The macros do not encode reset defaults, access permissions, volatile behavior, or read/modify/write ordering requirements. Those details must come from register documentation, companion generated headers, or driver call sites.

## Dependencies

This chunk depends on external context for meaning and use:

- Companion address-definition headers are needed to map these shift/mask macros to actual MMIO/SMN register offsets.
- Register access helpers elsewhere in the AMDGPU driver are needed to perform reads, writes, and read-modify-write operations.
- The naming convention depends on generated AMD ASIC register schemas: `<block/register>__<field>__SHIFT` and `<block/register>__<field>_MASK`.
- Hardware interpretation depends on NBIO 7.2.0 PCIe/BIF/RCC documentation. The names indicate semantics, but this header alone does not document legal values or side effects.
- Many groups are lane-indexed or instance-indexed (`LANE_0`-`LANE_15`, `*_0`-`*_2`, `PEER0`-`PEER3`, DPA substates 0-7), so consumers must select the macro matching the target hardware lane/function/instance.

## Risks and Edge Cases

- The chunk begins mid-register. `BIFPLR6_PCIE_ESM_CAP_5` field shifts for earlier fields are above line 31803; a merged analysis must combine the previous chunk for the full register definition.
- The chunk ends at a register heading. `BIF_BX0_BIF_SLV_TRANS_PENDING_VF` has no field definitions in this range; its macros continue in the next chunk.
- Because these are raw masks and shifts, incorrect pairing of a field mask with the wrong register address can silently program unrelated bits.
- Several masks cover multi-bit fields (`LOCAL_DLF_SUPPORTED_22_1`, margining coordinates, BAR sizes, bus numbers, payload/read request sizes, aperture sizes, class codes, device IDs, etc.). Call sites must shift and range-check values before OR-ing them into a register value.
- Full-width masks such as `0xFFFFFFFFL` describe entire registers. Read-modify-write code must avoid using them as clear masks unless overwriting the whole register is intended.
- Some masks use `L` suffixed constants up to `0x80000000L`. On targets where `long` width/sign differs, consumers should keep values in unsigned 32-bit register types to avoid sign-extension surprises.
- Comment-only register headings may represent reserved/unimplemented registers or registers whose fields are defined elsewhere. Treating them as complete definitions from this chunk would be misleading.
- Hardware fields with names like `*_CLEAR`, `*_STATUS`, `*_DIS`, `*_RESET_EN`, `*_FLR_*`, `*_ERR_REPORTING_DIS`, and `*_HWINIT_WR_LOCK` likely have side effects or policy implications when written; this header does not specify write-one-to-clear or lock semantics.

## Unresolved Cross-Chunk References

- Previous chunk: complete `BIFPLR6_PCIE_ESM_CAP_5` shifts from `ESM_19P0G` through at least `ESM_21P5G`, and likely preceding `BIFPLR6_PCIE_ESM_CAP_4` context.
- Next chunk: field macros for `BIF_BX0_BIF_SLV_TRANS_PENDING_VF` and subsequent `BIF_BX0` register definitions.
- Companion non-`sh_mask` headers: register addresses and offsets for all names in this range, especially address blocks `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1`, `nbio_nbif0_bif_bx_SYSDEC:1`, `nbio_nbif0_rcc_strap_BIFDEC1`, `nbio_nbif0_rcc_ep_dev0_BIFDEC1:1`, `nbio_nbif0_rcc_dwn_dev0_BIFDEC1:1`, `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1:1`, `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1`, `nbio_nbif0_rcc_dev0_BIFDEC1:1`, and `nbio_nbif0_bif_bx_BIFDEC1:1`.
- Driver call sites: actual semantics for programming margining, CCIX ESM, SR-IOV, doorbells, GFX MMIO CAM, peer FB offsets, and reset/interrupt controls are determined outside this generated macro slice.


### chunk_79980dc78f36_0015 lines 34284-36724

# Chunk Research: chunk_79980dc78f36_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 34284-36724

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header fragment. It contains preprocessor constants only: no functions, types, executable statements, or direct register access helpers. Each macro follows the hardware-register naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

The companion address/register-name definitions are expected elsewhere, commonly in the matching `nbio_7_2_0_offset.h`/related generated headers and in adjacent chunks of this same mask header.

## APIs And Macro Families

### BIF/BX0 and PF0 controls

Lines 34284-34703 expose BIF/BX register fields for slave-transaction pending status, memory-type control, NBIF graphics address LUTs, HDP remap flush controls, and a BIF ring buffer:

- `BIF_BX0_BIF_SLV_TRANS_PENDING_VF__BIF_SLV_TRANS_PENDING_*` starts mid-register at the chunk boundary and masks bits 0-30.
- `BIF_BX0_NBIF_GFX_ADDR_LUT_CNTL` has enable, MSI address mode, and broadcast-mode bits.
- `BIF_BX0_NBIF_GFX_ADDR_LUT_0` through `_15` each define a 24-bit `ADDR` field.
- `BIF_BX0_REMAP_HDP_MEM_FLUSH_CNTL` and `_REG_FLUSH_CNTL` define an aligned address field at bits 2-18.
- `BIF_BX0_BIF_RB_CNTL`, `_BASE`, `_RPTR`, `_WPTR`, and writeback-address registers define ring-buffer enablement, sizing, writeback, arbitration, overflow, and pointer/address fields.
- The `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1:1` address block contributes PF0 BME/atomic error logs, self-ring doorbell GPA aperture base/control, HDP coherency flush/invalidate controls, per-engine HDP request/done bitmaps, PF0 transaction-pending bits, and an address-LUT bypass bit.

The GPU HDP request/done registers use a repeated 32-bit engine bitmap layout: `CP0`-`CP9`, `SDMA0`-`SDMA1`, and `RSVD_ENG0`-`RSVD_ENG19` map one bit per engine. The same bitmap pattern appears for `GPU_HDP_FLUSH_ONLY_REQ`, `GPU_HDP_INVALIDATE_ONLY_REQ`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`.

### RCC EPF0 MSI-X vectors

Lines 34706-34878 define the `nbio_nbif0_rcc_dev0_epf0_BIFDEC2` block for graphics MSI-X table state:

- Vectors 0-3 each have low address, high address, message data, and control/mask-bit fields.
- For each vector, `_1` and `_2` suffixed replicas are present for the address/data/control/PBA views.
- Low message addresses are 4-byte aligned (`MSG_ADDR_LO` shift 2, mask `0xFFFFFFFC`); high addresses and data are full 32-bit fields.
- `RCC_DEV0_EPF0_0_GFXMSIX_PBA`, `_PBA_1`, and `_PBA_2` expose pending bits 0-3.

### GDC control, doorbells, arbitration, and DPM counters

Lines 34880-35035 define `nbio_nbif0_gdc_GDCDEC` fields:

- `GDC0_NGDC_SDP_PORT_CTRL` and SOCCLK variants cover disconnect hysteresis, OBFF urgent early wakeup, ATDMA response-pool count, and reserved credits for VC0/VC5/VC6.
- `GDC0_SHUB_REGS_IF_CTL` can disable setting errors when non-PF MMREG requests are dropped.
- Doorbell status/ranges are defined for NBIF GFX, SDMA0, IH, VCN0, and RLC. Range registers share `OFFSET` at bits 2-11 and `SIZE` at bits 16-20.
- `GDC0_ATDMA_MISC_CNTL` defines arbitration mode and WRR weights for VC6/VC0/VC1.
- `GDC0_BIF_DOORBELL_FENCE_CNTL` gates fence handling for CP, SDMA0/1/2/3/4/5, RLC, and once-trigger behavior.
- `GDC0_S2A_MISC_CNTL` defines 64-bit doorbell support disables for SDMA/CP/RLC plus ATM/RB/HSTR/WRSP arbitration modes.
- `GDC0_SHUBCLK_DPM_CTRL`, read/write weights, and read/write counters expose dynamic power management accounting fields.

### SysHub MMREG and host clock controls

Lines 35038-35080 define `nbio_nbif0_syshub_mmreg_syshubdirect` fields:

- `OBFF_EMU_CFG_SOCCLK` controls OBFF emulated DMA and ATHUB urgent mode.
- `HST_CLK*_SW*_CL*_CNTL` registers repeat `FLR_ON_RS_RESET_EN` and `LKRST_ON_RS_RESET_EN` bits for several host-clock switch/class instances.
- `OBFF_EMU_CFG_SHUBCLK` exposes `URGENT_MERGE_CTRL0`.
- `OBFF_EMU_CFG_NICCLK` appears as a register comment with no fields in this chunk.

### GDC RAS register block

Lines 35085-35594 define `nbio_nbif0_gdc_ras_gdc_ras_regblk`, split into SOC, SHUB, and NIC domains:

- Each domain has an `*_ERR_RSP_CNTL` register with read-response bypass, accumulation selection, forced error-response enable/data, status accumulation, and data-status accumulation fields.
- Each domain has central status bits for L2C/C2L egress-stall and error-event detection.
- `GDCSOC` has leaf 0-5 control/status registers, `GDCSHUB` has leaf 0-3, and `GDCNIC` has leaf 0-2.
- Leaf control registers share a common field template: error-event detect enable, poison error-event/stall enable, parity error-event/stall enable, received-error-event error/stall enable, plus propagation enable bits for error event and egress stall.
- Leaf status registers share a common field template: error-event received, poison/parity error detected, generated error/stall status, and propagated error/stall status.

### GDC reset controls

Lines 35596-35680 define `nbio_nbif0_gdc_rst_GDCRST_DEC` fields:

- `SHUB_PF_FLR_RST` has reset bits for device/function combinations: DEV0 PF0-PF7, DEV1 PF0-PF1, and DEV2 PF0-PF2.
- `SHUB_GFX_DRV_VPU_RST` exposes `GFX_DRV_MODE1_RST`.
- `SHUB_LINK_RESET` exposes reset bits for link ports P0-P3.
- `SHUB_HARD_RST_CTRL` and `SHUB_SOFT_RST_CTRL` share reset enable bits for COR, REG, STY, SDP port, and SION AON reset paths.
- `SHUB_SDP_PORT_RST` covers individual SDP-port reset lines for NBIF/SION, ATHUB host/DMA, ATDMA, MP4SDP, GDC host, NTB host/DMA, and SION AON.

### Root-complex PCI configuration space

Lines 35683-36724 define the start and most of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, exposing PCI/PCIe root-complex configuration-space fields for device 0 root complex 0:

- Basic PCI header fields include vendor/device ID, command/status, revision/class/prog-if, cache line, latency, header type, BIST, BARs, bridge bus numbering, IO/memory/prefetchable windows, interrupt line/pin, bridge controls, and extended bridge control.
- Power-management capability fields include capability list entries, PM capability bits, PME controls/status, B2/B3 support, bus-power enable, and PMI data.
- PCIe capability fields include device, link, slot, root, device2/link2/slot2 registers, with fields for payload/read request sizing, FLR, error reporting, link speed/width, link retrain/control/status, hotplug/slot indicators, CRS, atomic operations, ARI, LTR, OBFF, 10-bit tags, end-to-end TLP prefixes, and emergency power reduction.
- MSI capability fields include MSI enable/multi-vector controls, 64-bit support, per-vector masking capability, extended message data capability/enable, MSI message address/data, and 64-bit data variants.
- SSID and MSI-map capability fields expose subsystem IDs and MSI-map enable/fixed/type bits.
- Vendor-specific enhanced capability fields include VSEC list/header metadata and two 32-bit scratch registers.
- PCIe virtual-channel capability fields include VC capability list, port VC caps/control/status, and VC0/VC1 resource caps/control/status.
- Device serial number enhanced capability exposes low/high 32-bit serial-number halves.
- Advanced Error Reporting fields include enhanced capability metadata; uncorrectable error status/mask/severity; correctable error status/mask; AER capability/control; four TLP header log registers; root error command/status/source ID; and four TLP prefix log registers.
- Secondary PCIe enhanced capability fields include link control 3, lane error status, and lane 0-4 equalization control fields.

The chunk ends at the comment for `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`; its actual field macros fall outside this range.

## Control Flow

There is no runtime control flow in this chunk. The operational flow is external:

1. Driver code includes the generated NBIO mask header and a companion register-offset header.
2. Code constructs register values by shifting field values by `__SHIFT` and masking with `_MASK`, or by testing masked status bits after MMIO/config-space reads.
3. Hardware behavior is driven by the register writes and reads performed by consumers elsewhere in the AMDGPU driver.

Observable sequencing implied by field families includes request/done polling for HDP flushes, status/mask/severity programming for PCIe AER, enable/status patterns for RAS leaves, and reset-enable/reset-line control for SHUB/GDC paths, but this header itself does not implement those sequences.

## State

The state represented here is hardware and PCI configuration state, not C data state:

- BIF ring-buffer configuration and read/write pointers.
- LUT entries and bypass/enabled state for NBIF graphics address translation.
- HDP flush/invalidate request and completion bits per CP/SDMA/reserved engine.
- Doorbell address apertures, doorbell ranges, fence enablement, and doorbell status.
- ATDMA/GDC/SHUB arbitration, credit, DPM weight, and counter fields.
- RAS error-response control, central status, leaf control, and leaf status for SOC/SHUB/NIC domains.
- Function-level, link, hard, soft, and SDP-port reset state.
- PCI root-complex command/status, bridge windows, capabilities, MSI, VC, AER, link training/equalization, and error-log state.

Many fields are status or write-one-to-clear by hardware convention, but the clear semantics are not encoded by these macros. Examples visible here include `CLEAR_*` fields in BME/atomic error logs and PCI/PCIe status/error registers.

## Dependencies

- Consumers depend on exact macro spelling generated from AMD hardware register descriptions. Renaming or normalizing these identifiers would break driver call sites.
- Correct use depends on matching register offsets and register-index definitions outside this chunk. This file supplies only masks/shifts.
- Semantics depend on PCI/PCIe capability layout and AMD NBIO/GDC hardware documentation. The header does not document reset ordering, polling timeouts, side effects, or read/write permissions.
- Repeated layouts imply generated consumers may use pattern-based code or table-driven register definitions, but no such consumers are visible in this chunk.

## Risks

- Boundary risk: the chunk starts in the middle of `BIF_BX0_BIF_SLV_TRANS_PENDING_VF` and ends at the start of `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`; both complete register definitions require adjacent chunks.
- Width risk: masks use both 16-bit-looking and 32-bit-looking constants with `L` suffixes. Consumers must preserve unsigned-width behavior when combining masks such as `0x80000000L`.
- Alignment risk: address fields with shift 2 and masks ending in `...FFFC` require callers to supply aligned values or use established field-prep helpers.
- Repetition risk: per-engine HDP bitmaps, MSI-X vector replicas, RAS leaf replicas, and lane equalization replicas are easy places for off-by-one or wrong-instance macro use in consumers.
- Hardware-side-effect risk: reset, error-clear, AER status, and request/done fields may have write-one-to-clear, self-clearing, or sequencing semantics that are not inferable from mask names alone.
- Generated-header risk: manual edits to this file would likely be lost or diverge from the generated register database.

## Unresolved Cross-Chunk References

- The comment/register header for `BIF_BX0_BIF_SLV_TRANS_PENDING_VF` is before line 34284, so the owning address block and preceding related fields are outside this chunk.
- The `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL` comment is at line 36724, but its shift/mask definitions are outside this chunk.
- Matching offset/address macros for every register in this chunk are outside this file range.
- Consumers that program these fields are outside this header and must be consulted to determine actual initialization order, polling loops, reset sequencing, and error-handling policy.


### chunk_d6b2752a4d05_0016 lines 36725-39169

# Chunk Research: chunk_d6b2752a4d05_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 36725-39169

## Scope

This chunk is a generated AMD NBIO 7.2.0 register bitfield-mask header slice. It contains C preprocessor constants only: no functions, structs, enums, include directives, include guards, or executable statements are visible in the requested range.

The visible API is a set of `#define` constants following the AMD register-header naming convention:

- `REGISTER__FIELD__SHIFT` gives the field's low bit position.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask for that field.

Consumers combine these field constants with matching register-address constants from `nbio_7_2_0_offset.h` and common AMDGPU helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`. This chunk describes fields only; it does not define register offsets, base indices, reset values, access width, or read/write policy.

The requested range starts in the middle of `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL` and ends in the middle of `BIF_CFG_DEV2_RC0_DEVICE_CAP`.

## APIs And Data Defined

### DEV0 RC0 PCIe Extended Capabilities

The first part continues Root Complex 0 device 0 (`BIF_CFG_DEV0_RC0_*`) PCIe extended capability field maps:

- Tail of 8.0 GT/s lane equalization controls for lane 5, then complete lane 6 through lane 15 blocks. Each lane exposes downstream TX preset, downstream RX preset hint, upstream TX preset, and upstream RX preset hint fields with the repeated mask layout `0x000f`, `0x0070`, `0x0f00`, and `0x7000`.
- ACS enhanced capability list fields: capability ID, capability version, and next pointer.
- ACS capability and control fields: source validation, translation blocking, P2P request redirect, P2P completion redirect, upstream forwarding, P2P egress control, direct translated P2P, and egress control vector size.
- Data Link Feature enhanced capability list fields and local/remote DLF support fields, including DLF exchange enable and remote support valid bits.
- 16.0 GT/s PHY enhanced capability list fields, reserved link capability/control dwords, link status bits for equalization completion and phase success, and link equalization request.
- 16.0 GT/s local, RTM1, and RTM2 parity mismatch status bitmaps.
- Per-lane 16.0 GT/s equalization controls for lanes 0-15, with downstream and upstream port transmitter preset fields.
- PCIe margining enhanced capability list, margining port capability/status, and per-lane margining control/status for lanes 0-15. The lane control fields cover receive number, margin type, usage model, margin payload, and go bit; status fields expose software-ready, margin status, received number, and margin payload.

### DEV1 RC0 Configuration And PCIe Capabilities

The chunk then starts address block `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` and defines Root Complex 0 device 1 (`BIF_CFG_DEV1_RC0_*`) PCI/PCIe configuration-space fields.

The base PCI bridge/header area includes:

- Vendor/device IDs, command bits, and status bits.
- Revision ID, programming interface, subclass, base class, cache line, latency, header type, and BIST fields.
- BAR 1 and BAR 2 full-width base-address fields.
- Primary/secondary/subordinate bus numbers, secondary latency timer, I/O base/limit, secondary status, memory base/limit, prefetchable memory base/limit, prefetchable upper base/limit, high I/O base/limit, capability pointer, ROM base, interrupt line/pin, bridge control, and extended bridge control.

The power-management and PCIe capability area includes:

- PM capability list, PM capability, and PM status/control fields for power state, no-soft-reset, PME enable/status, data select/scale, B2/B3 support, bus power enable, and PMI data.
- PCIe capability list and PCIe capability header fields: capability version, device type, slot implemented, and interrupt message number.
- Device capability/control/status fields covering max payload, phantom functions, extended tags, L0s/L1 acceptable latency, role-based error reporting, FLR, error-report enables, relaxed ordering, max payload size, extended tag enable, no-snoop, max read request size, bridge retry, transaction pending, and emergency power reduction detected.
- Link capability/control/status fields covering supported speed and width, ASPM, L0s/L1 exit latency, clock power management, surprise down error, data link active reporting, link bandwidth notification, ASPM optionality, target link speed, retrain/disable/common clock/extended sync controls, hardware autonomous width disable, link bandwidth interrupt enables, link status speed/width/training/slot-clock/data-link-active/bandwidth status, and related reserved fields.
- Slot, root, device capability 2, device control 2, device status 2, link capability 2, link control 2, link status 2, and second-generation slot fields. These fields map PCIe features such as completion timeout, ARI, atomic operations, IDO, LTR, TPH, ten-bit tags, OBFF, end-to-end TLP prefix, emergency power reduction, FRS, supported speed vector, crosslink, DRS, 8 GT/s equalization status, selectable de-emphasis, TX margin, compliance controls, and link equalization phase status.

The interrupt and extended capability area includes:

- MSI capability list, MSI message control, message address/data fields, and extended message data fields for 32-bit and 64-bit forms.
- SSID and MSI map capability fields.
- PCIe vendor-specific enhanced capability list/header and two vendor-specific dwords.
- Virtual Channel enhanced capability and VC0/VC1 resource capability/control/status fields.
- Device serial number enhanced capability and two serial-number dwords.
- Advanced Error Reporting enhanced capability fields: uncorrectable error status, mask, and severity; correctable error status and mask; AER capability/control; four TLP header log dwords; root error command/status/source ID; and four TLP prefix log dwords.
- Secondary PCIe enhanced capability fields, link control 3, lane error status, 8.0 GT/s per-lane equalization controls for lanes 0-15, ACS capability/control, DLF capability/status, 16.0 GT/s PHY fields, 16.0 GT/s per-lane equalization fields, margining capability/status, and per-lane margining control/status for lanes 0-15.

### DEV2 RC0 Configuration Start

The final section starts address block `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` and defines the beginning of Root Complex 0 device 2 (`BIF_CFG_DEV2_RC0_*`) PCI/PCIe configuration-space fields:

- Vendor/device IDs, command bits, status bits, revision/class fields, cache line, latency, header type, and BIST.
- BAR 1 and BAR 2 base-address fields.
- Bus numbering/secondary latency, I/O base/limit, secondary status, memory and prefetchable memory windows, prefetchable upper base/limit, high I/O base/limit, capability pointer, ROM base, interrupt line/pin, bridge control, and extended bridge control.
- PM capability list, PM capability, and PM status/control fields.
- PCIe capability list and PCIe capability header fields.
- Start of `BIF_CFG_DEV2_RC0_DEVICE_CAP`, defining only the shift constants for max payload support, phantom function, extended tag, and L0s acceptable latency within this chunk.

## Control Flow

There is no executable control flow in this range. The chunk is declarative compile-time metadata used to encode and decode hardware register values.

The implicit consuming flow is:

1. An AMDGPU NBIO 7.2 implementation includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field positions and masks.
2. Runtime code reads or prepares a register value using the matching address macro.
3. Helper macros such as `REG_GET_FIELD` or `REG_SET_FIELD`, or direct mask/shift operations, use the constants from this header to isolate or set individual fields.
4. The resulting value is consumed by AMDGPU MMIO/config-space paths outside this header.

Programming order, synchronization, locking, error handling, and hardware access methods are not present in this chunk.

## State And Data Effects

This header has no mutable software state and performs no reads or writes. Its constants describe hardware state and control fields that other code may access.

Important hardware state classes represented here include:

- PCIe equalization and margining state for 8.0 GT/s and 16.0 GT/s lanes.
- ACS routing/isolation capability and control state.
- Data Link Feature exchange/support state.
- Link capability, control, and status state, including retraining, target speed, negotiated speed/width, bandwidth notifications, DRS, and equalization phase status.
- PCI bridge window/resource fields for I/O, memory, prefetchable memory, ROM, and BARs.
- Power-management and PME state.
- MSI message routing fields.
- Virtual Channel resource mappings and arbitration controls.
- Advanced Error Reporting status, masks, severities, logs, root error command/status, and source IDs.

The central invariant is bit-exactness. These macros are source-level hardware contracts; a wrong shift, mask, or register prefix would still compile but could cause consumers to read or program the wrong PCIe/NBIO bit.

## Dependencies

- Matching register-address macros are outside this chunk, normally in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`.
- Runtime users are outside this header. In this repository, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both the NBIO 7.2 offset header and this shift/mask header.
- The constants depend on AMDGPU register helper conventions. Names are part of the API because helpers derive `__SHIFT` and `_MASK` token names from register and field identifiers.
- PCIe semantic dependencies are implicit: many fields mirror PCI Express concepts such as bridge configuration space, PM capability, MSI, AER, ACS, VC, DLF, link equalization, 16 GT/s PHY status, and margining.
- Repeated lane families depend on stable lane numbering from 0 through 15. The same bit layout is repeated across equalization, 16 GT/s presets, and margining lane control/status definitions.
- Repeated DEV0/DEV1/DEV2 RC0 naming depends on matching address-block offsets elsewhere. This file only defines field layout for those symbolic register names.

## Risks And Invariants

- This appears to be generated hardware-contract data. Manual edits risk divergence from the authoritative register database and from the matching offset/default headers.
- The chunk boundaries split two register definitions: the beginning omits the comment and earlier context for `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`, while the end includes only the first four shift constants of `BIF_CFG_DEV2_RC0_DEVICE_CAP`.
- The DEV1 and DEV2 RC0 blocks are large repeated PCI bridge/PCIe capability maps. Copy/paste or generation errors can be hard to notice because many fields have identical bit positions across devices.
- Per-lane definitions are high-risk for off-by-one errors. The lane number embedded in the register name must remain aligned with its neighboring lane blocks and with the address offsets in the matching offset header.
- AER fields are high-risk: incorrect masks can hide or misclassify correctable, nonfatal, or fatal PCIe errors and can corrupt root error source reporting.
- Link control, link status, equalization, 16 GT/s preset, and margining fields are high-risk because consumers may affect link training, retraining, diagnostics, or reported link health.
- PCI bridge window, BAR, and ROM fields use full-width or large masks. Consumers must preserve unrelated bits correctly when performing read/modify/write updates.
- Field names that themselves contain `MASK` produce generated names such as `*_MASK__SHIFT` and `*_MASK_MASK` in AER sections. These are intentional and should not be treated as duplicated suffix mistakes.
- Reserved or all-ones masks, such as DEV0 16 GT/s link capability/control reserved dwords, should be handled cautiously by runtime code even though this header only exposes bit positions and masks.

## Unresolved Cross-Chunk References

- Lines before 36725 contain the `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL` heading and earlier context for the DEV0 RC0 lane equalization family. This chunk starts at lane 5 field definitions without the register comment.
- The DEV0 RC0 base PCI/PCIe capability and AER sections began before this range. This chunk only covers the later extended capability tail for DEV0 RC0.
- DEV1 RC0 starts in this chunk at line 37297 and is largely complete for the PCI/PCIe capability families visible here, but any prior DEV1 context in offset/default headers is outside this chunk.
- DEV2 RC0 starts in this chunk at line 38911 but continues past the requested end. Lines after 39169 complete `BIF_CFG_DEV2_RC0_DEVICE_CAP`, then define `BIF_CFG_DEV2_RC0_DEVICE_CNTL`, `DEVICE_STATUS`, link capability/control/status, and further PCIe extended capabilities.
- Absolute register addresses, base indices, reset values, access permissions, and hardware programming sequences cannot be determined from this chunk alone.


### chunk_cc243ae43b3a_0017 lines 39170-41612

# Chunk Research: chunk_cc243ae43b3a_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 39170-41612

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It exports preprocessor constants only; there are no functions, structs, runtime branches, or direct hardware accesses in this range. The public surface is the set of `#define` names that pair each register field with a `__SHIFT` value and a `_MASK` value. In this chunk there are 2,137 macro definitions across 2,443 source lines, with 1,067 shift macros and 1,070 mask macros.

The chunk begins in the middle of `BIF_CFG_DEV2_RC0_DEVICE_CAP` and ends in the middle of `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`, so both boundaries have unresolved neighboring definitions outside this chunk.

## Exported Register Macro Families

### `BIF_CFG_DEV2_RC0_*` PCIe Root-Complex Configuration

Lines 39170-40524 continue the `BIF_CFG_DEV2_RC0_*` PCIe configuration-space field definitions for device 2/root complex 0. The covered families include:

- PCIe device, link, slot, root, and second-generation capability/control/status registers: `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, `ROOT_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and subsystem capability registers: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data registers, `SSID_CAP_LIST`, `SSID_CAP`, `MSI_MAP_CAP_LIST`, and `MSI_MAP_CAP`.
- PCIe extended capability blocks: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, ACS, data link feature, 16 GT/s PHY, and lane margining capability registers.
- Per-lane repeated definitions for equalization and margining: `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`, `LANE_0_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT`, and `LANE_0_MARGINING_LANE_{CNTL,STATUS}` through `LANE_15_MARGINING_LANE_{CNTL,STATUS}`.

These macros expose masks for capability bits such as FLR, LTR, ACS, AER, DRS, OBFF, 10-bit tags, atomic operations, TLP prefixes, MSI extended data, and link bandwidth notifications. They also expose status and error bits for correctable/uncorrectable AER conditions, root error reporting, header/TLP-prefix logs, lane equalization state, and 16 GT/s parity mismatch status.

### `BIF_BX_PF1_*` and `BIF_BX1_*` Indirect/BIOS/System Registers

Lines 40525-40702 introduce address blocks `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` and `nbio_nbif0_bif_bx_SYSDEC`.

The `BIF_BX_PF1_*` group defines field masks for PF1 MMIO index/data access registers:

- `BIF_BX_PF1_MM_INDEX`
- `BIF_BX_PF1_MM_DATA`
- `BIF_BX_PF1_MM_INDEX_HI`

The `BIF_BX1_*` group defines PCIE index/data windows, SBIOS and BIOS scratch registers, BIF interrupt controls, and GFX MMIO register CAM address/remap/control/completion registers. The interrupt control fields expose RLC, VCE, and UVD interrupt enable, delay, and edge/level selection bits. Scratch and CAM registers are modeled as full-width or narrow address/remap fields.

### `RCC_STRAP1_*` Strap Registers

Lines 40703-41330 define the `nbio_nbif0_rcc_strap_BIFDEC1:1` address block. This is the densest state-configuration region in the chunk. It covers global BIF straps, device 0 downstream-port straps, and endpoint function straps for function 0 and function 1.

The global `RCC_STRAP1_RCC_BIF_STRAP*` fields expose boot/configuration strap state for link generation disabling, VGA/ROM/memory aperture settings, PX capability, error ignoring/reporting behavior, SWUS apertures, hardware/software revisions, DLF/16GT/margining enablement, slot power support, LTR/ASPM behavior, interlocks, power-break timers, and emergency power reduction.

The `RCC_STRAP1_RCC_DEV0_PORT_STRAP*` fields configure downstream-port identity and capabilities, including ARI/ACS/AER, device/subsystem/vendor/class IDs, interrupt pins, max payload and link width, lane reversal, hotplug, power limit, slot number, link speed, DPA/DSN/VC/PME capabilities, MSI, FLR, clock power management, completion timeout, and root-complex advertised capabilities.

The `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*` groups expose endpoint function straps for function enablement, device/vendor/class IDs, D1/D2 support, PASID/ATS/ACS/AER/DPA/DSN/VC capabilities, MSI/MSI-X behavior, PME/FLR/atomic support, aperture sizing, BAR and SR-IOV related behavior, VGA disable, VF mapping, GPUIOV VSEC revision, and register protection.

Some strap register comments have no visible field macros in this slice, such as `RCC_STRAP1_RCC_BIF_STRAP6`, `RCC_STRAP1_RCC_DEV0_EPF1_STRAP10`, `STRAP11`, `STRAP12`, and `STRAP7`; they may be reserved/empty definitions or may be completed in adjacent chunks.

### `RCC_EP_DEV0_1_*` Endpoint PCIe Registers

Lines 41331-41549 define the `nbio_nbif0_rcc_ep_dev0_BIFDEC1` address block for endpoint-side PCIe control.

The covered fields include:

- Scratch and core endpoint PCIe controls: unsupported-request reporting disable, malformed atomic operation behavior, LTR-message UR ignoring, hidden config decoding by generation, immediate PMI disable, and invalid PASID UR ignoring.
- Endpoint interrupt enable/status bits for correctable, non-fatal, fatal, unsupported request, miscellaneous, and power-state-change events.
- TX LTR control fields for snoop/non-snoop short/long values, requirements, LTR suppression outside D0, reset-on-link-down, flow-control checking for L1, and D-state write-data behavior.
- DPA support for function 1 and function 0: substate power allocation entries 0-7, function 0 DPA capability latency units/values, latency indicator, substate status, and compliance mode.
- TX/RX behavior controls: SNR/RO overrides, function-specific TPH disable, requester ID bus/device/function fields, AER error reporting/timer bits, poisoned advisory nonfatal strap, completion timeout disable, short/max prefix ignore, invalid PASID ignore, and RX TPH disable.
- Link speed straps for Gen2/Gen3/Gen4 enablement.

### `RCC_DWN_DEV0_1_*` Downstream PCIe Registers

Lines 41550-41600 define the `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` address block for downstream-side device 0 PCIe controls. The group includes reserved/scratch registers, write lock, unsupported-request reporting disable, LTR-message UR ignoring, extended-tag override, FLR extend mode, immediate PMI disable, completion-timeout relaxed-ordering disable, hidden config decode enables for Gen2/Gen3/Gen4, and downstream function 0 strap fields for function enable, multicast enable, MSI multi-message capability, clock power management, 64-bit master addressing, and master completion timeout.

### `RCC_DWNP_DEV0_1_*` Downstream-Port PCIe Registers

Lines 41601-41612 begin the `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` address block. This chunk fully covers `RCC_DWNP_DEV0_1_PCIE_ERR_CNTL` fields for error reporting disable, AER header log timeout, F0 timer expiry, and immediate error message sending. It only starts `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`; only `RX_IGNORE_MAX_PAYLOAD_ERR__SHIFT` is visible before the chunk ends.

## Control Flow and Data Flow

There is no executable control flow in this header range. The effective data flow is compile-time substitution:

1. A driver source includes this generated `*_sh_mask.h` file, usually with the matching NBIO offset/address header.
2. Call sites read or write an NBIO/PCIe register through MMIO, config-space, SMN, or indexed-access helpers defined elsewhere.
3. The `__SHIFT` constants position field values, and the `_MASK` constants isolate, clear, or test fields.
4. Runtime behavior depends on call-site ordering and hardware semantics, not on this header.

The repeated register families imply common call-site patterns such as read-modify-write for control bits, masked extraction for status/capability reporting, and per-lane loops for equalization or margining, but those loops are not present in this chunk.

## State Represented

The chunk describes several categories of hardware state:

- PCIe capability and control state: payload size, read request size, link speed/width, ASPM/power management, DRS, slot/hotplug, MSI, VC, ACS, DLF, 16 GT/s PHY, and margining/equalization.
- Error-reporting state: AER correctable/uncorrectable status, mask, severity, root error command/status, error source IDs, header logs, TLP prefix logs, endpoint/downstream error-control timers, and interrupt enables/statuses.
- Boot/strap state: strap-derived advertised capabilities, IDs, aperture sizes, link-generation enables/disables, SR-IOV/VF behavior, function enablement, BAR behavior, and power/interlock configuration.
- Scratch/indexed access state: BIOS/SBIOS scratch registers, PCIe index/data apertures, PF1 MMIO index/data windows, and GFX MMIO CAM mapping registers.
- Endpoint/downstream operational state: LTR/DPA/PME behavior, TX/RX error ignore controls, requester ID fields, hidden register decode enables, and FLR timeout extension.

## Dependencies and Integration Points

This file depends on the C preprocessor and on naming consistency with generated AMDGPU register offset headers for NBIO 7.2.0. The macros here are useful only when paired with register address definitions and low-level read/write helpers in other AMDGPU/NBIO code.

Integration points visible from naming:

- `BIF_CFG_DEV2_RC0_*` definitions align with PCI/PCIe configuration-space capability layouts.
- `BIF_BX1_PCIE_INDEX/DATA` and related index registers imply indirect register access through paired index/data windows.
- `RCC_STRAP1_*` definitions mirror boot-time strap state consumed by BIOS/firmware and driver capability detection.
- `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, and `RCC_DWNP_DEV0_1_*` distinguish endpoint, downstream, and downstream-port register blocks for device 0.

The header itself does not include type definitions, helper functions, locking, or register access ordering. Those dependencies are outside this chunk.

## Risks and Correctness Concerns

- Boundary truncation: the chunk starts after the first `BIF_CFG_DEV2_RC0_DEVICE_CAP` shift definitions and ends after only one `RCC_DWNP_DEV0_1_PCIE_RX_CNTL` shift macro. A merged file report must reconcile adjacent chunks before claiming complete register coverage.
- Generated-name fragility: call sites usually depend on exact macro spelling. Any regeneration mismatch, renamed field, or duplicate macro from a different ASIC version can silently change register programming behavior at compile time.
- Width ambiguity: masks use `L` suffixes and are intended as 32-bit field masks, but C type width depends on target ABI. Call sites should use unsigned 32-bit register types when combining these constants.
- Repeated per-lane/per-function definitions are easy to misuse by copy-paste. Lane 0-15 equalization/margining and F0/F1 strap/DPA fields have similar names but are not interchangeable.
- Hardware side effects are not visible here. Bits named as status, error, timer expired, write lock, FLR, reset, or interrupt enable may be write-one-to-clear, sticky, strap-latched, or protected in actual hardware. The masks alone do not encode access semantics.
- Several fields intentionally mask error reporting or ignore malformed/unsupported PCIe traffic. Incorrect use can hide AER, PASID, prefix, payload, completion-timeout, or LTR errors.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `BIF_CFG_DEV2_RC0_DEVICE_CAP`, including its comment and earlier shift definitions. This chunk begins at `BIF_CFG_DEV2_RC0_DEVICE_CAP__L1_ACCEPTABLE_LATENCY__SHIFT`.
- The `BIF_CFG_DEV2_RC0_*` capability list likely starts before this chunk with PM capability and PCIe capability-list fields; line 39170 follows those earlier definitions.
- Empty or comment-only strap entries in this slice may be reserved registers, but adjacent chunks or the paired offset header are needed to confirm address allocation.
- The following chunk must complete `RCC_DWNP_DEV0_1_PCIE_RX_CNTL` masks and any subsequent `RCC_DWNP_DEV0_1_*` registers.
- Register addresses, access methods, reset values, and hardware access semantics are not present in `*_sh_mask.h`; they must be researched in the paired offset/header files and consuming driver code.


### chunk_ed60598222f3_0018 lines 41613-43978

# Chunk Research: chunk_ed60598222f3_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 41613-43978

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 shift/mask header. It contains C preprocessor constants for bit positions and bit masks, not executable code. The range starts inside the `RCC_DWNP_DEV0_1_PCIE_RX_CNTL` field list, continues through several NBIO/RCC/BIF address blocks, and ends inside the `RCC_STRAP2_RCC_DEV0_EPF1_STRAP2` field list.

The visible address blocks are:

- Tail of `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, covering downstream PCIe RX control, link-speed strap fields, link-control notification disables, multi-function strap, and LTR message information.
- `nbio_nbif0_rcc_dev0_BIFDEC1`, covering RCC device/root-complex control, BACO/reset, VDM support, PCIe margining parameters, GPU IOV/host VM, console IOV, peer register and frame-buffer ranges, bus/request sizing, config apertures, XDMA bounds, feature-control bits, bus/dev/function number tracking, requester-ID restore, LTR switch control, and memory-hub arbitration.
- `nbio_nbif0_bif_bx_BIFDEC1`, covering BIF_BX strap/pinstrap, bus control, scratch/reset/interrupt controls, pad controls, doorbell and FB enables, VF enable/status bitmaps, HDP remap flush controls, ring-buffer registers, mailbox index, GPUIOV config sizing, and S5 memory power controls.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, covering PF1 BME status, atomic error logging, doorbell self-ring GPA aperture, HDP coherency flush/invalidate controls, per-engine GPU HDP flush request/done bitmaps, transaction-pending status, LUT bypass, PF mailbox buffers/control/interrupts, and VM/HV mailbox control.
- Start of `nbio_nbif0_rcc_strap_rcc_strap_internal`, covering port straps for devices 0-2, BIF straps, and endpoint-function straps for dev0 function 0 plus the beginning of dev0 function 1.

## APIs And Data Defined

The API surface is the set of `#define` constants named in the generated form:

- `<REGISTER>__<FIELD>__SHIFT`, giving the low bit position of a register field.
- `<REGISTER>__<FIELD>_MASK`, giving the field mask within the 32-bit register value.

There are 2,167 visible `#define` lines in this requested range, grouped under 186 register comments. Consumers use these names with matching register offset constants from `nbio_7_2_0_offset.h` and field helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, and `SOC15_REG_OFFSET`.

Important visible field families include:

- PCIe downstream and RCC control fields: `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`, `RCC_DWNP_DEV0_1_PCIE_LC_SPEED_CNTL`, `RCC_DEV0_1_RCC_BUS_CNTL`, `RCC_DEV0_1_RCC_FEATURES_CONTROL_MISC`, and `RCC_DEV0_1_RCC_VDM_SUPPORT`.
- Virtualization and address-range fields: `RCC_DEV0_1_RCC_GPUIOV_REGION`, `RCC_DEV0_1_RCC_GPU_HOSTVM_EN`, console IOV offset/stride registers, peer register ranges, peer FB offsets, `BIF_BX1_VF_REGWR_EN`, `BIF_BX1_VF_DOORBELL_EN`, `BIF_BX1_VF_FB_EN`, and their status bitmaps.
- Doorbell and interrupt fields: `BIF_BX1_BIF_DOORBELL_CNTL`, `BIF_BX1_BIF_DOORBELL_INT_CNTL`, `BIF_BX1_INTERRUPT_CNTL`, `BIF_BX1_INTERRUPT_CNTL2`, `BIF_BX_PF1_DOORBELL_SELFRING_GPA_APER_*`, and `BIF_BX_PF1_MAILBOX_INT_CNTL`.
- HDP/coherency fields: `BIF_BX1_REMAP_HDP_*_FLUSH_CNTL`, `BIF_BX_PF1_HDP_*_COHERENCY_*_CNTL`, and the wide per-client `BIF_BX_PF1_GPU_HDP_FLUSH_ONLY_REQ`, `BIF_BX_PF1_GPU_HDP_INVALIDATE_ONLY_REQ`, `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, and `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` bitmaps.
- Endpoint strap capability fields: port straps for link speeds, lane counts, ASPM/L1SS, atomic operations, link equalization, hotplug, power management, and target link speed; BIF straps for lane reversal, ASPM timers, compliance behavior, SMN error behavior, emergency power reduction, and power-brake timing; endpoint-function straps for device/vendor IDs, revision IDs, SR-IOV, ARI/AER/ACS/ATS, PASID, page request, MSI/MSI-X, resize BAR, FLR, PME, class code, aperture sizes, VGA disable, VF mapping, and GPUIOV VSEC revision.

Some registers expose whole-register fields, for example `RCC_DWNP_DEV0_1_LTR_MSG_INFO_FROM_EP__LTR_MSG_INFO_FROM_EP_MASK 0xFFFFFFFFL`, config/aperture size masks, mailbox data DWORD masks, and ring-buffer address/data masks. Others expose one bit per client or VF, such as the VF enable/status and HDP flush request/done bitmaps.

## Control Flow

There is no runtime control flow in this chunk. Its effect on control flow is indirect through compile-time macro expansion in driver code:

1. NBIO code includes `nbio_7_2_0_offset.h` and this shift/mask header.
2. Driver routines read a register with a `reg...` offset macro.
3. Field helper macros combine the register value with the matching `__SHIFT` and `_MASK` constants to extract, set, clear, or poll one field.
4. The modified value is written back, or a mask is used as a polling/reference bit in an operation such as HDP flush completion.

For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header and uses the same generated mask convention for NBIO operations such as strap revision reads, FB enable programming, doorbell aperture programming, interrupt control, and HDP flush request/done offsets. This requested slice is mostly the `_DEV0_1`, `BIF_BX1`, and `PF1` side of that generated register family; nearby code also uses analogous `_BX0`/`PF0` symbols.

## State And Data Effects

The chunk itself has no mutable state. The constants describe hardware state fields that consumers may read or modify through MMIO:

- PCIe link, request, completion, and error behavior through RCC and downstream-port control fields.
- PCIe capability advertisement and strap-derived configuration, including speed, lane width, ASPM/L1SS, atomic operation support, FLR, MSI/MSI-X, PASID, ATS/ACS/AER, SR-IOV, BAR/aperture sizing, class/vendor/device IDs, and power-management capability bits.
- GPU virtualization state such as VF register-write, doorbell, and framebuffer access enables/status; console IOV offsets/strides; GPUIOV config sizes; and VF aperture/resize BAR properties.
- Doorbell routing and interrupt generation state, including self-ring GPA aperture base/control and monitor interrupt fields.
- HDP flush/invalidate state, including per-client request/done bits for graphics, SDMA, VCN, JPEG, IH, RLC, semaphores, and related clients.
- Mailbox state for PF1 transmit/receive DWORDs, mailbox control, interrupt enable/status fields, and VM/HV mailbox selectors/status.
- Reset, BACO, S5 memory power, pad, wake, VAUX, clock-request, and power-brake related state.

Because these are bitfield definitions, numeric correctness is the data contract. The source of truth for the absolute register address is outside this chunk in the generated offset header, while this chunk supplies how to interpret the 32-bit value at that address.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h`.
- Matching register address macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`; this chunk only defines fields, not register offsets or base indexes.
- SOC15 access and bitfield helper macros provide the operational dependency layer, including `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- The same register families appear in related generated headers such as `nbif_6_3_1_sh_mask.h` and other NBIO versions. They are useful for comparison but are not interchangeable contracts.
- Hardware meaning depends on the NBIO 7.2.0 register specification and PCIe concepts such as AER, ACS, ATS, PASID, SR-IOV, FLR, MSI/MSI-X, ASPM, LTR, and BAR sizing.

## Risks And Invariants

- Shift and mask pairs must stay consistent. A wrong shift with a correct mask, or vice versa, can silently program the wrong bits.
- Macro names are part of the API. Token-pasting and field-helper consumers require exact register and field spelling, including instance/function suffixes such as `DEV0_1`, `BIF_BX1`, `PF1`, `DEV0_F0`, and `DEV0_F1`.
- Instance numbering is easy to confuse. This chunk contains `_BX1` and `PF1` definitions, while many visible consumers in `nbio_v7_2.c` use analogous `_BX0` and `PF0` definitions; copying masks across instances without checking the matching offset/header family could target the wrong hardware block.
- Many fields are security- or isolation-sensitive: VF access enables, SR-IOV straps, doorbell routing, host VM/IOV controls, ACS/ATS/PASID/page-request bits, and mailbox controls can affect guest isolation, DMA routing, and host/device communication.
- HDP flush request/done masks are synchronization primitives. Missing a client bit, using a request mask as a done mask, or polling the wrong PF instance can cause stale CPU-visible data, hangs, or false completion.
- Strap fields are often sampled/configuration-derived rather than ordinary runtime controls. Treating all strap bits as freely writable runtime state may not match hardware behavior.
- Several comments identify registers with no visible fields in this range, such as `RCC_STRAP2_RCC_BIF_STRAP6`; generated gaps should not automatically be treated as missing implementation.
- Whole-register masks such as `0xFFFFFFFFL` and multi-bit masks such as `0xFFFF0000L` require callers to shift after masking or use helper macros; direct boolean tests can misinterpret encoded fields.

## Unresolved Cross-Chunk References

- The chunk starts after the first field of `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`; `RX_IGNORE_MAX_PAYLOAD_ERR__SHIFT` and the preceding downstream-port context are in the previous chunk.
- The previous address block `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` begins before this range, so the complete downstream-port block cannot be summarized from this chunk alone.
- The chunk ends inside `RCC_STRAP2_RCC_DEV0_EPF1_STRAP2`. Later masks for that register, additional dev0 function 1 strap fields, following endpoint-function strap registers, and the rest of the generated header are outside this range.
- The matching offset definitions for all named registers are outside this chunk in `nbio_7_2_0_offset.h`; absolute MMIO addresses cannot be resolved from this file slice alone.
- Actual read/write sequences, reset ordering, polling loops, and ASIC-specific workarounds are outside this generated header, primarily in NBIO and amdgpu SOC15 implementation files.
- The hardware register database or generator that produced this header is not present in the chunk, so intentional gaps, reserved bits, and strap reset values remain external knowledge.


### chunk_e6dc2530492c_0019 lines 43979-46447

# Chunk Research: chunk_e6dc2530492c_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 43979-46447

## Scope

This chunk is a middle slice of a generated AMD NBIO 7.2.0 register shift/mask header. It contains preprocessor constants only: no C functions, structs, storage, includes, or executable branches. The visible API is the set of `#define` constants that name bit positions with `__SHIFT` and bit masks with `_MASK` for RCC/PCIe endpoint, downstream, and strap registers.

The chunk contains 2,139 `#define` lines. It starts inside `RCC_STRAP2_RCC_DEV0_EPF1_STRAP2`, continues through many endpoint-function strap groups for device/function combinations, then covers RCC port-decode blocks for devices 0, 1, and 2. It ends inside `RCC_DWN_DEV2_DN_PCIE_BUS_CNTL`.

## APIs And Register Surface

The macros are compile-time hardware ABI constants. Driver code that includes this header can combine the `_MASK` and `__SHIFT` values with companion register-address macros to encode values into register writes or extract fields from register reads.

Visible macro families include:

- `RCC_STRAP2_RCC_DEV0_EPF1_STRAP*`: tail of device 0 function 1 strap definitions, including PCIe capability straps such as DPA, DSN, VC, MSI multi-message capability, PASID support, subsystem IDs, MSI/MSI-X enablement, power management, atomic, FLR, PME, interrupt pin, BAR aperture, class code, and vendor ID.
- `RCC_DEV0_EPF2_STRAP*` through `RCC_DEV0_EPF7_STRAP*`: repeated endpoint-function strap definitions for additional functions of device 0. These expose device/revision IDs, function enable bits, D-state support, AER/ACS/ATS/PASID capability fields where present, MSI/MSI-X controls, subsystem/vendor/class IDs, and BAR aperture straps.
- `RCC_DEV1_EPF0_STRAP*` through `RCC_DEV1_EPF5_STRAP*`: similar endpoint-function strap maps for device 1 functions 0 through 5.
- `RCC_DEV2_EPF0_STRAP*` through `RCC_DEV2_EPF2_STRAP*`: similar endpoint-function strap maps for device 2 functions 0 through 2.
- `RCC_DEV0_2_RCC_*`, `RCC_DEV1_RCC_*`, and `RCC_DEV2_RCC_*`: per-device RCC port-decode control fields. These include VDM support, bus control, feature control, link control, common link control, requester-ID restore, LTR switch control, memory-hub arbitration, and PCIe margining parameter controls.
- `RCC_EP_DEV0_2_EP_PCIE_*`, `RCC_EP_DEV1_EP_PCIE_*`, and `RCC_EP_DEV2_EP_PCIE_*`: endpoint PCIe control, interrupt, status, LTR, DPA, requester-ID, error-control, RX/TX, strap, and link-speed fields.
- `RCC_DWN_DEV0_2_DN_PCIE_*`, `RCC_DWN_DEV1_DN_PCIE_*`, and the beginning of `RCC_DWN_DEV2_DN_PCIE_*`: downstream-port control fields for reserved/scratch registers, PCIe control, config control, RX control, bus control, decode-to-hidden-register enables, and downstream strap fields.
- `RCC_DWNP_DEV0_2_*` and `RCC_DWNP_DEV1_*`: downstream-port PCIe error, RX, link-speed, link-control, strap, and LTR message fields.

## Control Flow

There is no executable control flow in this chunk. The logical ordering is generated data layout:

1. Complete the visible tail of device 0 function 1 strap 2 definitions.
2. Emit repeated endpoint-function strap register fields across device 0 functions, device 1 functions, and device 2 functions.
3. Enter address blocks for device-level RCC port-decode registers.
4. For each visible device block, emit endpoint PCIe registers, downstream PCIe registers, and downstream-port helper registers.
5. Stop partway through the downstream device 2 bus-control definitions.

Runtime control flow lives in external AMDGPU/NBIO code that selects a register address, reads or writes it, and applies these constants for field extraction or insertion. This chunk only supplies field geometry.

## State

The chunk defines no mutable software state. It describes hardware state fields such as:

- PCIe endpoint identity and discovery straps: device ID, major/minor revision ID, class code, vendor ID, subsystem ID, subsystem vendor ID, and function enable bits.
- PCIe capability straps: AER, ACS, ATS, DPA, DSN, VC, PASID, MSI, MSI-X, FLR, atomic operation support, resize BAR, PME, D1/D2 support, power enable, clock power management, and auxiliary power support.
- BAR/aperture controls: aperture enable, prefetchable enable, 64-bit BAR selection, and per-function aperture variants.
- Device-level RCC controls: bus-number/device-number/function-number fields, error reporting behavior, atomic routing, extended tag override, poisoned completion behavior, CRS support, LTSSM mode, link-down reset, and margining parameter fields.
- PCIe endpoint runtime/status controls: interrupt enables/status bits for correctable, nonfatal, fatal, user-detected, miscellaneous, and power-state-change events; TX/RX ordering, TPH, PASID error handling, completion timeout, requester ID, LTR, DPA capability/control, PME service timer, and link speed strap enables.
- Downstream-port state: hardware-init write locks, unsupported-request reporting, FLR extension mode, immediate PMI disable, AER completion timeout handling, decode to hidden registers, downstream strap function enablement, and LTR message info.

Most masks are 32-bit values with an `L` suffix, matching the generated header convention. Some fields are single-bit flags, while others are packed multi-bit fields such as ID values, MSI multi-message capability, PASID width, bus/device/function IDs, AER header log timeout, DPA latency/allocation, and PCIe margining parameters.

## Dependencies

Direct dependencies are limited to the C preprocessor and the generated AMD register-header naming convention. Useful interpretation depends on adjacent generated files and driver call sites:

- Companion NBIO 7.2.0 register offset/address headers provide the actual register addresses that pair with these field masks and shifts.
- AMDGPU NBIO, PCIe, SR-IOV, reset, power-management, and error-handling code supplies the read-modify-write sequences that use these constants.
- Hardware documentation or generator metadata is required for reset values, legal field values, side effects, access permissions, and sequencing constraints.

The `addressBlock` comments visible in the chunk identify generated register-map regions such as `nbio_nbif0_rcc_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_dwn_dev0_RCCPORTDEC`, and analogous device 1/device 2 blocks. The comments are not consumed by C, but they are useful for correlating the macros with hardware register-map partitions.

## Risks

- This is hardware ABI data. Any incorrect shift or mask can silently program the wrong PCIe capability, error path, interrupt bit, requester ID, LTR field, DPA value, or link-control field.
- The chunk is highly repetitive across devices and functions. Manual changes risk desynchronizing equivalent fields between `DEV0`, `DEV1`, `DEV2`, and endpoint functions.
- Some register comments appear without fields in this line range, such as empty `STRAP7`, `STRAP10`, `STRAP11`, and `STRAP12` markers. A consumer should not infer a complete register field map from comments alone.
- Similar names are easy to confuse: endpoint blocks (`RCC_EP_*`), downstream blocks (`RCC_DWN_*`), downstream-port blocks (`RCC_DWNP_*`), and strap blocks have overlapping PCIe terms but different hardware scope.
- Several masks cover full 32-bit registers (`0xFFFFFFFFL`) for reserved or scratch registers. Code must preserve reserved bits unless the hardware contract says a full-width write is valid.
- Field availability differs by function. For example, some functions expose ATS, DSN, aperture, or strap fields that other function groups in the chunk do not visibly define.

## Unresolved Cross-Chunk References

- The chunk begins at line 43979 inside `RCC_STRAP2_RCC_DEV0_EPF1_STRAP2`. Earlier shift definitions for the same register, including no-soft-reset, resize BAR, PASID width, MSI per-vector mask capability, AER, ACS, and ATS fields, are in the previous chunk.
- The chunk ends at line 46447 inside `RCC_DWN_DEV2_DN_PCIE_BUS_CNTL`. The mask for `AER_CPL_TIMEOUT_RO_DIS_SWDN` and following `RCC_DWN_DEV2_DN_PCIE_CFG_CNTL`, downstream strap, and `RCC_DWNP_DEV2_*` definitions continue in the next chunk.
- Register address macros are not present in this shift/mask header slice; they must be resolved from the matching NBIO 7.2.0 offset/address header.
- The actual users of these macros, legal values, write ordering, reset defaults, and ASIC feature gating are not visible here and must be resolved from AMDGPU NBIO/PCIe call sites or hardware reference material.


### chunk_bb4fd61654ef_0020 lines 46448-48790

# Chunk Research: chunk_bb4fd61654ef_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 46448-48790

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register shift/mask header slice. It contains C preprocessor constants only: visible API items are `#define` macros for bitfield shifts (`REGISTER__FIELD__SHIFT`) and masks (`REGISTER__FIELD_MASK`). There are no functions, structs, enums, include directives, executable statements, or mutable C data in this range.

The range starts at the tail of `RCC_DWN_DEV2_DN_PCIE_BUS_CNTL`, continues through the last visible `rcc_dwn_dev2` downstream-port fields, covers the complete `nbio_nbif0_rcc_dwnp_dev2_RCCPORTDEC` block, then covers almost all of the large `nbio_nbif0_bif_misc_bif_misc_regblk` block. It ends inside `nbio_nbif0_bif_rst_bif_rst_regblk`, after the first seven `BIF_GFX_DRV_VPU_RST` shift definitions but before that register's masks and later reset-control registers.

This chunk contributes 2,190 `#define` lines and 124 visible register-comment markers.

## APIs And Data Defined

- `RCC_DWN_DEV2_DN_PCIE_*` tail macros define downstream device 2 PCIe decode and strap fields, including hidden register decode enablement by generation, function 0 enable/multicast/MSI multi-capability strap bits, clock power-management strap, 64-bit master address strap, and master completion timeout strap.
- `RCC_DWNP_DEV2_*` macros define the downstream-port device 2 RCC port decoder fields for PCIe error reporting, AER header log timeout and timer expiry, immediate error-message sending, RX error ignore/timeout behavior, link-speed generation straps, link-bandwidth/state-change notification disable bits, multifunction strap, and LTR message information from the endpoint.
- `NBIF_STRAP_BIOS_CNTL`, `MISC_SCRATCH`, `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, and `OUTSTANDING_VC_ALLOC` expose basic NBIF strap, scratch, interrupt-line, and outstanding virtual-channel allocation fields.
- `BIFC_MISC_CTRL0` and `BIFC_MISC_CTRL1` define broad BIF controller behavior switches and status/reporting controls for DMA, GSI, GMI, HST, SDP, atomic request handling, completion buffer behavior, PCIe capability protection, BME-drop policy, poison/error reporting, and request-attribute masking.
- `BIFC_BME_ERR_LOG`, `BIFC_RCCBIH_BME_ERR_LOG0`, and `BIFC_RCCBIH_BME_ERR_LOG1` provide per-device/function status and clear bits for DMA/RCCBIH activity while bus-master enable is low.
- `BIFC_DMA_ATTR_OVERRIDE_DEV*_F*_F*` and `BIFC_DMA_ATTR_CNTL2_DEV*` define repeated per-device/function controls for IDO, relaxed ordering, SNR, block-level behavior, and additional DMA attribute override selection across dev0 functions 0-7, dev1 functions 0-7, and dev2 functions 0-7.
- `BME_DUMMY_CNTL_0` and `BME_DUMMY_CNTL_1` define dummy response status controls for selected device/function combinations, including dev0/dev1 and dev2 ranges.
- `BIFC_HSTARB_CNTL`, `BIFC_GSI_CNTL`, `BIFC_PCIEFUNC_CNTL`, `BIFC_PASID_CHECK_DIS`, `BIFC_PASID_STS`, `BIFC_ATHUB_ACT_CNTL`, `BIFC_SDP_CNTL_0`, `BIFC_SDP_CNTL_1`, and `BIFC_SDP_CNTL_2` cover host arbitration, GSI/SMN request and response arbitration, PCIe function identity, PASID checks/status, ATHUB active transaction behavior, and SDP disconnect hysteresis/disconnect policy.
- `BIFC_PERF_CNTL_0`, `BIFC_PERF_CNTL_1`, and the four `BIFC_PERF_CNT_*` value registers define enable/reset/select fields and 32-bit readback masks for MMIO read/write and DMA read/write performance counters.
- `NBIF_REGIF_ERRSET_CTRL`, `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, and `NBIF_HST_MISC_CTRL` define register-interface error behavior and NBIF power-gating master/slave/misc/host controls.
- `SMN_MST_*` and `SMN_MST_EP_*` macros define SMN master behavior for upstream/downstream paths and per-endpoint/per-function policy: zero-byte-enable read/write enablement, posted-mask enablement, multi-transaction-ID disablement, and error-response data fill behavior.
- `BIF_SELFRING_*`, `NBIF_STRAP_WRITE_CTRL`, `NBIF_INTX_DSTATE_MISC_CNTL`, `NBIF_PENDING_MISC_CNTL`, `BIF_GMI_WRR_WEIGHT*`, and `NBIF_PWRBRK_REQUEST` define interrupt/vector IDs, one-time strap-write enable, INTx/PMI D-state policy, FLR pending check disable controls, GMI weighted round-robin request weights, and power-break request bits.
- `BIF_ATOMIC_ERR_LOG_DEV*_F*`, `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, and `BIF_PASID_ERR_CLR` provide per-device/function atomic/PASID error status and clear fields.
- `OBFF_EMU_CFG`, `EP*_INTR_URGENT_CAP`, and `EP_PEND_BLOCK_MSK` define optimized-buffer-flush/fill emulation interrupt enablement, endpoint function urgent interrupt modes, and endpoint pending-block masks.
- `NBIF_VWIRE_CTRL`, `NBIF_SMN_VWR_*`, and `NBIF_SDP_VWR_*` define virtual-wire control, reset-delay, posted/block-level policy, per-set change disable/reset override/trigger fields, and write-trigger disable fields for SMN and SDP virtual-wire paths.
- `NBIF_MGCG_CTRL_LCLK` and `NBIF_DS_CTRL_LCLK` define LCLK medium-grain clock-gating and deep-sleep control fields, including enable, mode, hysteresis, and disable bits for HST/DMA/register/AER subdomains.
- `NBIF_SHUB_TODET_*` defines system hub timeout-detection enablement, AER logging, timer unit/count, client enable/status, and sync-flood control fields.
- `BIFC_*_POOLCRED_ALLOC`, `DISCON_HYSTERESIS_HEAD_CTRL`, `BIFC_PCIE_BDF_CNTL*`, and `BIFC_EARLY_WAKEUP_CNTL` define pooled credit allocation per virtual channel, disconnect hysteresis high bits, non-PCIe-function BDF class fields, and early wakeup controls.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, and the start of `BIF_GFX_DRV_VPU_RST` define reset enable/request bits for DSPT, endpoint config/private/sticky domains, SDP ports, SION always-on reset, strap reload/reset, SWUS shadow reset, core sticky/core reset, and driver-mode1 PF/VF reset controls. `BIF_GFX_DRV_VPU_RST` is incomplete at the chunk end.

## Control Flow

There is no runtime control flow in this chunk. The control-flow impact is indirect:

1. AMDGPU/NBIO code includes this header with the matching offset header.
2. Register access helpers combine a register address macro, a `__SHIFT` macro, and a `_MASK` macro to encode or decode 32-bit MMIO/SMN/PCIe register fields.
3. Callers perform read/modify/write, polling, status-clear, reset, or clock/power programming sequences based on the resulting constants.
4. Incorrect constants here would compile successfully in many cases but would steer later code to touch the wrong hardware bits.

Representative consumer surface visible outside the chunk includes `amdgpu/nbio_v7_0.c` and related NBIO files using `NBIF_MGCG_CTRL_LCLK__NBIF_MGCG_EN_LCLK_MASK` and `NBIF_MGCG_CTRL_LCLK__NBIF_MGCG_REG_DIS_LCLK_MASK` around `RREG32_PCIE`/`WREG32_PCIE` LCLK clock-gating updates.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its macros describe hardware state that consumers may read, write, set, clear, or poll. A single macro pair defines how software packs a specific field into a 32-bit register value.
- Visible state domains include PCIe downstream error handling and link capability straps, NBIF interrupt routing, DMA/host outstanding VC allocation, BIF controller ordering/arbitration/atomic/PASID policy, BME and PASID error latches, performance counter enable/reset/select/readback state, SMN/SDP virtual-wire trigger/reset behavior, LCLK clock-gating/deep-sleep controls, SHUB timeout detection, pooled credit allocations, BDF identity overrides, early wakeup enablement, and reset state for core/DSPT/endpoint/SDP domains.
- Several registers mix status bits with explicit clear bits in the same word, such as BME error logs, atomic error logs, DMA MP4 error logs, and PASID error clear registers. Generic field-update code must preserve access semantics that are not encoded in this header.
- Repeated device/function macros are separate API names even when layouts are structurally identical. Examples include `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` through `DEV2_F6_F7`, `BIF_ATOMIC_ERR_LOG_DEV0_F0` through `DEV2_F2`, and per-endpoint `SMN_MST_EP_CNTL*` bits.

## Dependencies

- The paired address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. This chunk supplies bit positions and masks; the offset header supplies register offsets and base indices such as `regRCC_DWNP_DEV2_PCIE_ERR_CNTL`, `regBIFC_MISC_CTRL0`, `regNBIF_MGCG_CTRL_LCLK`, `regHARD_RST_CTRL`, and `regBIF_GFX_DRV_VPU_RST`.
- Consumers depend on AMDGPU register access helpers and token-pasting macros that expect the exact register prefix, field name, `__SHIFT`, and `_MASK` spelling.
- The constants are bound to the NBIO 7.2.0 ASIC register specification. Similar NBIO/NBIF version headers exist but are not interchangeable unless the register database says their layouts match.
- Runtime behavior depends on NBIO, PCIe, SMN, GMI/GSI, ATHUB, SHUB, power-management, RAS/error-handling, SR-IOV, and reset sequencing code outside this generated header.
- Hardware access policy is not represented here. Read-only, write-one-to-clear, sticky, strap, reset-sensitive, and power-gated field semantics must come from the register spec and callers.

## Risks And Invariants

- Macro spelling is ABI-like for in-tree driver code. Renaming a register or field macro can break token-pasting users at compile time.
- Shift/mask pairs must remain consistent with each other and with the hardware register database. A wrong width or offset can silently corrupt unrelated bits during read/modify/write operations.
- Many macros are repeated by device, function, endpoint, virtual channel, or virtual-wire set. Generator or manual copy errors may be hard to detect because adjacent fields often compile and look plausible while selecting the wrong function or bit.
- Status/clear fields require access-semantics awareness. Treating `CLEAR_*`, `*_ERR_CLR`, reset, trigger, or strap bits like ordinary configuration fields can lose error state, trigger unwanted hardware actions, or perturb reset sequencing.
- Reset and clock-gating macros are especially sensitive. Bad use of `HARD_RST_CTRL`, `SELF_SOFT_RST`, `BIF_GFX_DRV_VPU_RST`, `NBIF_MGCG_CTRL_LCLK`, or `NBIF_DS_CTRL_LCLK` can affect PCIe reachability, endpoint function state, power management, or register access itself.
- Multi-field packed registers require preserving unrelated fields. Examples include DMA attribute overrides, perf counter controls, GSI arbitration, virtual-wire controls, credit allocations, interrupt urgent modes, and reset-control words.
- This file should be treated as generated ASIC data. Manual edits should be validated against the authoritative register source or regenerated output, not inferred only from neighboring bit patterns.

## Unresolved Cross-Chunk References

- Lines before 46448 contain the beginning of `RCC_DWN_DEV2_DN_PCIE_BUS_CNTL` and the earlier `nbio_nbif0_rcc_dwn_dev2_RCCPORTDEC` registers, so this chunk starts mid-register.
- Lines after 48790 contain the remaining `BIF_GFX_DRV_VPU_RST` fields and masks plus later `bif_rst` reset registers such as the rest of driver-mode reset handling. This chunk cannot validate that register family completely.
- The exact offsets and base indices for every register are outside this chunk in `nbio_7_2_0_offset.h`.
- Runtime users that decide when to program these bits are outside the range. Reset ordering, FLR behavior, write-one-to-clear requirements, virtual-wire trigger timing, power-gating sequencing, and performance-counter programming policy must be resolved in NBIO/AMDGPU implementation files and the hardware specification.
- The generator inputs/register database are not present in this chunk, so reserved-bit gaps, access permissions, reset defaults, and hardware errata cannot be proven from this slice alone.


### chunk_d650ba7a111b_0021 lines 48791-51197

# Chunk Research: chunk_d650ba7a111b_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 48791-51197

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It contains only C preprocessor constants for hardware register fields: 2,162 visible `#define` directives plus register and address-block comments. There are no functions, structs, enums, storage definitions, include directives, or executable statements in this line range.

The range starts inside `BIF_GFX_DRV_VPU_RST`, with the final visible shift and the mask macros for that register, then covers reset, interrupt, D-state, RAS, SION decoder, and the start of PCI configuration-space field definitions. It ends inside `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL`, before the final `VC_ENABLE` mask for that register.

## APIs And Macro Surface

The exported API is the macro namespace consumed by NBIO and AMDGPU register helpers. Each field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the field, usually as a 32-bit long literal.

Major macro groups in this chunk include:

- Reset control: tail of `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL`, `BIF_RST_MISC_CTRL2`, `BIF_RST_MISC_CTRL3`, `SELF_SOFT_RST_2`, per-device/per-function `DEV[0-2]_PF[0-7]_FLR_RST_CTRL`, `BIF_PF_FLR_RST`, and `DEV[0-2]_PF[0-7]_D3HOTD0_RST_CTRL`.
- Interrupt status and masks: `BIF_INST_RESET_INTR_STS/MASK`, `BIF_PF_FLR_INTR_STS/MASK`, `BIF_D3HOTD0_INTR_STS/MASK`, `BIF_POWER_INTR_STS/MASK`, and `BIF_PF_DSTATE_INTR_STS/MASK`.
- D-state value fields: `BIF_DEV[0-2]_PF[0-7]_DSTATE_VALUE` and `BIF_PORT[0-2]_DSTATE_VALUE`.
- RAS register block `nbio_nbif0_bif_ras_bif_ras_regblk`: central control/status, four leaf control/status groups, IOHUB interrupt control, and a VWR-from-IOHUB full-register field.
- SION decoder block `nbio_nbif0_nbif_sion_SIONDEC`: client 0-2 read response, write response, request burst target/time slot, request/data/read-response/write-response credit allocation registers, plus `SION_CNTL_REG0/1`.
- PCI config block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`: Dev0 endpoint function 0 standard config fields, PCIe capabilities, power management, MSI/MSI-X, vendor-specific enhanced capability, and the beginning of virtual-channel capability/resource fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Finish the visible `BIF_GFX_DRV_VPU_RST` field definitions from the previous chunk.
2. Define reset policy, FLR, D3hot-to-D0 reset, D-state, and interrupt status/mask fields for devices 0-2 and functions 0-7.
3. Switch to the BIF RAS address block and define central/leaf RAS control and status fields.
4. Switch to the SION decoder address block and define traffic shaping or credit-allocation fields for clients 0-2.
5. Switch to the Dev0 EPF0 PCI config address block and define standard PCI/PCIe configuration-space fields through part of VC0 resource control.

Runtime behavior is controlled by consumers elsewhere that include this header, combine these masks with companion register address macros, and perform MMIO or config-space register reads/writes.

## State And Data Model

The chunk describes hardware register layout state, not software-owned mutable state.

- Reset fields model PF/VF configuration and private resets, sticky reset behavior, FLR exception reset handling, soft reset enables, grace modes/timeouts, link-reset timers, and dummy response status handling.
- Interrupt fields split hardware events by reset type, PF FLR, D3hot-to-D0 transitions, power-state changes, and PF D-state changes. Status and mask families intentionally mirror each other.
- D-state fields expose current or programmed PCI power-management D-state values and valid bits for multiple devices, PFs, and ports.
- RAS fields expose central enable/status and per-leaf error injection, multiple-error, parity/XOR-error, poison, and bad-TLP/non-fatal/fatal status style fields.
- SION fields expose full-register burst-target, time-slot, and pool-credit allocation values plus control bits in `SION_CNTL_REG0/1`.
- Dev0 EPF0 PCI config fields expose standard PCI IDs, command/status bits, BARs, ROM/capability pointers, PM capability/status, PCIe device/link capability/control/status, MSI/MSI-X address/data/mask/pending fields, vendor-specific capability headers, and virtual-channel capability/resource controls.

Most fields are paired single-bit or contiguous multi-bit masks. Full-register payloads use `0xFFFFFFFFL`; high-bit controls use masks such as `0x80000000L`, and 16-bit config-space fields use shorter masks such as `0xFFFFL`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header directly for NBIO 7.2 register-field definitions.
- The companion register-address definitions are outside this chunk, typically in the matching NBIO 7.2.0 offset/header files. This `_sh_mask` slice provides field positions only, not MMIO offsets.
- Consumers rely on exact generated macro names for token-pasting register helpers and direct bit manipulation. A name mismatch or missing shift/mask half is usually a compile-time error only when that specific field is referenced.
- Semantics such as read/write permissions, write-one-to-clear behavior, reset defaults, sticky status lifetime, and hardware side effects come from the NBIO hardware spec and consuming driver code, not from this header.

## Risks And Invariants

- Numeric fidelity is the central invariant. Incorrect masks or shifts can silently program the wrong hardware bits while leaving C code syntactically valid.
- The repeated `DEV[0-2]_PF[0-7]` patterns are easy to misread. A copied field with the wrong device or PF prefix would compile but affect the wrong function's reset, FLR, D3hot/D0, or D-state behavior.
- Status and mask families are structurally similar but semantically different. Swapping `*_INTR_STS` and `*_INTR_MASK` fields would change interrupt behavior without changing field widths.
- Reset fields include sticky, FLR exception, auto-clear, grace timeout, and dummy response controls. Errors in these masks could affect PCIe reset recovery, SR-IOV state preservation, or host/device response handling.
- Full-width and high-bit masks use `L` suffixes. Consumers should keep them in established unsigned register-helper contexts to avoid signed-width surprises, especially for `0x80000000L` fields.
- The PCI configuration-space portion mixes 8-bit, 16-bit, and 32-bit register fields. Callers must pair these masks with the correct access width and register offset from companion definitions.
- This is generated hardware data. Manual edits are high risk unless backed by the ASIC register database or a documented hardware erratum.

## Unresolved Cross-Chunk References

- Lines before 48791 contain the `BIF_GFX_DRV_VPU_RST` comment and the earlier `DRV_MODE1_*__SHIFT` macros. This chunk begins at only the final visible shift and the masks for that register.
- Earlier chunks also contain `SELF_SOFT_RST` definitions immediately preceding this range; this chunk starts after that register family has ended.
- Line 51197 stops inside `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL`. The next chunk is needed for `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL__VC_ENABLE_MASK`, VC0 resource status, VC1 resource fields, and later PCIe enhanced capability definitions.
- Address definitions for all visible registers are not present in this slice and must be correlated with matching NBIO 7.2.0 register offset headers during final per-file synthesis.
- Runtime call paths that read or write these fields are outside this chunk; this report identifies the macro surface and implied hardware domains but not every driver use site.


### chunk_a7bdc8df6bc3_0022 lines 51198-53640

# Chunk Research: chunk_a7bdc8df6bc3_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 51198-53640

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header section. It contains C preprocessor constants only: no functions, structs, enums, executable statements, conditionals, or owned storage. The visible API is a large set of `#define` symbols whose names encode a BIF/PCIe configuration register, a field name, and whether the constant is the field shift or mask.

The range contains 2,092 field macros: 1,046 `__SHIFT` constants and 1,046 `_MASK` constants across 349 visible register groups. It starts at the final mask of `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL`, covers the rest of a large EPF0 PCIe capability and GPU IOV section, crosses into `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, then ends inside `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL`.

## APIs And Macro Surface

The exported surface is the NBIO 7.2 register-field namespace consumed by AMDGPU register access code. Each complete field normally appears as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major macro families visible in this chunk:

- `BIF_CFG_DEV0_EPF0_0_PCIE_VC*`: virtual-channel resource status/capability/control fields for VC0 and VC1, including arbitration table status, negotiation pending state, TC-to-VC maps, VC IDs, and enable bits.
- `BIF_CFG_DEV0_EPF0_0_PCIE_*_ENH_CAP_LIST`: extended capability list headers for device serial number, AER, resizable BAR, power budget, DPA, secondary PCIe, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16GT PHY, margining, VF resizable BAR, and GPU IOV vendor-specific capabilities. These expose capability ID, version, and next-pointer fields.
- `BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_*`, `*_UNCORR_ERR_*`, and `*_CORR_ERR_*`: AER status, mask, severity, capability/control, header log, and TLP prefix log fields. The uncorrectable sets include DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned egress blocked bits.
- `BIF_CFG_DEV0_EPF0_0_PCIE_BAR*` and `PCIE_VF_RESIZE_BAR*`: resizable BAR and VF resizable BAR capability/control fields for BAR1 through BAR6.
- `BIF_CFG_DEV0_EPF0_0_PCIE_DPA_*`: dynamic power allocation capability, latency indicator, status/control, and substate power allocation registers.
- `BIF_CFG_DEV0_EPF0_0_PCIE_LANE_*_EQUALIZATION_CNTL` and 16GT lane equalization groups: per-lane downstream/upstream TX preset, hint, and status fields for lanes 0 through 15, plus 16GT link capability/control/status and parity mismatch bitmaps.
- `BIF_CFG_DEV0_EPF0_0_PCIE_ACS`, `ATS`, `PAGE_REQ`, `PASID`, `MC`, `LTR`, `ARI`, `SRIOV`, `TPH_REQR`, `DATA_LINK_FEATURE`, and `MARGINING`: PCIe extended feature fields for isolation, address translation, page request service, process address space IDs, multicast, latency tolerance reporting, alternative routing ID, virtualization, processing hints, data link feature exchange, and receiver margining.
- `BIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV*`: AMD GPU IOV vendor-specific registers. These include VSEC header fields, SR-IOV shadowing, interrupt enable/status for GFX/UVD/UVD1/VCE and HVVM mailbox events, reset control, HVVM mailbox words, context/FB partitioning, offsets/region fields, P2P-over-XGMI enable, per-VF FB descriptors for VF0-VF30, and full-width scheduler dwords for UVD, VCE, GFX, and UVD1.
- `BIF_CFG_DEV0_EPF1_0_*`: beginning of endpoint function 1 PCI configuration fields. This includes vendor/device IDs, command/status, revision/class/header/BIST, BARs, ROM/capability/interrupt fields, vendor/PMI/PCIe capability blocks, device/link capability/control/status, MSI and MSI-X capability fields, generic vendor-specific registers, and the beginning of virtual-channel port capability/control fields.

There are no callable C APIs in the chunk. Its API contract is compile-time availability and numerical correctness of these macro names and bit constants.

## Control Flow

There is no runtime control flow. Source order is still meaningful as generated documentation of the PCI configuration layout:

1. The chunk begins with the last visible mask for EPF0 VC0 resource control and then defines EPF0 VC resource status/capability/control.
2. It walks through EPF0 PCIe extended capabilities: serial number, AER, BAR resizing, power budget, DPA, secondary PCIe, per-lane equalization, ACS/ATS/PRI/PASID/MC/LTR/ARI/SR-IOV/TPH/DLF/16GT/margining/VF resize BAR.
3. It defines a large EPF0 GPU IOV vendor-specific capability region with interrupt, mailbox, framebuffer partition, and scheduler dword fields.
4. At line 53084, it enters `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` and starts EPF1 PCI configuration space from standard config header fields through MSI/MSI-X and virtual-channel capability fields.
5. The chunk ends after `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL__LOAD_VC_ARB_TABLE_MASK`; the rest of that register and subsequent EPF1 VC groups are in the next chunk.

Runtime code that includes this header performs the actual reads, writes, read/modify/write operations, polling, and ordering. This chunk only supplies bit positions and masks.

## State Model

The macros describe hardware register state; they do not define software state.

Important hardware state represented here includes:

- PCIe AER state: uncorrectable/correctable error status, masks, severity selection, first-error pointer, ECRC generation/check capability and enable bits, multiple-header recording capability, TLP prefix logging, and header log registers.
- Virtual-channel state: resource arbitration capabilities, load/select controls, table status, VC IDs, VC enable bits, and VC negotiation pending bits.
- PCIe feature state: ACS controls, ATS invalidation and STU, page request enable/reset/response failure, PASID enable/execution/privileged mode, multicast enable, LTR max snoop/no-snoop latencies, ARI forwarding, TPH requester controls, data link feature exchange, 16GT equalization and parity status, and lane margining controls/status.
- Resizable BAR state: BAR size capability bitmaps and selected BAR size fields for physical function and VF BARs.
- SR-IOV state: VF enable and migration controls/status, VF counts and offsets, VF stride/device ID, page size, VF BAR base addresses, and migration state array offset.
- GPU IOV state: command completion and hang/FLR interrupt enable/status bits for GFX/UVD/UVD1/VCE, HVVM mailbox transmit/receive valid/ack bits for VF0-VF30 plus PF, reset control, context fields, total framebuffer size, FB offset and active flags per VF, XGMI P2P enable, and scheduler dword payloads.
- EPF1 PCIe function state: command/status bits, memory/IO/bus-master enables, interrupt disable, power management capability/status, PCIe device and link capabilities, device/link control and status, PCIe capability version/type/slot/interrupt fields, MSI/MSI-X configuration, vendor-specific scratch registers, and VC port capability/control fields.

Most constants use `L`-suffixed integer literals. Masks include narrow 16-bit PCI config fields, full 32-bit fields such as `0xFFFFFFFFL`, and high-bit masks such as `0x80000000L`; consumers need unsigned-width-safe handling when composing or comparing register values.

## Dependencies And Integration

This file is included directly by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`. The shift/mask macros are intended to be paired with the matching NBIO 7.2 offset header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, which provides `reg...` addresses and base indices for the same register names.

The generated names also depend on AMDGPU register helper conventions that concatenate register and field tokens to locate `__SHIFT` and `_MASK` symbols. The shift/mask header alone cannot locate an MMIO/config register; it must align with offset/default headers and the higher-level NBIO register tables or access helpers.

Nearby ASIC generations and variants contain similar NBIO generated headers, so this chunk is part of a broader generated register-description family rather than hand-written control logic.

## Risks

- A wrong shift or mask compiles cleanly but can program or decode the wrong PCIe/NBIO hardware bit.
- The range starts and ends mid-register. `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL` is incomplete at the start, and `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL` is incomplete at the end.
- Register helper code often assumes that each field has both a shift and mask macro. Boundary splits can make chunk-local checks look incomplete even when the full file is complete.
- AER status, interrupt status, mailbox valid/ack, reset, page-request, parity, and margining fields may have side effects or write-one-to-clear semantics. This header names bits but does not encode access type, reset value, volatility, or ordering rules.
- GPU IOV mailbox and per-VF fields are densely repeated for VF0-VF30. Generation drift in one VF slot or one scheduler dword would be hard to catch through normal compilation and could appear only under SR-IOV workloads.
- EPF0 and EPF1 register prefixes are similar but refer to different endpoint functions. Misusing an EPF0 mask with an EPF1 offset, or vice versa, can silently target the wrong function's PCI config state.
- High-bit masks such as interrupt/status bits at bit 31 and full-width payload masks require care if downstream code stores values in signed types.

## Unresolved Cross-Chunk References

- The shift fields and earlier masks for `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL` are in the previous chunk; line 51198 contains only `VC_ENABLE_MASK`.
- EPF0 standard PCIe config and earlier PCIe capability definitions precede this chunk and are needed for a full EPF0 configuration-space map.
- `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL__VC_ARB_SELECT_MASK`, `PCIE_PORT_VC_STATUS`, and EPF1 VC resource capability/control/status fields continue after line 53640.
- Later EPF1 GPU IOV vendor-specific fields are outside this chunk; this chunk only reaches the generic EPF1 vendor-specific and early VC capability area.
- Numeric register addresses and base indices are not defined in this `_sh_mask` range. They must be resolved through companion NBIO 7.2 offset headers.
- Access permissions, reset defaults, write-one-to-clear behavior, and hardware sequencing requirements are not visible in this generated shift/mask header and must come from the register specification or higher-level AMDGPU code.


### chunk_5f20c1401575_0023 lines 53641-56083

# Chunk Research: chunk_5f20c1401575_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 53641-56083

## Scope

This chunk is a generated C preprocessor section from the NBIO 7.2.0 shift/mask register header. It contains only `#define` constants and register block comments; there are no functions, structs, enums, include directives, or executable statements.

The visible range starts mid-register with the last mask for `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL`, then covers a large `BIF_CFG_DEV0_EPF1_0` PCIe capability and GPU IOV vendor-specific region. At line 55552 it switches to `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, starting the `BIF_CFG_DEV0_EPF2_0` PCI configuration function block. It ends at the complete `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` field group.

The chunk contains 2,093 macro definitions: 1,046 `__SHIFT` constants and 1,047 `_MASK` constants. Of those, 1,627 definitions are for `BIF_CFG_DEV0_EPF1_0` and 466 are for `BIF_CFG_DEV0_EPF2_0`. The extra mask count is explained by the first line, which belongs to a register group whose shifts and earlier masks are in the preceding chunk.

## APIs And Data Defined

The public surface is a generated macro API for register bitfield extraction and construction. Fields are represented as paired constants named like:

- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`

Major EPF1 families visible here include:

- PCIe virtual-channel and resource controls: `PCIE_PORT_VC_STATUS`, `PCIE_VC0_RESOURCE_*`, and `PCIE_VC1_RESOURCE_*`.
- PCIe extended capabilities: device serial number, advanced error reporting, resizable BAR, power budget, dynamic power allocation, secondary PCIe, ACS, ATS, page request/PRI, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16 GT/s PHY, margining, VF resizable BAR, and GPUIOV vendor-specific capability headers.
- AER registers: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, and TLP prefix logs.
- Per-lane link controls and diagnostics: lane 0-15 equalization controls, lane error status, 16 GT/s equalization status and per-lane controls, margining port capability/status, and lane 0-15 margining control/status registers.
- Virtualization and isolation: ACS controls, ATS enable/STU, PRI page-request controls/status/capacity/allocation, PASID capabilities/control, multicast receive/block controls, ARI forwarding/groups, and SR-IOV capability/control/status/VF enumeration/VF BAR fields.
- GPU IOV vendor-specific fields: GPUIOV enhanced capability and VSEC header, SR-IOV shadow, interrupt enable/status bits for GFX/UVD/UVD1/VCE/HVVM mailbox events, soft PF FLR, HVVM mailbox DW0-DW2, context and framebuffer accounting, scheduler offsets, region metadata, P2P-over-XGMI enablement, VF0-VF30 framebuffer size/offset pairs, and UVDSCH/VCESCH/GFXSCH/UVD1SCH full-DWORD scheduler payload fields.

The EPF2 portion defines a standard PCI/PCIe function configuration surface:

- Identity and PCI header fields: vendor/device IDs, command/status, revision and class bytes, cache line, latency, header type, BIST, BAR1-BAR6, CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, vendor capability, and adapter ID write view.
- Power-management and PCIe capability fields: PMI capability list, power-management capability/status/control, SBRN, FLADJ, DBESL/DBESLD, PCIe capability header, device capability/control/status, link capability/control/status, device capability 2/control 2/status 2, link capability 2/control 2/status 2.
- Interrupt capability fields: MSI list/control/message address/data/mask/pending variants, MSI-X list/control/table/PBA, and the EPF2 vendor-specific enhanced capability list.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated register-map order: field groups are introduced by `//<REGISTER>` comments, followed by shift macros and mask macros.

At runtime, consuming code normally combines this header with `nbio_7_2_0_offset.h`. A register access helper reads a register, uses a `_MASK` constant to clear or test a field, uses the matching `__SHIFT` constant to place or extract values, and writes the result through NBIO/PCIe MMIO accessors. Branches, polling, interrupt acknowledgement, posted-write handling, and sequencing are all in consumers, not in this header.

## State And Data Effects

The header itself has no mutable state and performs no I/O. Its constants describe hardware state that other code may read or mutate.

Visible state categories include:

- PCIe error state: AER correctable/uncorrectable status, masks, severity, first-error pointer, ECRC controls, header log registers, and TLP prefix logs.
- Link training and diagnostics: VC arbitration status, VC resource enablement, link equalization, 16 GT/s training state, lane error bits, per-lane equalization controls, and margining controls/status.
- Power and latency metadata: power budget data/select/capability, DPA capability/status/control/substate allocations, LTR max snoop/no-snoop latency values and scales, and EPF2 power-management state.
- Address translation and isolation: ACS, ATS, PRI/page request, PASID, multicast blocking, ARI, SR-IOV, and P2P-over-XGMI controls.
- Virtualization state: SR-IOV VF enable/count/stride/device/BAR fields, GPUIOV VF framebuffer allocation, GPUIOV context location/offset, mailbox transmit/receive valid/ack bits for VF0-VF30 and PF, and engine-specific scheduler payload registers.
- Interrupt state: GPUIOV interrupt enable/status bits, EPF2 MSI/MSI-X enablement, message address/data, per-vector mask/pending fields, MSI-X table metadata, and PBA metadata.

Masks use hexadecimal literals with an `L` suffix and cover 8-bit, 16-bit, and 32-bit fields. Several payload-like fields intentionally have full-width `0xFFFFFFFFL` masks and shift `0x0`.

## Dependencies

The direct C source include user visible in this repository is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`, which includes both `nbio/nbio_7_2_0_offset.h` and this shift/mask header. Display resource files under `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/` and `dcn31/` include the matching offset header but not this shift/mask header directly.

The companion address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. For this chunk, that file supplies register names such as `regBIF_CFG_DEV0_EPF1_0_PCIE_SRIOV_CONTROL`, `regBIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, and the EPF2 PCIe/MSI/MSI-X register offsets, while this file supplies bit positions and masks.

Runtime dependencies are the AMDGPU/NBIO register-access and field helpers used by consumers, such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `SOC15_REG_OFFSET`. The generated macro names must remain compatible with those token-pasting conventions.

Sibling generated NBIO headers for other IP revisions may expose similar names, but the bit positions and register availability are ASIC-specific. This chunk is the NBIO 7.2.0 field contract.

## Risks And Invariants

- Macro name fidelity is critical. Token-pasting field helpers depend on exact register and field names, including generated double-underscore structure.
- Shift/mask pairs must remain mathematically consistent. Single-bit masks should correspond to `1 << SHIFT`; multi-bit masks must start at the shift bit and preserve the expected width.
- The first visible line is only `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL__VC_ARB_SELECT_MASK`; its matching shift and any earlier fields are outside this chunk.
- Generated field names can naturally end in repeated `MASK`, such as MSI mask fields or AER mask registers. These identifiers are not automatically duplicates or errors.
- AER status/mask/severity groups have parallel layouts. Copying a value between them can look plausible while changing behavior for error reporting or masking.
- ACS, ATS, PRI, PASID, ARI, SR-IOV, and P2P-over-XGMI fields affect isolation, translation, and virtualization behavior. Incorrect constants can compile successfully while weakening VF isolation or breaking VF provisioning.
- GPUIOV mailbox and interrupt fields are sensitive PF/VF coordination surfaces. Wrong enable/status or valid/ack bit definitions can lose mailbox messages, spuriously acknowledge events, or mis-handle engine hang/FLR notifications.
- Repeated lane and VF groups must preserve instance numbering. Lane 0-15 equalization/margining fields, VF0-VF30 framebuffer fields, and VF0-VF30 mailbox valid/ack bits are regular but not interchangeable.
- Full-register payload masks, including header logs, TLP prefix logs, scheduler DWORDs, MC vectors, BARs, and MSI pending/mask registers, should not be narrowed by generic field-width assumptions.
- EPF2 fields are a separate function/configuration block. Consumers must not apply EPF1 GPUIOV or SR-IOV assumptions to EPF2 simply because adjacent register families appear in the same generated header.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL`; this chunk only includes the final `VC_ARB_SELECT_MASK` line for that register.
- The following chunk starts after `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` and is needed for the rest of EPF2 vendor-specific/extended capability definitions.
- Register offsets, base indices, and address blocks are outside this file and require `nbio_7_2_0_offset.h`.
- Reset/default values are not present here and would require a defaults header or the upstream ASIC register database.
- Access semantics such as write-one-to-clear status bits, read-only capability bits, posted-write flushing, locking, reset ordering, and interrupt acknowledgement rules cannot be proven from this data-only header.
- The generator source for this register map is not present in the chunk, so reserved gaps, duplicated field layouts, and ASIC-version deltas remain external context.


### chunk_2affe0095af3_0024 lines 56084-58566

# Chunk Research: chunk_2affe0095af3_0024

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 56084-58566

## Scope

This chunk is a generated-style ASIC register bitfield mask header segment for AMD NBIO 7.2.0 BIF/PCIe configuration space. It contains only preprocessor definitions and register-name comments; there are no C functions, structs, inline helpers, includes, or executable control paths in this line range.

The visible macro surface is 2,120 `#define` entries: 1,065 `__SHIFT` constants and 1,055 `_MASK` constants. The imbalance is caused by the chunk ending inside `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2`, after several shift constants but before the corresponding masks.

## APIs And Exports

The exported API is the macro namespace consumed by AMDGPU/NBIO register access code. Each register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for packing, unpacking, or shifting a field value.
- `<REGISTER>__<FIELD>_MASK`: bit mask for isolating that field in the register value.

The chunk covers three endpoint-function namespaces:

- `BIF_CFG_DEV0_EPF2_0`: continuation of endpoint function 2, starting at vendor-specific PCIe enhanced capability payload, then AER, BAR, power-budgeting, DPA, ACS, PASID, ARI, TPH requester, and TPH steering table entries 0-63.
- `BIF_CFG_DEV0_EPF3_0`: a nearly complete endpoint function 3 PCI/PCIe config-space block, from standard PCI identity/control/status fields through MSI/MSI-X, vendor-specific capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, TPH requester, and TPH steering table entries 0-63.
- `BIF_CFG_DEV0_EPF4_0`: start of endpoint function 4 config-space block, from standard PCI identity/control/status fields through PCIe capability registers and into `DEVICE_CNTL2`.

Representative register groups visible here include:

- PCI conventional config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code bytes, cache line, latency, header, BIST, BARs, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI power-management fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, plus USB-flavored `SBRN`, `FLADJ`, and `DBESL_DBESLD` naming that appears in this generated config block.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capabilities: vendor-specific capability, advanced error reporting, enhanced BAR sizing/control, power budgeting, dynamic power allocation, access control services, PASID, ARI, and TPH requester/steering table fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which mirrors PCI/PCIe configuration-space layout and repeated endpoint-function blocks. Downstream control flow is external: driver code includes this header, reads or writes a register by an address macro from a companion offset header, then uses these shift/mask macros to test or modify bitfields.

The repeated endpoint-function pattern matters operationally: EPF2, EPF3, and EPF4 expose similar field contracts with different macro prefixes, allowing the same driver logic pattern to target a specific PCI endpoint function by selecting the matching register namespace.

## State Model

This file segment defines symbolic state layout, not state storage.

- Configuration state is represented by hardware registers outside this header.
- Field state includes enable bits, status bits, sizes, capability-presence bits, masks, and encoded values for PCIe behavior.
- Error state definitions cover AER uncorrectable status/mask/severity fields, correctable status/mask fields, header logs, and TLP prefix logs.
- Power state definitions cover PMI, captured slot power, power budget data, DPA substates, latency indicators, DPA status/control, and substate power allocations.
- Topology/isolation state definitions cover ACS capabilities/control, PASID capabilities/control, ARI capabilities/control, and TPH requester/steering table configuration.

Writes to status or control fields may have hardware-specific side effects, but those semantics are not expressed here. This header only fixes bit positions and masks.

## Dependencies

Direct dependencies are implicit rather than textual:

- C preprocessor consumers must include this header where NBIO 7.2.0 bitfield names are needed.
- Companion register offset/index headers for the same ASIC block are required to identify the actual register addresses; this chunk only provides field masks and shifts.
- AMDGPU register helper macros in other files likely combine address constants with these field constants for read-modify-write operations.
- PCI/PCIe architectural definitions determine the meaning of many fields, including MSI/MSI-X, AER, ACS, PASID, ARI, DPA, power-budget, and TPH encodings.

The chunk itself has no include guards visible in the selected range, no local declarations, and no compile-time checks.

## Risks

- Boundary incompleteness: the chunk starts after `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` and ends inside `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2`, so local analysis cannot prove those two neighboring register definitions are complete without adjacent chunks.
- Macro correctness is critical: a single wrong shift or mask can cause driver code to read stale capability values, enable the wrong PCIe feature, clear the wrong error bit, or program an invalid BAR/power-management setting.
- Generated repetition increases copy-propagation risk. EPF2, EPF3, and EPF4 blocks are highly similar; an upstream generation error could silently affect many endpoint functions with plausible-looking names.
- Width suffixes vary with field size but use `L` literals. Consumers should avoid assumptions about signedness or host word size when combining these with wider register helper types.
- Some register names expose side-effect-prone hardware states, especially AER status, PME status, FLR initiation, retrain-link control, DPA control, ACS/PASID/ARI enables, and TPH controls. The header does not document write-one-to-clear, read-only, reserved, or sequencing constraints.
- The line-range report cannot validate whether every field has a corresponding address macro or whether all fields are actually supported by NBIO 7.2.0 silicon.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk define `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`; this chunk starts with `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_HDR`, so the full EPF2 vendor-specific extended capability chain depends on the previous chunk.
- Earlier EPF2 standard PCI, MSI/MSI-X, PCIe, and part of extended capability definitions are outside this chunk. This segment only observes the tail of EPF2.
- The EPF3 block starts here at an `addressBlock` comment and appears complete through TPH steering table 63, but address constants are not in this `_sh_mask.h` chunk and must be correlated with companion register definition files.
- EPF4 continues after line 58566. The `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2` masks and later EPF4 registers, including the rest of PCIe capability 2 and likely interrupt/extended capability blocks, must be resolved by the next chunk.
- No include guard, file-level generation metadata, or top-level namespace comments are visible in this range; those are expected in earlier or later chunks of the same oversized header.


### chunk_7caf4e4367e4_0025 lines 58567-61060

# Chunk Research: chunk_7caf4e4367e4_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 58567-61060

## Scope

This chunk is a generated NBIO 7.2.0 shift/mask header slice for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_*` endpoint-function register blocks. It contains only C preprocessor constants: `*_SHIFT` macros naming bit positions and `*_MASK` macros naming the corresponding bit masks.

The range starts inside `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2`, after earlier `DEVICE_CNTL2` shift definitions that are outside the requested lines. It then completes the tail of the EPF4 capability block, covers the full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, and enters `addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`. The final line stops inside `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL`, before the remaining EPF6 `DEVICE_CNTL` masks.

There are 2,116 visible `#define` lines in this range: 1,058 `*_SHIFT` macros and 1,058 `*_MASK` macros. By prefix, the chunk contains 786 EPF4 macros, 1,124 EPF5 macros, and 206 EPF6 macros.

## APIs And Data Defined

The API surface is a generated macro namespace consumed by AMDGPU/NBIO register access code. Each field generally appears as a pair:

- `BIF_CFG_DEV0_EPFx_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPFx_0_<REGISTER>__<FIELD>_MASK`

The EPF4 portion visible here covers late PCIe capability and extended capability fields:

- The visible tail of `DEVICE_CNTL2` covers completion timeout masks, ARI forwarding, AtomicOp requester/egress blocking, IDO request/completion, LTR, emergency power reduction, 10-bit tags, OBFF, and end-to-end TLP prefix blocking.
- `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2` define PCIe Gen3+ link-speed, compliance, deemphasis, equalization, retimer/presence, crosslink, downstream-presence, and DRS status fields.
- MSI and MSI-X capability macros define capability list fields, MSI enable/multiple-message/64-bit/per-vector/extended-message controls, message address/data fields, masks, pending bits, MSI-X table size/control, table BIR/offset, and PBA BIR/offset.
- Vendor-specific and AER extended capability macros define capability headers, VSEC ID/revision/length, scratch fields, uncorrectable/correctable error status, masks, severity, AER control, header logs, and TLP prefix logs.
- BAR enhanced capability macros define supported BAR size and control fields for BAR1 through BAR6.
- Power Budgeting, DPA, ACS, PASID, ARI, and TPH Requester macros define their capability headers and control/status tables. TPH steering table entries `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63` are all present for EPF4, each with lower and upper 8-bit entry fields.

The EPF5 block is complete in this range. It starts at line 59500 with `addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` and defines the same kind of field API for one PCI endpoint function:

- Standard PCI configuration header fields: vendor/device IDs, command/status bits, revision/class/prog-interface bytes, cache line, latency, header/BIST, six BARs, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and min/max latency.
- Vendor and power-management capabilities: vendor capability list, writable adapter ID, PMI capability/status-control, SBRN, FLADJ, and DBESL/DBESLD.
- PCIe capability fields: PCIe capability list/header, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X, VSEC, AER, BAR enhanced capability, Power Budgeting, DPA, ACS, PASID, ARI, and TPH Requester families. EPF5 also includes TPH steering table entries 0 through 63.

The EPF6 portion begins at line 60816 and covers only the early standard header and early PCIe capability fields:

- Vendor/device IDs, command/status, revision/class bytes, cache line, latency, header/BIST, BAR1 through BAR6, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min/max latency, vendor capability list, writable adapter ID, PMI, SBRN, FLADJ, DBESL/DBESLD.
- `PCIE_CAP`, `DEVICE_CAP`, and the start of `DEVICE_CNTL`.

## Control Flow

There is no executable control flow in this chunk. The file contributes compile-time constants used by code that reads or writes NBIO PCI configuration registers.

The typical consuming flow is:

1. A driver source includes the matching NBIO offset and shift/mask headers for this ASIC generation.
2. Register helper macros use an offset macro from the offset header and a field macro from this header.
3. Callers shift values by `*_SHIFT`, mask them with `*_MASK`, and pass the resulting value to MMIO, indirect configuration, or register-update helpers.
4. Hardware state changes occur only when consumer code performs the actual register access.

The generated ordering mirrors the PCI capability and extended capability layout, but ordering is not itself runtime control flow. The main behavioral impact is indirect: an incorrect mask or shift causes later code to preserve, clear, set, or decode the wrong register bits.

## State And Data Effects

This chunk has no mutable software state, no functions, and no direct hardware reads or writes.

The constants describe hardware state fields for PCI endpoint functions 4, 5, and the start of 6 on NBIO 7.2.0. Consumers may use these fields to manipulate:

- PCI command/status enable bits, BAR aperture fields, interrupt routing metadata, and subsystem/device identity fields.
- PCIe device and link controls, including payload size, read request size, relaxed ordering, no-snoop, FLR, ASPM/common-clock, retrain, link speed/width, equalization, compliance mode, and Gen3+ link status.
- MSI/MSI-X state, including interrupt enablement, table/PBA placement, message address/data, mask, and pending state.
- AER state, including uncorrectable and correctable error reporting, masking, severity, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- ACS, PASID, ARI, TPH, DPA, and power-budget controls that affect isolation, address-space tagging, function numbering, request steering, dynamic power allocation, and advertised power data.

Because these fields are exposed as macros, token identity is part of the state contract: consumer macros can paste register and field names together, so spelling, instance numbers, and suffixes matter as much as numeric values.

## Dependencies

- The companion offset header for this ASIC/IP generation supplies register offsets. This file supplies only bit positions and masks.
- Consumers depend on C preprocessor token-pasting conventions used throughout AMDGPU register tables, commonly pairing `reg` names with `reg__field_MASK` and `reg__field__SHIFT`-style constants.
- Hardware semantics are defined by PCI/PCIe configuration-space specifications and AMD NBIO 7.2.0 register generation data. This chunk does not include reset values, access permissions, side-effect rules, or absolute addresses.
- Nearby EPF blocks in the same header are structurally repetitive. EPF4, EPF5, and EPF6 share many PCIe capability field names and masks, distinguished mainly by the `EPF4`, `EPF5`, or `EPF6` namespace prefix.
- Code using these macros must also know whether access is through normal PCI config space, indirect NBIO register access, or AMDGPU-specific register helpers; that path is outside this chunk.

## Risks And Invariants

- The primary invariant is exact generated bitfield fidelity. A single wrong mask or shift can silently program a different bit in PCIe/NBIO configuration space.
- Field pairs should remain consistent: for every visible `*_SHIFT`, the corresponding visible `*_MASK` should describe the same field width and location. This range has an equal count of shift and mask macros, but boundary checks must account for split register blocks.
- The chunk begins mid-register. `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2` starts before line 58567, so analyses limited to this chunk will not see all of its shifts.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL` continues after line 61060 with the remaining masks for fatal/user/relaxed-order/max-payload/extended-tag/phantom/aux/no-snoop/read-request/FLR.
- Repeated EPF4/EPF5/EPF6 layouts are intentional. A duplicate-field or duplicate-mask detector should group by endpoint-function namespace and register name instead of treating repeated masks across EPFs as copy-paste errors.
- AER fields use sparse bit positions matching PCIe-defined error bits. Missing low-order bits in uncorrectable error status/mask/severity are intentional if they match the spec and generated source.
- TPH steering table entries are dense repeated tables. Off-by-one table numbering or a missing entry could compile but corrupt request steering for a subset of vectors.
- Some names encode spec terminology and generation quirks, including `END_END_TLP_PREFIX_BLOCKING` and `TPH_REQR_EXTND_TPH_REQR_SUPPORED`; consumers may depend on the generated spelling.

## Unresolved Cross-Chunk References

- Lines before 58567 contain the start of EPF4 `DEVICE_CNTL2`, including the shift macros for completion timeout, ARI, AtomicOp, IDO, LTR, emergency power reduction, and 10-bit tag fields.
- Lines after 61060 contain the rest of EPF6 `DEVICE_CNTL`, then the remaining EPF6 PCIe capability, MSI/MSI-X, AER, BAR, power, DPA, ACS, PASID, ARI, and TPH definitions if the EPF6 block follows the same generated pattern as EPF4/EPF5.
- Register offsets and base indices are not visible here; they must be resolved from the matching NBIO 7.2.0 offset header or generated register database.
- Reset values, access types, side effects, and whether fields are read-only, write-one-to-clear, write-one-to-set, or read/write are not encoded in this shift/mask header.
- Actual driver call sites that use these field macros are outside the chunk, so this report cannot prove which fields are actively programmed, only what compile-time API this slice exposes.


### chunk_161454591ad7_0026 lines 61061-63541

# Chunk Research: chunk_161454591ad7_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 61061-63541

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It contains only preprocessor constants and register grouping comments: 2,120 `#define` lines in the requested range, all following the generated `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` pattern. There are no functions, types, variables, include directives, preprocessor conditionals, or executable statements inside this slice.

The range starts in the middle of the `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL` group: the first visible line is the `FATAL_ERR_EN_MASK`, so the corresponding comment and earlier shift/mask fields for `CORR_ERR_EN` and `NON_FATAL_ERR_EN` are in the previous chunk. The slice then covers the remainder of the DEV0 EPF6 PCIe capability and enhanced capability fields, a full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` block for DEV0 EPF7, and the beginning of `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`. It ends at the first shift definition for `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3`, so that register's mask and later DEV1 EPF0 registers continue in the next chunk.

## APIs And Data Contract

The exposed API is a set of C preprocessor symbols consumed by AMD register helper macros. Names encode both the register and field:

- `REGISTER__FIELD__SHIFT`: low bit position of `FIELD` in `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned bit mask for `FIELD`.

This file supplies field layout metadata only. It does not define register addresses, accessors, access permissions, reset values, ordering rules, or polling logic. Consumers are expected to combine these symbols with companion address headers and token-pasting helpers such as `REG_SET`, `REG_GET`, `REG_SET_N`, `FN`, `FD`, or CGS-style field helpers.

The visible API surface is dominated by PCI/PCIe configuration-space layouts for NBIO BIF functions:

- Tail of `BIF_CFG_DEV0_EPF6_0_*`: PCIe device/link capabilities and control, MSI/MSI-X, vendor-specific and advanced error reporting enhanced capabilities, BAR enhanced capability, power budget, dynamic power allocation, ACS, PASID, ARI, TPH requester, and TPH steering table fields.
- Complete `BIF_CFG_DEV0_EPF7_0_*`: standard PCI header fields, power-management capability, PCIe capability, MSI/MSI-X, vendor-specific/AER/BAR/power/DPA/ACS/PASID/ARI/TPH enhanced capabilities, and TPH steering tables 0-63.
- Beginning of `BIF_CFG_DEV1_EPF0_0_*`: standard PCI header fields through `BASE_ADDR_3`, with the final register split at the chunk boundary.

Because the macros are textual contracts, exact generated names matter as much as numeric values. A typo in an endpoint/function prefix such as `DEV0_EPF6`, `DEV0_EPF7`, or `DEV1_EPF0` can select a different PCI function while still compiling if a similarly named macro exists.

## Control Flow

There is no local control flow. Runtime behavior is created elsewhere when AMD GPU driver code includes this header and expands register/field tokens into masks and shifts. The implied external flow is:

1. Driver code selects a BIF/NBIO PCI configuration register using a companion address definition.
2. A register helper expands a register token and field token into this chunk's `__SHIFT` and `_MASK` symbols.
3. The helper composes, extracts, or read-modify-writes the register value.
4. Hardware state changes or reports status for PCIe link control, errors, MSI/MSI-X, BARs, DPA, ACS, PASID, ARI, TPH, or standard PCI configuration fields.

This chunk does not encode reset sequencing, FLR timing, PCIe link retraining waits, error clear semantics, capability-list traversal, MSI/MSI-X programming order, or security policy for ACS/PASID/ARI/TPH. Those behaviors must be implemented by consumers outside this header.

## State And Semantics

The state represented here is hardware register layout, not software storage. Every macro maps a named hardware bitfield to a bit position and mask.

The DEV0 EPF6 portion starts with the remainder of `DEVICE_CNTL`, including fatal/user-reporting, relaxed ordering, max payload size, extended tag, phantom function, AUX power PM, no-snoop, max read request size, and FLR initiation masks. It continues with device and link status/capability fields: current/negotiated link speed and width, link training, slot clock, data-link active, equalization phase status, target speed, compliance, deemphasis, transmitter margin, and autonomous speed/width controls. Device capability 2 and control 2 expose completion timeout, ARI, AtomicOp, IDO, LTR, OBFF, ten-bit tag, emergency power reduction, end-to-end TLP prefix, and FRS-related fields.

The interrupt capability groups define MSI and MSI-X metadata. MSI fields include capability-list IDs/pointers, enable, multi-message capable/enable, 64-bit address capability, per-vector masking capability, message address/data, mask, and pending bits. MSI-X fields include table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset. These fields are register layout only; this slice does not describe how vectors are allocated or synchronized.

The AER groups cover uncorrectable error status, mask, severity, correctable error status, correctable error mask, and AER capability/control fields. Visible uncorrectable bits include data link protocol, surprise down, poisoned TLP, flow control protocol, completion timeout, completer abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, uncorrectable internal error, MC blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned TLP egress blocked. Correctable bits include receiver error, bad TLP, bad DLLP, replay rollover, replay timeout, advisory non-fatal, correctable internal error, header log overflow, and reserved fields.

The enhanced capability groups provide capability list headers with `CAP_ID`, `VERSION`, and `NEXT_PTR` fields, plus feature-specific layouts. BAR enhanced capability fields describe BAR size support and BAR control/index/write-enable/size/state. Power budget fields expose data select, base power, scale, PM substate, power rail, and system allocation. DPA fields describe substate count, transition latency unit/value, power allocation scale, substate status/control, and per-substate allocation bytes. ACS, PASID, ARI, and TPH requester fields describe feature capabilities and control enables. TPH steering table entries 0-63 each split a 16-bit register into lower and upper 8-bit steering table entries.

The DEV0 EPF7 block mirrors the same PCI/PCIe layout at a different endpoint/function prefix and is complete within this chunk. It begins with standard PCI configuration fields such as vendor ID, device ID, command, status, revision/class codes, cache line, latency, header/BIST, BAR1-BAR6, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and grant/latency. It then repeats the PM, PCIe, MSI/MSI-X, vendor-specific, AER, BAR, power budget, DPA, ACS, PASID, ARI, and TPH requester/steering table layouts seen for EPF6.

The DEV1 EPF0 block starts a new address block near the end of the range. Only the standard PCI header portion is visible through `BASE_ADDR_3__BASE_ADDR__SHIFT`; its later BAR masks and capability structures are unresolved in this chunk.

## Dependencies

This chunk depends on the rest of `nbio_7_2_0_sh_mask.h` for file guards, licensing, complete generated context, and adjacent register groups split by the requested range. It also depends on companion NBIO 7.2.0 address headers that define the actual register offsets or indices for the `BIF_CFG_*` register tokens. This `_sh_mask` file does not say where registers live.

Visible address-block comments identify two complete or partial local namespaces:

- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, fully represented from standard PCI header through TPH steering table 63.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, introduced near the end and only partially represented.

The DEV0 EPF6 namespace is already active before this chunk starts, so its address-block comment and earlier standard PCI/PM capability fields are outside the range. Shared consumer code may rely on regular macro naming across EPF6, EPF7, and DEV1 EPF0; this chunk shows that regularity but cannot prove all address mappings or all functions are enabled on every ASIC.

## Risks And Edge Cases

- The chunk boundaries split register definitions. `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL` begins before line 61061, and `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3` continues after line 63541.
- Generated repetition is dense. EPF6 and EPF7 use nearly identical field layouts with different prefixes, so copy/paste or token-pasting mistakes can affect the wrong endpoint/function.
- Shift/mask pairs must remain aligned. Multi-bit fields such as payload size, link width, BAR size, power-budget values, DPA latency, PASID execution/privileged mode, and TPH steering entries rely on consumers passing values already bounded to the field width.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` are register bit patterns with an `L` suffix. Consumer code should avoid treating them as signed arithmetic values.
- Access semantics are not encoded. Status and error fields may be read-only, sticky, write-one-to-clear, self-clearing, or hardware-updated, but this header exposes only bit positions.
- Configuration fields with side effects, such as `INITIATE_FLR`, link retrain/disable, MSI/MSI-X enable, AER masks/severity, ACS/PASID/ARI controls, and TPH requester enables, likely require external sequencing and policy checks.
- Reserved fields are explicitly present in several groups. The header does not protect consumers from writing nonzero reserved bits during manual bit composition.
- Capability-list `NEXT_PTR` fields describe PCI configuration structure chaining, but this chunk does not prove the actual runtime layout or which capabilities firmware/hardware exposes as enabled.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL` comment and its earlier shift/mask definitions, including the first error-enable fields that precede `FATAL_ERR_EN_MASK`.
- The previous chunk also contains DEV0 EPF6 standard PCI header, vendor capability, power-management capability, and early PCIe capability context before `DEVICE_CNTL`.
- The next chunk is needed for the `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3__BASE_ADDR_MASK` definition and the remainder of the DEV1 EPF0 standard PCI header and capability structures.
- Companion NBIO 7.2.0 address headers are required to bind each `BIF_CFG_*` token to an actual register address or index.
- Runtime consumers are outside this slice, so programming order for PCIe link control, FLR, MSI/MSI-X setup, AER handling, BAR sizing/control, DPA, ACS, PASID, ARI, and TPH steering cannot be proven from this chunk alone.
- The generator or authoritative hardware register specification that produced this header is not visible here, so semantic meaning beyond field names and bit positions remains externally defined.


### chunk_7ee3aa12361a_0027 lines 63542-66005

# Chunk Research: chunk_7ee3aa12361a_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 63542-66005

## Scope

This chunk is a generated NBIO 7.2.0 shift/mask header slice. It contains C preprocessor constants for PCI/PCIe configuration-space fields under device 1 endpoint functions, not executable code.

The range starts inside the `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3` register block, after that block's `//` heading, and continues through the rest of the visible `BIF_CFG_DEV1_EPF0_0` capability/extended-capability field definitions. At line 65455 it crosses into `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, then defines the beginning of the `BIF_CFG_DEV1_EPF1_0` function's standard PCI config and early PCIe capability masks. The range ends inside `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`; its `NEXT_PTR_MASK` definition and following AER fields are outside this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants with names shaped like `BIF_CFG_DEV1_EPF0_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV1_EPF0_0_<REGISTER>__<FIELD>_MASK`, plus the same pattern for `BIF_CFG_DEV1_EPF1_0`.
- The chunk contains 2,125 visible `#define` lines across 337 register-name groups.
- Each `*_SHIFT` macro gives the bit position for a field in a 16-bit or 32-bit PCI config register image. Each `*_MASK` macro gives the already-positioned bit mask, usually with an `L` suffix.
- These macros are field definitions only. Register offsets and base-index selectors live in the matching `nbio_7_2_0_offset.h` file under names like `regBIF_CFG_DEV1_EPF0_0_PCIE_TPH_REQR_CAP` and `regBIF_CFG_DEV1_EPF1_0_DEVICE_CAP2`.

Major `BIF_CFG_DEV1_EPF0_0` groups visible here include:

- Standard PCI config fields after BAR3: BAR4-BAR6, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability headers.
- Power management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, plus USB-style `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and the PCIe capability 2 registers.
- MSI/MSI-X fields: capability headers, message control, 32-bit and 64-bit address/data/mask/pending aliases, MSI-X table and PBA descriptors.
- PCIe extended capabilities: vendor-specific capability, VC resources, AER status/mask/severity/correctable-error/capability/header-log/TLP-prefix-log fields, resizable BAR controls, power budget, dynamic power allocation, secondary PCIe, ACS, PASID, LTR, ARI, TPH requester, data-link feature, PHY 16GT, and margining.
- Repeated lane-oriented field groups: PCIe lane equalization controls for lanes 0-15, 16GT equalization controls for lanes 0-15, and margining control/status pairs for lanes 0-15.
- The `PCIE_TPH_ST_TABLE_0` through `_63` entries use the same lower/upper 8-bit entry field pattern; paired table entries share offsets in the matching offset header.

Major `BIF_CFG_DEV1_EPF1_0` groups visible here include:

- Standard PCI config fields from `VENDOR_ID` through BARs, subsystem IDs, interrupt line/pin, and capability list pointers.
- PM, PCIe, device/link capability/control/status, MSI, MSI-X, and vendor-specific extended capability fields.
- The beginning of `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, ending after `CAP_VER_MASK` and before `NEXT_PTR_MASK`.

## Control Flow

There is no direct runtime control flow in this chunk. The definitions are compile-time constants consumed by NBIO and PCIe register access code.

The usual consuming flow is:

1. A source file includes `nbio_7_2_0_offset.h` for `reg...` offsets and `nbio_7_2_0_sh_mask.h` for field masks/shifts.
2. Code reads a register through helpers such as `RREG32_SOC15`, `RREG32_PCIE`, or `RREG32_PCIE_PORT`, or computes an address with `SOC15_REG_OFFSET`.
3. Code uses helper macros such as `REG_SET_FIELD` or bitwise mask operations to update a named field using the `__SHIFT`/`_MASK` pair.
4. Code writes the updated register through `WREG32_SOC15`, `WREG32_PCIE`, or `WREG32_PCIE_PORT`.

This chunk therefore affects control flow indirectly: an incorrect mask or shift can cause a later branch, feature enable, interrupt setup, link-management action, or PCIe error-handling decision to observe or program the wrong hardware bit.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state fields in PCI config space for NBIO device 1 endpoint functions 0 and 1.
- Consumer writes may affect PCI command/status bits, BAR decode fields, power-management state, PME signaling, PCIe payload/read-request sizing, relaxed ordering, no-snoop, FLR initiation, link control, link retraining, ASPM/clock power management, link bandwidth notification, MSI/MSI-X enable/mask/table state, AER masks/severity, ACS/PASID/LTR/ARI/TPH controls, 16GT link state, and lane margining controls.
- Consumer reads may expose device/link status, pending transactions, error status bits, AER logs, MSI/MSI-X pending state, equalization state, parity mismatch status, and margining lane status.
- Many apparent register-name aliases are intentional PCI config layout overlays. For example, command/status share one offset in the offset header, device control/status share one offset, MSI address/data/mask variants can overlap depending on 32-bit vs 64-bit capability layout, and some DPA or lane table fields pack several logical entries into one dword.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes this header and the matching offset header for NBIO 7.2 register programming.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies the companion `regBIF_CFG_DEV1_EPF0_0_*` and `regBIF_CFG_DEV1_EPF1_0_*` offsets and `*_BASE_IDX` values. The visible offset block places these config registers under base index `5`; `BIF_CFG_DEV1_EPF1_0` starts at base address comment `0x10149000`.
- AMDGPU register helpers and macros outside this chunk provide the actual access mechanics: `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and related field extraction/update helpers.
- The field meanings are tied to PCI/PCIe capability layouts: PM capability, PCI Express capability, MSI/MSI-X, AER, VC, ACS, PASID, LTR, ARI, TPH, data-link feature, 16GT PHY, and lane margining.
- Neighbor chunks in this same generated header define preceding `BIF_CFG_DEV1_EPF0_0` fields and following `BIF_CFG_DEV1_EPF1_0` extended capability/error-reporting fields.

## Risks And Invariants

- The primary invariant is exact agreement between mask, shift, field name, register name, and the matching offset macro. A wrong numeric mask or shift can compile cleanly while programming the wrong PCIe config bit.
- Token-pasting and `REG_SET_FIELD`-style consumers depend on exact macro spelling. Renaming fields or changing suffix order is an API break even if values remain unchanged.
- Shift/mask pairs must stay consistent. For a field named `X`, `X__SHIFT` and `X_MASK` must describe the same bit range.
- Width matters. Some registers are 8-bit or 16-bit PCI config fields represented in 32-bit access words; masks such as `0xFFL`, `0xFFFFL`, and high-word masks must not be widened or narrowed casually.
- Shared offsets in the companion offset header are expected for packed PCI config registers and capability aliases. Duplicate offset or repeated field-pattern checks must account for these intentional overlays.
- Repeated lane and table macros are highly regular but instance-sensitive. Copy/paste or generation errors in a lane number, prefix, or mask can affect only one physical lane and may be hard to diagnose from generic link failures.
- The line range is not a standalone semantic unit: it begins after the heading for `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3` and ends before the last mask for `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`.
- This is generated ASIC register-map data. Manual edits should be treated as high risk unless checked against the authoritative register database or generator output.

## Unresolved Cross-Chunk References

- The definitions immediately before line 63542 include the heading for `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3` and earlier `BIF_CFG_DEV1_EPF0_0` standard config fields such as vendor/device ID, command/status, class code, BAR1, and BAR2.
- The definitions immediately after line 66005 include `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST__NEXT_PTR_MASK` and the rest of EPF1 AER status/mask/severity/correctable-error/log fields.
- The matching offsets, base addresses, and base indexes are in `nbio_7_2_0_offset.h`; this chunk alone cannot resolve absolute MMIO/PCIe config addresses.
- Direct use sites for most specific `BIF_CFG_DEV1_EPF0_0_*` and `BIF_CFG_DEV1_EPF1_0_*` macros are not visible in this chunk. Some may be unused, generated for completeness, or consumed indirectly through common register-field macros.
- Hardware reset values, access permissions, side effects on read/write-one-to-clear fields, and generation provenance are not encoded in this mask header and must be obtained from the ASIC register specification or generator inputs.


### chunk_fedbe8c1e4d7_0028 lines 66006-68487

# Chunk Research: chunk_fedbe8c1e4d7_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 66006-68487

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It contains C preprocessor definitions only: no functions, structs, enums, executable statements, or include directives appear in the requested range.

The slice starts at the final mask macro for `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, then covers the remainder of the visible `BIF_CFG_DEV1_EPF1_0` PCIe extended-capability field definitions through its TPH steering table. At line 66771 it enters `addressBlock: nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` and defines the beginning of the `BIF_CFG_DEV2_EPF0_0` PCI config-space and PCIe capability field map through `BIF_CFG_DEV2_EPF0_0_MARGINING_PORT_STATUS`. The chunk ends immediately before the per-lane PCIe margining control/status register groups.

## APIs And Data Defined

- The public API surface is 2,109 `#define` constants named in the generated form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants define the bit offset of a hardware register field.
- `_MASK` constants define the already-positioned bit mask for the same field. Most masks are 32-bit constants with an `L` suffix; several PCI config fields use 16-bit-looking masks such as `0x00FFL`, `0xFF00L`, or `0x0001L`.
- The macros are meant to pair with address macros in `nbio_7_2_0_offset.h`, for example `regBIF_CFG_DEV1_EPF1_0_PCIE_UNCORR_ERR_STATUS` and `regBIF_CFG_DEV2_EPF0_0_PCIE_TPH_REQR_CAP`.

Major visible register groups:

- `BIF_CFG_DEV1_EPF1_0_PCIE_*`: advanced error reporting status/mask/severity, correctable error status/mask, AER control, header logs, TLP prefix logs, resizable BAR capability/control for BAR1-BAR6, power budget, dynamic power allocation, ACS, PASID, ARI, TPH requester capability/control, and TPH steering table entries 0-63.
- `BIF_CFG_DEV2_EPF0_0_*`: PCI configuration header fields such as vendor/device ID, command/status, class/revision, cache/latency/header/BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, subsystem adapter ID, power management, USB-related `SBRN`/`FLADJ`/`DBESL_DBESLD`, PCIe capability, device/link capability/control/status, MSI and MSI-X, vendor-specific capability, virtual channels, AER, BAR, power budget, DPA, secondary PCIe capability, per-lane equalization, ACS, PASID, LTR, ARI, TPH, DLF, 16GT PHY/link/equalization, and margining port capability/status.
- Repeated tables are prominent: both visible device/function blocks expose `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63`, each with lower and upper 8-bit steering-tag entries.
- Repeated lane groups are visible for `BIF_CFG_DEV2_EPF0_0_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15 and `BIF_CFG_DEV2_EPF0_0_LANE_0_EQUALIZATION_CNTL_16GT` through lane 15, with downstream/upstream preset fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by driver code and helper macros during MMIO or PCIe-port register access.

The usual consuming flow is:

1. NBIO code includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field positions.
2. A caller reads or constructs a register value using `RREG32_*`, `WREG32_*`, or PCIe-port helpers around `SOC15_REG_OFFSET(...)`.
3. Field helper macros such as `REG_SET_FIELD` or related AMDGPU bitfield helpers paste the register and field names to locate `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
4. The transformed value is written back to hardware, or read fields are interpreted as capability/status data.

This chunk therefore affects control flow indirectly. A wrong shift or mask can make later code test the wrong status bit, fail to clear or mask a PCIe error, advertise the wrong capability, or program the wrong lane/link/power-management field.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumer-visible state is hardware register state in NBIO PCIe configuration and capability space.
- Error-related fields cover AER uncorrectable and correctable status, mask, and severity bits such as DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, malformed TLP, ECRC, unsupported request, ACS violation, internal error, blocked TLP, and TLP-prefix errors.
- Link and capability state includes PCIe command/status, device and link capabilities, control/status registers, link speed/width, ASPM/L1 PM substates-related bits, completion timeout controls, MSI/MSI-X tables, virtual-channel resources, ACS/PASID/ARI/LTR/TPH, data-link feature exchange, 16GT equalization, and margining readiness.
- BAR and power-management state includes resizable BAR size/control fields, power budget data and capability fields, and DPA substate power-allocation entries.
- Per-lane state is represented by repeated equalization-control fields for lanes 0-15 in both standard and 16GT capability areas.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header and the sibling offset header for NBIO 7.2 register access.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies the matching `reg...` address macros and `..._BASE_IDX` macros. This chunk only supplies field shifts and masks.
- AMDGPU register helper macros such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `REG_SET_FIELD` provide the actual register access and bitfield packing/unpacking semantics.
- Neighbor generated NBIO headers, including `nbio_7_7_0_sh_mask.h` and `nbio_7_11_0_sh_mask.h`, contain closely related field maps. They are useful for comparison, but this file is the authoritative map for NBIO 7.2.0 users.
- PCI/PCIe architectural definitions are implicit dependencies for field semantics: many names directly mirror standard PCIe capability, AER, ACS, PASID, ARI, TPH, DLF, 16GT PHY, and margining registers.

## Risks And Invariants

- The core invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently corrupt PCIe configuration, error handling, interrupt delivery, or link training behavior.
- Shift/mask pairs must remain synchronized. Automated checks should verify that each visible field has the expected partner, while accounting for chunk boundaries.
- The requested range begins in the middle of `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`; only `NEXT_PTR_MASK` is visible here, so a chunk-local checker will report that group as incomplete unless it reads the previous chunk.
- The requested range ends after `BIF_CFG_DEV2_EPF0_0_MARGINING_PORT_STATUS`; the following lane margining control/status groups are outside this chunk and are required for the complete PCIe margining capability.
- Repeated TPH steering-table entries and lane-equalization entries are structurally regular. Copy/paste or generator drift in one lane/table index would compile but program the wrong lane or table slot.
- Similar-looking `DEV1_EPF1` and `DEV2_EPF0` macro families must not be interchanged. They describe different PCI device/function blocks even when many fields have identical PCIe-standard names and bit positions.
- Some fields intentionally use full-register masks such as `0xFFFFFFFFL`; width-based validation must not treat those as suspicious in header-log, TLP-prefix-log, BAR, MSI address, or scratch-style registers.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` is in the previous chunk, including its `CAP_ID`, `CAP_VER`, `NEXT_PTR`, and earlier mask definitions.
- Earlier `BIF_CFG_DEV1_EPF1_0` PCI config and PCIe capability definitions are outside this range; this chunk only contains the later capability tail for that function.
- The rest of `BIF_CFG_DEV2_EPF0_0` margining support follows after line 68487, starting with `BIF_CFG_DEV2_EPF0_0_LANE_0_MARGINING_LANE_CNTL` and lane status definitions.
- Absolute addresses and base indexes for all registers named here must be resolved from `nbio_7_2_0_offset.h`; this chunk cannot determine them on its own.
- The runtime paths that read or write these fields are outside the chunk. The visible source confirms inclusion from `amdgpu/nbio_v7_2.c`, but not every macro in this range has a direct textual use in that file.


### chunk_0d920520b6db_0029 lines 68488-70949

# Chunk Research: chunk_0d920520b6db_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 68488-70949

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice for BIF/PCIe configuration-space register fields under `BIF_CFG_DEV2`. It contains only C preprocessor macros and register-block comments. There are no functions, structs, enums, includes, conditionals, or executable statements.

The range contains 2,132 `#define` lines: 1,066 `__SHIFT` macros and 1,066 `_MASK` macros. It spans 324 visible register comments: 32 comments for the tail of `BIF_CFG_DEV2_EPF0_0` PCIe lane margining registers, 189 comments for a full `BIF_CFG_DEV2_EPF1_0` address block, and 103 comments for the beginning-to-middle of the following `BIF_CFG_DEV2_EPF2_0` address block. Two explicit generated address-block markers appear: `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp` at line 68778 and `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` at line 70094.

## APIs And Data Defined

- The public API surface is a set of generated constants named `BIF_CFG_DEV2_<EPF>_<INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV2_<EPF>_<INSTANCE>_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants encode the starting bit position of a field. `_MASK` constants encode the in-register field bitmask, using integer literals such as `0x0001L`, `0xFFFFL`, and `0xFFFFFFFFL`.
- The header slice provides field layout metadata only. It does not define register offsets, register accessors, value enums, validation logic, or hardware sequencing.
- Lines 68488-68775 define `BIF_CFG_DEV2_EPF0_0_LANE_[0-15]_MARGINING_LANE_CNTL` and matching `..._STATUS` field metadata. Each lane has `RECEIVER_NUMBER`, `MARGIN_TYPE`, `USAGE_MODEL`, and `MARGIN_PAYLOAD` fields, with status variants carrying the same bit layout and `_STATUS` field names.
- Lines 68778-70091 define the `BIF_CFG_DEV2_EPF1_0` PCI configuration and extended capability register field masks. This includes conventional config-space identity/control/status registers, BAR and ROM/CIS/adaptor fields, MSI/MSI-X tables, PCIe capability blocks, AER status/mask/severity/logging, enhanced BAR capabilities, power budget, DPA, ACS, PASID, ARI, TPH requester capability/control, and all visible TPH steering table entries 0-63.
- Lines 70094-70949 begin the parallel `BIF_CFG_DEV2_EPF2_0` register-field block. The visible EPF2 portion repeats the same base PCI config, PCIe capability, MSI/MSI-X, vendor-specific, AER, BAR, power budget, and DPA capability layout through `PCIE_DPA_LATENCY_INDICATOR`.
- Many EPF1 and EPF2 definitions mirror standard PCI/PCIe bitfields: command bits, status bits, class code, header/BIST, capability list pointers, power-management capability/status, PCIe device/link capability/control/status, MSI/MSI-X capability fields, AER error bits and header logs, ACS/PASID/ARI/TPH controls, and DPA/power-budget fields.
- Full-width data/log registers are exposed with `0xFFFFFFFFL` masks, for example AER header logs and TLP prefix logs. Narrow 8-bit, 16-bit, and bitfield masks dominate the conventional config and capability registers.

## Control Flow

There is no runtime control flow in this chunk. These macros become part of control flow only when included by driver code that programs or reads NBIO PCIe configuration registers.

The implied consuming flow is:

1. A driver source includes this `*_sh_mask.h` header with the matching NBIO 7.2.0 offset/address header.
2. Register helpers combine an offset macro with a field's `_MASK` and `__SHIFT` macros.
3. Write paths shift a logical value into position, mask it, and update the target register, often through generated AMDGPU register access macros.
4. Read paths mask and shift hardware register values back into logical fields.
5. Capability-management flows may walk capability headers using `CAP_ID`, `CAP_VER`, and `NEXT_PTR`, but this header only supplies the bit positions for those fields.

Several hardware procedures are visible as field families rather than code: PCI command/status programming, power-management status/control updates, PCIe link capability/control/status handling, MSI/MSI-X setup, AER status clearing/masking/severity programming, TPH steering table programming, DPA substate/power information reporting, and per-lane PCIe margining control/status exchange.

## State And Data Effects

- This header has no mutable software state and performs no I/O by itself.
- Consumers can use the macros to mutate device hardware state in NBIO BIF PCI configuration space, especially command enables, power-management controls, PCIe link/device controls, interrupt capabilities, AER masks/severities, BAR sizing controls, DPA controls, ACS/PASID/ARI enables, TPH requester steering, and EPF0 lane margining controls.
- Status and log fields expose hardware state to software. Examples include PCI status bits, PME status, link/device status, AER correctable/uncorrectable error statuses, first-error pointers, header/TLP prefix logs, DPA status, and margining lane status payload fields.
- Some fields are paired command/status or enable/capability relationships. Examples include `MARGINING_*` control versus status fields, `ECRC_CHECK_CAP` versus `ECRC_CHECK_EN`, capability fields versus control-enable fields for ACS/PASID/ARI/TPH, and DPA capability/status/control fields.
- EPF1 includes a complete 64-entry TPH steering table region, each with lower and upper 8-bit entries. Consumers that program the table must preserve the paired low/high byte layout.
- EPF1 and EPF2 register groups are deliberately parallel. A consumer or generated accessor must select the correct EPF prefix; the field layout similarity does not imply the same address.

## Dependencies

- The matching NBIO 7.2.0 offset header is required to map these field names to MMIO/config-space register addresses. This chunk only defines bit layout.
- Consumers depend on AMDGPU/NBIO register helper macros that token-paste register names with `__SHIFT` and `_MASK` suffixes and apply read-modify-write operations.
- Hardware semantics depend on the PCI/PCIe specification and AMD NBIO register database used to generate this file. The meanings and valid values for many multi-bit fields are not encoded here.
- EPF1 and EPF2 definitions depend on adjacent generated address blocks for full per-function coverage. EPF0 lane margining starts before this chunk, and EPF2 continues after this chunk.
- Interrupt, AER, ACS/PASID/ARI/TPH, DPA, BAR, and power-management behavior depends on driver code outside this header to sequence reads/writes and respect capability presence.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can corrupt PCI command bits, link controls, interrupt configuration, error reporting, BAR sizing, power-management state, TPH steering, or lane margining transactions.
- Macro names are part of the generated API. Token-pasting users require exact register and field spellings, including `EPF1` versus `EPF2`, `_64` suffixes, numbered BAR/log/table registers, and names such as `DBESL_DBESLD`, `CORR_INT_ERR`, `HDR_LOG_OVFL`, and `TPH_ST_*`.
- Each visible field in this range has both a shift and mask definition. Any automated checker should preserve that pairing and should account for repeated parallel EPF1/EPF2 layouts.
- Multi-bit fields must not be treated as booleans. Examples include class code bytes, BAR size/index fields, payload/read-request sizes, link speed/width, extended tag controls, AER severity/status groups, DPA latency/power allocation fields, and TPH steering entries.
- Status bits may be write-one-to-clear or otherwise side-effectful in real PCIe hardware. This header cannot express those access semantics, so consumers must not infer safe writes from masks alone.
- Capability-list fields (`CAP_ID`, `CAP_VER`, `NEXT_PTR`) are just bit layouts. Incorrect `NEXT_PTR` use in external code could mis-walk PCIe extended capabilities.
- The high degree of EPF1/EPF2 duplication increases copy/paste risk. Using an EPF1 field macro with an EPF2 offset, or vice versa, may compile in macro-heavy code but describe the wrong register block.
- Some fields are reserved or spec-evolution-sensitive. Read-modify-write users should preserve unrelated bits unless hardware documentation says otherwise.

## Unresolved Cross-Chunk References

- Lines before 68488 define the preceding EPF0 margining capability and port-level fields. The visible slice starts at lane 0 margining lane control, so the containing `PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, and `MARGINING_PORT_STATUS` context is only visible from the nearby preceding chunk.
- EPF0 lane margining offset/address macros are not present here, so the physical placement of each lane control/status register remains external.
- Lines after 70949 continue the `BIF_CFG_DEV2_EPF2_0` block after `PCIE_DPA_LATENCY_INDICATOR`, including at least DPA status/control/substate allocation and later enhanced capability groups visible in the adjacent file context.
- EPF1 may have prior or following related address blocks for other functions/devices not visible here. This chunk contains the complete visible EPF1 block between the two address-block markers, but not the global NBIO register map.
- The driver code that consumes these macros is outside this chunk, so actual sequencing for MSI/MSI-X programming, AER handling, DPA control, ACS/PASID/ARI enablement, TPH table programming, and PCIe margining remains unresolved.


### chunk_481abed8e9ca_0030 lines 70950-73398

# Chunk Research: chunk_481abed8e9ca_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 70950-73398

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice. It contains C preprocessor field definitions for PCIe configuration-space registers and enhanced capability registers. The range is data-only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are present in this slice.

The chunk starts in the tail of the `BIF_CFG_DEV2_EPF2_0` endpoint-function register map with DPA, ACS, PASID, ARI, TPH requester, and TPH steering-tag table fields. It then has empty address-block markers for `nbio_nbif0_pciemsix_0_mp2_MSIXTDEC` and `nbio_nbif0_pciemsix_0_mp2_MSIXPDEC`, followed by the `nbio_pcie0_bifplr0_cfgdecp` bridge/root-port configuration decode block. Most of the range is `BIFPLR0_0_*` PCI/PCIe root-port capability, status, control, error-reporting, multicast, low-power, DPC, ESM, DLF, and 16 GT/s PHY field definitions.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Within the requested range there are 2,155 visible `#define` directives: 1,078 shift macros and 1,077 mask macros. The one-count mismatch is caused by the chunk ending at line 73398 before `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT__LANE_7_USP_16GT_TX_PRESET_MASK` on line 73399.
- Shift macros provide the bit position for a field. Mask macros provide the literal bit mask, usually with an `L` suffix and widths ranging from byte/word fields to full `0xFFFFFFFFL` capture/log registers.
- The macros are paired with register-offset definitions from `nbio_7_2_0_offset.h`, for example `regBIF_CFG_DEV2_EPF2_0_*` offsets around the same endpoint-function map and `cfgBIFPLR0_0_*`/root-port config offsets in related generated NBIO offset headers.

Major visible register families include:

- `BIF_CFG_DEV2_EPF2_0_PCIE_DPA_*`: dynamic power allocation status/control plus eight substate power allocation bytes.
- `BIF_CFG_DEV2_EPF2_0_PCIE_ACS_*`, `PASID_*`, `ARI_*`, and `TPH_REQR_*`: enhanced capability headers, capability bits, enable/control bits, and TPH steering tag tables 0-63.
- `BIFPLR0_0_VENDOR_ID` through classic bridge/header fields: vendor/device IDs, command/status, revision/class, cache/latency/header/BIST, bus numbering, I/O and memory base/limit windows, ROM, interrupt line/pin, and bridge control.
- `BIFPLR0_0_PMI_*`, `PCIE_CAP*`, `DEVICE_*`, `LINK_*`, `SLOT_*`, and `ROOT_*`: standard PCI PM and PCIe capability fields for power state, error enables, payload/read request sizing, link speed/width/status, slot hotplug, root error/PME state, and PCIe capability version/type metadata.
- `BIFPLR0_0_MSI_*`, `SSID_*`, and `MSI_MAP_*`: MSI capability/message address/data fields, subsystem ID fields, and MSI mapping capability flags.
- Vendor-specific and virtual-channel capability blocks: VSEC headers/scratch registers and VC port/resource capability, control, status, TC-to-VC maps, and VC negotiation state.
- Device serial number and Advanced Error Reporting: DSN dwords, uncorrectable/correctable status, masks, severity, ECRC/multiple-header controls, header logs, root error command/status, source IDs, and TLP prefix logs.
- Secondary PCIe and equalization controls: link control 3, lane error status, and lane 0-15 equalization preset/hint fields for the non-16GT secondary capability.
- ACS and multicast on `BIFPLR0_0`: source validation, translation blocking, peer-to-peer redirect/egress control, multicast group/window/address/receive/block/overlay BAR fields.
- L1 PM substates and DPC/RP PIO: L1.1/L1.2 capability/control timing fields, DPC trigger/control/status/source ID, and RP PIO status/mask/severity/system-error/exception plus TLP header/prefix logs.
- ESM, DLF, and 16GT PHY capability blocks: ESM status/control and speed buckets from 8.0 GT/s through 28.0 GT/s, data-link feature exchange/status, 16GT link equalization status, parity mismatch status, and the beginning of per-lane 16GT TX preset controls.

## Control Flow

There is no runtime control flow in this chunk. These definitions affect behavior only through macro expansion in code that reads, writes, or updates NBIO/PCIe registers.

Typical consuming flow:

1. NBIO or display code includes `nbio_7_2_0_offset.h` and `nbio_7_2_0_sh_mask.h`.
2. Code obtains a register offset through generated `reg*` or `cfg*` constants and reads/writes it through AMDGPU helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, or `WREG32_PCIE_PORT`.
3. Field values are extracted or inserted with helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`, which depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names.

Incorrect values in this chunk can redirect later control decisions indirectly. For example, wrong PCIe link status masks can misreport negotiated speed/width or training state; wrong AER/DPC masks can hide or misclassify errors; wrong L1 PM or DLF fields can program unsupported low-power/link-feature behavior.

## State And Data Effects

- The chunk itself has no mutable program state and performs no I/O.
- Consumers use these constants to manipulate hardware state in PCIe/NBIO configuration space.
- Hardware state represented here includes endpoint and root-port capability advertisement, command/status enable bits, bridge window decoding, MSI configuration, PCIe link training/status, ACS/PASID/ARI/TPH features, VC mapping, AER/DPC error handling, multicast routing, L1 PM substates, data-link feature exchange, ESM speed capability reporting, and 16GT equalization/parity state.
- Many status registers are likely read/clear or write-one-to-clear at runtime according to PCIe semantics, but this header does not encode access type. Consumers must know the register semantics from hardware documentation or higher-level driver code.
- The repeated table/pattern families are stateful at the hardware level: TPH tables encode steering tags, lane equalization controls encode per-lane presets, ESM capability bits advertise supported speeds, and RP PIO/AER logs capture failing TLP context.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both `nbio/nbio_7_2_0_offset.h` and this shift/mask header. It uses the generated masks through register helper macros for NBIO setup, strap revision extraction, memory-controller access enablement, doorbell ranges, interrupt control, and related NBIO programming.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` include `nbio_7_2_0_offset.h`; any field-level manipulation of these NBIO registers also requires matching shift/mask definitions from this file or equivalent local constants.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, which supplies register addresses/base indexes. This chunk supplies only bit layout within those registers.
- Register access depends on AMDGPU register helper infrastructure such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- Semantic interpretation depends on the PCI/PCIe specifications and AMD's generated register database. This chunk records bit positions and masks, not reset values, access permissions, side effects, or legal field encodings.

## Risks And Invariants

- Numeric fidelity is the central invariant. A single wrong shift or mask can compile cleanly while setting, clearing, or reading the wrong hardware bit.
- Macro names are part of the API. Token-pasting and helper macros depend on exact register and field names, including prefixes such as `BIF_CFG_DEV2_EPF2_0_` and `BIFPLR0_0_`.
- Shift/mask pairs must match. For example, a mask like `0xF8000000L` must correspond to a shift of `0x1b`; validators should compare both width and position.
- Repeated families should remain structurally regular: TPH tables 0-63 use lower/upper 8-bit entries, equalization lane blocks repeat per lane, RP PIO status/mask/severity/system-error/exception share CFG/IO/MEM bit positions, and ESM capability dwords map contiguous speed buckets.
- Some generated names are awkward but intentional API contracts, such as fields containing repeated words (`*_MASK_MASK`) or typo-like names (`SUPPORED`). Renaming them for style would break consumers.
- Empty address-block markers for MSI-X decode sections indicate generated block boundaries with no visible field macros in this slice; they should not be treated as missing code.
- Access-type assumptions are not visible here. Error status, DPC, PME, slot status, and link status fields may have hardware-specific clear/update rules that cannot be inferred safely from masks alone.
- This chunk is not a standalone complete header. It begins and ends inside the generated file, so local pair-count checks need to account for cross-chunk continuation.

## Unresolved Cross-Chunk References

- Lines before 70950 contain the beginning of the `BIF_CFG_DEV2_EPF2_0` endpoint-function map. This chunk starts at `PCIE_DPA_STATUS`, so earlier base PCI configuration, PM, MSI, PCIe link/device, and related endpoint fields are outside scope.
- Line 73399 contains `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT__LANE_7_USP_16GT_TX_PRESET_MASK`, the missing partner for the lane 7 USP shift visible at line 73397. Later lines continue 16GT lane equalization controls for lanes 8 and above.
- The corresponding offsets for all visible registers are outside this chunk in `nbio_7_2_0_offset.h`; absolute register addresses and base indexes cannot be resolved from this shift/mask slice alone.
- Runtime users and policy decisions are outside the chunk. The header does not show which fields are actually used by `nbio_v7_2.c`, DCN resource code, PCIe link management, AER/DPC handling, or firmware/BIOS setup paths.
- Reset values, legal encodings, access permissions, and side effects require the generated hardware register database or PCIe/AMD documentation, not just this header.


### chunk_ffd17a5239ad_0031 lines 73399-75822

# Chunk Research: chunk_ffd17a5239ad_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 73399-75822

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header segment. It contains only C preprocessor `#define` constants and register-name comments; it defines no functions, types, storage, inline helpers, or executable logic.

The requested range contains 2,167 visible `#define` lines and 255 visible register/comment lines. It starts mid-register with the final visible mask for `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT`, continues through the rest of the `BIFPLR0_0` PCIe link-register field definitions in this area, switches at line 73979 to the `nbio_pcie0_bifplr1_cfgdecp` address block, and ends mid-register inside `BIFPLR1_0_PCIE_ESM_CAP_7`.

Major visible areas are:

- `BIFPLR0_0` per-lane 16 GT equalization presets for lanes 8-15, plus the tail of lane 7.
- `BIFPLR0_0` PCIe margining enhanced capability, port/lane margining control and status for lanes 0-15.
- `BIFPLR0_0` CCIX and ESM capability/control/status fields, including per-lane 20 GT and 25 GT ESM equalization presets.
- The start and most of the `BIFPLR1_0` PCI/PCIe configuration-space bitfield map: base PCI bridge config, PM, MSI, PCIe capability, VC, AER, secondary PCIe, ACS, multicast, L1 PM substates, DPC/RP PIO, and ESM capability fields.

## APIs And Macro Surface

The public surface is macro-only. Each field is exposed through the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` for the starting bit position.
- `<REGISTER>__<FIELD>_MASK` for the bit mask, usually with an `L` suffix.

Consumers pair these constants with matching register offsets from `nbio_7_2_0_offset.h` and AMDGPU register helpers or token-pasting macros. Direct includes of this header are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`; display resource files include the matching offset header.

Important macro families in this chunk include:

- `BIFPLR0_0_LANE_[8-15]_EQUALIZATION_CNTL_16GT`: downstream/upstream 16 GT TX preset fields at nibbles `0x0` and `0x4` with masks `0x0F` and `0xF0`.
- `BIFPLR0_0_LANE_[0-15]_MARGINING_LANE_CNTL` and `_STATUS`: lane receiver number, margin type, usage model, and margin payload fields, mirrored between control and status registers.
- `BIFPLR0_0_PCIE_CCIX_*`: CCIX capability list/header, ESM capability/status/control, supported data-rate bits, optimized TLP format support, and ESM lane equalization controls for 20 GT and 25 GT.
- `BIFPLR1_0_*`: standard PCI bridge configuration registers such as vendor/device IDs, command/status, class/revision, bus numbering, I/O and memory windows, interrupt and bridge control, ROM base, capability pointers, and subsystem IDs.
- `BIFPLR1_0_PCIE_*`: PCIe capability registers for device/link/slot/root controls and statuses, Gen2+ device/link fields, MSI, vendor-specific and virtual-channel capabilities, AER status/mask/severity/logging, secondary PCIe link equalization, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM.
- `BIFPLR1_0_PCIE_LANE_[0-15]_EQUALIZATION_CNTL`: per-lane downstream/upstream TX preset and RX preset-hint fields.
- `BIFPLR1_0_PCIE_ESM_CAP_[1-7]`: bitmaps advertising supported ESM speeds in 0.1 GT/s-style increments, covering 8.0G through the partial 27.5G range visible in this chunk.

## Control Flow

There is no direct runtime control flow in this chunk. The constants describe bit placement for external MMIO or configuration-space access code.

The implied consuming flows are:

- Link training/equalization code can program or inspect per-lane presets through the 16 GT, 20 GT, 25 GT, and PCIe lane equalization fields.
- PCIe margining software can check capability-list and port-ready bits, write lane margining control fields, then read back corresponding lane status fields.
- CCIX/ESM control code can select ESM data rates, enable ESM, request calibration, set reach/retimer/timeout fields, and poll ESM status or calibration-complete bits.
- PCI/PCIe configuration code can update bridge command, bus/window, power management, MSI, link, slot, root, VC, ACS, multicast, DPC, and L1 PM substate controls while reading status and capability fields.
- AER and RP PIO error-handling code can read status bits, set masks/severity/sys-error/exception policies, inspect header/prefix logs, and identify first-error/source fields.

The header does not encode access permissions, reset values, write-one-to-clear behavior, or required programming sequences; those semantics must come from the hardware specification or consumers.

## State Represented

This chunk has no mutable software state. It models hardware/configuration state through packed field constants:

- Link and lane state: current/target link speed, negotiated width, link training, data-link active, bandwidth notifications, DRS, equalization completion phases, per-lane error bits, and lane TX/RX preset hints.
- PCI bridge state: command enables, status errors, bus numbering, I/O and memory aperture bounds, bridge reset/control bits, interrupt line/pin, capability pointers, and subsystem identity.
- Power-management state: PM capability/status control, PME enable/status, L1.1/L1.2 support/enables, common-mode restore and power-on timing values.
- Interrupt and message state: MSI enable/count/address/data, root error command/status, advanced error interrupt message number, DPC interrupt/status bits, and RP PIO policy bits.
- Error state: correctable/uncorrectable AER status, mask, severity, ECRC controls, TLP header logs, TLP prefix logs, root error source IDs, DPC trigger reason/source, and RP PIO CFG/IO/MEM UR/CA/CTO classes.
- Isolation and routing state: ACS capability/control, virtual channel arbitration/resource maps, multicast group/window/block/overlay fields, and CCIX optimized TLP format enable.
- ESM capability/control state: CCIX ESM support bits for common PCIe rates, BIFPLR1 ESM enable/status fields, and dense ESM speed-capability bitmaps.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies the matching register addresses/offsets. This chunk supplies only field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both the offset and shift/mask headers and is a direct consumer for NBIO 7.2 register access.
- AMDGPU register helpers and generated token-pasting macros outside this chunk are required to combine register names, masks, shifts, and values.
- Correctness depends on the generated ASIC register database behind both the offset and shift/mask headers. The source chunk itself provides no validation of field access width, read/write attributes, or reset values.
- Adjacent chunks are required for complete definitions at both boundaries of this requested range.

## Risks

- The range starts with only `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT__LANE_7_USP_16GT_TX_PRESET_MASK`; the register comment and earlier lane-7 shift/mask definitions are outside the chunk.
- The range ends after `BIFPLR1_0_PCIE_ESM_CAP_7__ESM_27P5G__SHIFT`; the remaining shifts and all masks for `PCIE_ESM_CAP_7` are outside the chunk.
- Many register families are mechanically repeated across lanes, virtual channels, capability-list headers, and AER/RP PIO status-mask-severity groups. A generator or copy/paste mismatch would compile but could target the wrong bit.
- Names such as `_STATUS`, `_MASK`, `_SEVERITY`, `_CLR`, `_ENABLE`, `_PENDING`, `_TRIGGER`, and `_LOG` imply different hardware semantics, but this header cannot distinguish read-only, write-one-to-clear, self-clearing, sticky, or normal read/write fields.
- Full-width masks such as `0xFFFFFFFFL` appear beside 8-bit, 16-bit, and 32-bit fields. Consumers must use the correct register access width and preserve reserved bits during read-modify-write.
- Error-policy fields are especially sensitive: changing AER masks/severity, root error reporting, DPC controls, ACS controls, or RP PIO sys-error/exception settings can alter platform error handling and isolation behavior.
- CCIX/ESM and per-lane equalization controls influence link training. Programming unsupported rate bits, wrong TX presets, or timeout/reach/retimer fields could break link bring-up or recovery.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT` and to capture the earlier lane 0-7 16 GT equalization definitions.
- Previous chunk: required to identify any immediately preceding BIFPLR0 capability/register groups that feed into the margining and CCIX blocks visible here.
- Next chunk: required to complete `BIFPLR1_0_PCIE_ESM_CAP_7`, including `ESM_27P6G` through `ESM_28P0G` shifts and all visible masks.
- Next chunk: begins the following BIFPLR1 data-link feature and 16 GT PHY capability groups, so ESM capability-list chaining and later enhanced-capability order are not complete in this chunk.
- External driver code and hardware documentation are required to resolve field reset values, access permissions, side effects, and required ordering for margining, CCIX/ESM, AER, DPC, ACS, VC, multicast, and L1 PM substate programming.


### chunk_30ce5e906164_0032 lines 75823-78257

# Chunk Research: chunk_30ce5e906164_0032

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 75823-78257

## Scope

This chunk is a preprocessor macro slice of the generated AMD NBIO 7.2.0 register field mask header. It contains no C functions, types, inline helpers, conditionals, includes, or executable statements. Its API surface is a dense set of `#define` constants for PCIe/NBIO register fields.

The range starts inside `BIFPLR1_0_PCIE_ESM_CAP_7`, then covers the tail of the `BIFPLR1_0` PCIe extended-speed/CCIX-related capability field definitions. It then enters `addressBlock: nbio_pcie0_bifplr2_cfgdecp` and defines most of the visible `BIFPLR2_0` PCI/PCIe configuration-space field masks from base PCI identification through part of the PCIe ESM capability bitmap family.

## APIs And Symbols

The visible API consists of 2,162 macro definitions. Each register field is generally represented as:

- `...__FIELD__SHIFT`: bit offset for encoding or decoding a field.
- `...__FIELD_MASK`: bit mask for isolating the same field.

Major `BIFPLR1_0` groups visible in this chunk:

- Tail of `PCIE_ESM_CAP_7`, with ESM support bits from `ESM_25P0G` through `ESM_28P0G`.
- Data Link Feature extended capability fields: `PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, and `DATA_LINK_FEATURE_STATUS`.
- PCIe 16 GT capability fields: `PCIE_PHY_16GT_ENH_CAP_LIST`, `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, local/RTM parity mismatch status, and per-lane equalization controls for lanes 0-15.
- PCIe receiver margining fields: `PCIE_MARGINING_ENH_CAP_LIST`, port capability/status, and per-lane margining control/status for lanes 0-15.
- CCIX and ESM fields: `PCIE_CCIX_CAP_LIST`, CCIX headers, CCIX capabilities, required/optional ESM capability, ESM status/control, per-lane ESM equalization controls for 20 GT and 25 GT, and CCIX optimized TLP format capability/control.

Major `BIFPLR2_0` groups visible in this chunk:

- Base PCI configuration fields: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bus numbering, I/O and memory windows, ROM base, interrupt line/pin, bridge control, vendor capability, adapter ID, PMI, PCIe capability, device/link/slot/root capability-control-status sets, and PCIe capability version 2 fields.
- Interrupt and identity capabilities: MSI capability list/control/address/data, SSID, and MSI map capability.
- PCIe extended capabilities: vendor-specific extended capability, virtual channel capability/resource controls for VC0 and VC1, device serial number, Advanced Error Reporting, secondary PCIe link/equalization controls, ACS, multicast, L1 PM sub-states, Downstream Port Containment, Root Port PIO status/mask/severity/system-error/exception/logging, and ESM capability/header/status/control fields.
- Per-lane structures: `BIFPLR2_0_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15, with downstream/upstream TX preset and RX preset hint masks.
- ESM bitmaps at the end: `PCIE_ESM_CAP_1` through the beginning of `PCIE_ESM_CAP_5`, covering data-rate support bits from `ESM_2P5G`/low-rate entries through `ESM_21P9G` shifts and the first masks for `ESM_19P0G` and `ESM_19P1G`.

## Control Flow

There is no runtime control flow. The only behavior is C preprocessing: consumers include this header and use the symbols as compile-time constants in register read/modify/write operations or decode paths.

The text is structurally ordered by generated comment headers. Register groups are adjacent, and the `addressBlock` comment at line 76530 marks a namespace transition from `BIFPLR1_0` to `BIFPLR2_0`, but the C compiler does not enforce this grouping.

## State Model

No software storage is declared or mutated in this chunk. The macros describe external hardware register state:

- `_SHIFT` values define field start positions inside 16-bit or 32-bit PCI/PCIe config registers.
- `_MASK` values define field widths and valid bit positions.
- Names encode intended semantics such as capability bits, enable bits, status bits, error masks, error severity bits, log dwords, address windows, MSI routing, link training state, power-management timing, DPC state, ACS policy, and ESM supported speeds.

Several field families represent hardware state with write-sensitive behavior in consumers, including command enables, bus-mastering, interrupt disable, PME status/control, link retrain/disable, MSI enable, AER status/mask/severity, ECRC generation/checking, ACS redirect controls, L1 PM sub-state controls, DPC trigger/control/status, and ESM control/status. This header does not specify reset values, access sizes, write-one-to-clear policy, or sequencing.

## Dependencies

This chunk depends on the broader generated AMD register-header convention:

- Register address or offset definitions are expected in companion NBIO headers; this file only supplies field shifts and masks.
- Consumers are expected to combine these constants with AMDGPU register access helpers or PCI configuration access code elsewhere in the Linux DRM AMD tree.
- Correct interpretation depends on PCI/PCIe configuration-space semantics, including capability lists, extended capabilities, MSI, power management, AER, ACS, VC, L1 PM sub-states, DPC, Root Port PIO, link equalization, CCIX, and ESM.
- The `BIFPLR1_0` and `BIFPLR2_0` prefixes are part of the hardware namespace. Matching register offsets, base instances, and access paths must be supplied outside this chunk.

There are no macro functions or local calculations here. Each constant is standalone numeric data emitted into the preprocessor namespace.

## Risks

- The chunk begins mid-register inside `BIFPLR1_0_PCIE_ESM_CAP_7`; earlier shifts for `ESM_25P0G` through `ESM_27P5G` and the register comment are outside this line range. A whole-register summary must include the preceding chunk.
- The chunk ends mid-register inside `BIFPLR2_0_PCIE_ESM_CAP_5`; only shifts and the first two masks are visible for that register. The remaining masks for `ESM_19P2G` and later rates are in the following chunk.
- Generated mask headers are fragile API data. A one-bit drift in a `_SHIFT` or `_MASK` value would compile cleanly but could misprogram PCIe/NBIO hardware or misdecode hardware status.
- Some visible masks describe side-effecting or sticky status registers, especially AER, DPC, PME, Root Port PIO, and link control/status fields. The safety policy is not encoded here, so consumer code must know which fields are read-only, write-one-to-clear, or require protected sequencing.
- Many per-lane and per-speed definitions are repetitive. Visual review is prone to missing copy-generation errors, lane index mismatches, or inconsistent suffix changes.
- Capability-list `CAP_ID`, `CAP_VER`, and `NEXT_PTR` masks must align with companion address definitions and PCIe capability chain layout. This chunk cannot verify that the visible fields are placed at the correct offsets.

## Unresolved Cross-Chunk References

- Preceding chunk: needed for the start of `BIFPLR1_0_PCIE_ESM_CAP_7`, including the register comment and earlier ESM support shift definitions.
- Following chunk: needed for the rest of `BIFPLR2_0_PCIE_ESM_CAP_5` masks and likely later `BIFPLR2_0` ESM capability registers.
- Companion offset/address headers: required to map these masks to actual config-space offsets under `nbio_pcie0_bifplr2_cfgdecp` and the earlier `BIFPLR1_0` block.
- Runtime consumers: required to establish access width, read/write permissions, clear semantics, lock/protection requirements, and ordering for PCIe link, error handling, DPC, ACS, L1 PM, CCIX, and ESM programming.


### chunk_b5b5859f92f3_0033 lines 78258-80691

# Chunk Research: chunk_b5b5859f92f3_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 78258-80691

## Scope

This chunk is a generated AMD NBIO 7.2.0 ASIC register shift/mask header slice. It contains C preprocessor constants and register-heading comments only; there are no functions, structs, enums, executable statements, or software-owned local variables.

The requested range starts inside `BIFPLR2_0_PCIE_ESM_CAP_5`, after that register's comment and shift definitions have already appeared before line 78258. It continues through the tail of the `BIFPLR2_0` PCIe root-port register field definitions, switches at line 79081 to `addressBlock: nbio_pcie0_bifplr3_cfgdecp`, and then defines a large portion of the `BIFPLR3_0` PCIe bridge/root-port field map. The range ends inside `BIFPLR3_0_PCIE_ESM_CAP_3`, before the remaining shift and mask definitions for that register.

Major visible register families include:

- `BIFPLR2_0` ESM capability bitmap registers, Data Link Feature capability/status registers, 16 GT/s PHY/link/equalization registers, lane margining control/status pairs for lanes 0-15, CCIX capability/control/status registers, 20 GT/s and 25 GT/s ESM equalization controls, and CCIX translation control.
- `BIFPLR3_0` conventional PCI/PCIe configuration-space style registers, including vendor/device/class/header/bridge window/MSI fields.
- `BIFPLR3_0` PCIe capability, root, device, link, slot, MSI, SSID, MSI mapping, vendor-specific, Virtual Channel, serial number, Advanced Error Reporting, Secondary PCIe, ACS, Multicast, L1 PM Substates, Downstream Port Containment, Root Port PIO, and ESM registers.

## APIs And Data Defined

The public API is the generated macro naming contract for NBIO register bitfields:

- `BIFPLR2_0_*__*__SHIFT` and `BIFPLR3_0_*__*__SHIFT` constants define bit offsets.
- Matching `BIFPLR2_0_*__*_MASK` and `BIFPLR3_0_*__*_MASK` constants define already-positioned field masks.
- `//BIFPLR*_0_*` comments group field constants by hardware register.
- The `// addressBlock: nbio_pcie0_bifplr3_cfgdecp` comment marks the transition from the `BIFPLR2_0` generated address block to the `BIFPLR3_0` block; it is not a C symbol.

Visible `BIFPLR2_0` APIs cover per-speed and per-lane PCIe feature state:

- ESM capability bitmaps map decimal GT/s rates to individual bits, including the tail of `ESM_19P2G` through `ESM_21P9G`, complete `ESM_22P0G` through `ESM_28P0G`, and related ESM/CCIX control fields.
- DLF fields expose local scaled flow-control support, local feature support bitmaps, exchange enable, remote support, and validity.
- 16 GT/s capability/status fields expose equalization completion and phase success, local/retimer parity mismatch status, and downstream/upstream transmit preset nibbles for lanes 0-15.
- Lane margining control/status pairs for lanes 0-15 expose receiver number, margin type, usage model, and payload fields.
- CCIX and ESM fields expose CCIX capability list/header fields, ESM data-rate/calibration/enable controls, 20 GT/s and 25 GT/s lane equalization presets, and optimized TLP format capability/enable bits.

Visible `BIFPLR3_0` APIs cover PCIe bridge configuration and extended capabilities:

- Base PCI configuration fields include IDs, command/status bits, class/header/BIST bytes, bus numbers, I/O and memory windows, ROM base, interrupt line/pin, bridge control, vendor capability, power-management capability/status-control, and PCIe capability registers.
- PCIe device/link/root fields include maximum payload/read-request sizes, error reporting enables, link speed/width/ASPM/link training indicators, slot/root control/status, completion timeout, ARI/atomic/LTR/OBFF/ten-bit tag features, and link status/equalization indicators.
- MSI, SSID, MSI-map, vendor-specific, Virtual Channel, device serial number, AER, Secondary PCIe, ACS, Multicast, L1 PM Substates, DPC, Root Port PIO, and ESM capability fields provide masks for feature discovery, control, status, error logs, severity/mask programming, and capability-chain traversal.
- AER and Root Port PIO groups repeat the same error categories across status, mask, severity, sys-error, and exception registers, such as DLP, completion timeout, unsupported request, ACS violation, blocked TLP, and configuration/I/O/memory UR/CA/CTO cases.

Consumers combine these field macros with register address macros from `nbio_7_2_0_offset.h`, such as `regBIFPLR2_0_PCIE_ESM_CAP_5` and `regBIFPLR3_0_PCIE_ESM_CAP_3`, plus AMDGPU register-access helpers outside this header.

## Control Flow

There is no runtime control flow in this chunk. The order is generated register-database order:

1. Finish the mask portion of `BIFPLR2_0_PCIE_ESM_CAP_5`.
2. Emit later `BIFPLR2_0` ESM, DLF, 16 GT/s, margining, CCIX, 20 GT/s, and 25 GT/s field macros.
3. Transition to the `nbio_pcie0_bifplr3_cfgdecp` address block.
4. Emit `BIFPLR3_0` conventional PCI configuration field macros.
5. Emit `BIFPLR3_0` PCIe base/extended capability field macros through the beginning of `PCIE_ESM_CAP_3`.

Runtime behavior is entirely in driver code that includes this header and performs MMIO/config-space reads or writes. This slice only provides bit offsets and masks.

## State And Invariants

The state represented here is hardware register layout, not mutable C state. Important invariants visible in this chunk:

- Each complete field normally has a coherent `__SHIFT` value and positioned `_MASK` value. Single-bit fields use one-bit masks; multi-bit nibbles, bytes, halfwords, and full 32-bit payloads use masks such as `0x0FL`, `0xFFL`, `0xFFFFL`, and `0xFFFFFFFFL`.
- Capability-list headers consistently expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields for enhanced capabilities, or `CAP_ID` and `NEXT_PTR` for conventional capabilities.
- Lane-repeated registers use mechanically repeated field layouts across lanes 0-15. For example, equalization preset fields and margining control/status fields retain the same shift/mask placement while changing the lane number in the macro name.
- Status, mask, severity, control, and log registers are separated by macro names only. The header does not encode read-only, write-one-to-clear, or side-effect semantics.
- Reserved fields are represented as named `RESERVED` masks in some registers. Code using these masks still needs hardware documentation or established helper behavior to know whether writes should preserve those bits.
- `BIFPLR2_0` and `BIFPLR3_0` are separate generated register namespaces. Their field macros are untyped integers, so the compiler cannot prevent mixing a field from one namespace with an address from another.
- The first and last visible register groups are split across chunk boundaries, so this chunk alone cannot validate complete shift/mask coverage for `BIFPLR2_0_PCIE_ESM_CAP_5` or `BIFPLR3_0_PCIE_ESM_CAP_3`.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`; it provides the `regBIFPLR2_0_*`, `regBIFPLR3_0_*`, and `_BASE_IDX` address macros that make these field masks usable.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes both `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h`.
- Display resource files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` include the matching NBIO 7.2.0 offset header, although direct use of this exact shift/mask slice was not visible in the local text search.
- Sibling generated headers such as `nbio_7_7_0_sh_mask.h`, `nbio_7_7_0_offset.h`, `nbio_7_0_sh_mask.h`, and `nbio_7_0_default.h` provide version/default comparisons, but this file is the authoritative NBIO 7.2.0 shift/mask source.
- AMDGPU register helper macros and PCIe/NBIO driver logic outside this generated header determine actual read/modify/write sequencing, locking, polling, and error handling.

## Risks

- The chunk starts at line 78258 in the middle of `BIFPLR2_0_PCIE_ESM_CAP_5`; the register comment, all shifts, and the first two masks are outside the requested range.
- The chunk ends at line 80691 in the middle of `BIFPLR3_0_PCIE_ESM_CAP_3`; later shifts and all masks for that register are outside the requested range.
- A wrong mask or shift compiles cleanly but can silently corrupt neighboring PCIe control, error, routing, lane-training, DPC, AER, ACS, MSI, or ESM bits.
- Many fields have PCIe side effects that are not expressed here, especially error status bits, interrupt enables, DPC controls, link training/equalization controls, power-management controls, and Root Port PIO error registers.
- Repeated per-lane and repeated error-category definitions are easy to misuse through copy/paste mistakes, such as applying lane 0 fields to another lane register or mixing status/mask/severity field names.
- Generated spelling and naming are part of the API. Tokens such as `SURPDN`, `XMIT`, `CMPLT`, `UNSUPP`, and `TLP` should not be manually normalized unless generated headers and consumers are updated together.
- Because the constants are untyped preprocessor macros, there is no compile-time protection against combining `BIFPLR2_0` fields with `BIFPLR3_0` offsets, using a capability-list field against a payload register, or writing status-only fields.
- Manual edits to this generated file can diverge from the matching offset/default headers and may be overwritten by future hardware-header regeneration.

## Unresolved Cross-Chunk References

- The start of `BIFPLR2_0_PCIE_ESM_CAP_5` is before line 78258, including its comment, all `ESM_19P0G` through `ESM_21P9G` shift macros, and the `ESM_19P0G`/`ESM_19P1G` masks.
- Earlier `BIFPLR2_0_PCIE_ESM_CAP_1` through `BIFPLR2_0_PCIE_ESM_CAP_4` definitions are outside this chunk and provide the lower ESM data-rate bitmap sequence.
- The `BIFPLR2_0` address block begins before this range; the corresponding address-block comment and earlier PCIe root-port register groups are not visible here.
- The remainder of `BIFPLR3_0_PCIE_ESM_CAP_3` continues after line 80691, including `ESM_15P7G`, `ESM_15P8G`, `ESM_15P9G`, and all masks for `ESM_14P0G` through `ESM_15P9G`.
- Later `BIFPLR3_0_PCIE_ESM_CAP_4` and subsequent ESM/DLF/16 GT/s/margining/CCIX-style definitions for `BIFPLR3_0` are outside this chunk.
- Register address definitions, base-index values, and any reset/default values are not defined in this slice; they must be resolved from matching offset/default generated headers.
- Semantic meanings of ESM data-rate bits, PCIe capability encodings, margin payloads, equalization presets, DPC trigger reasons, AER clear semantics, and Root Port PIO error handling come from PCIe specifications, AMD hardware documentation, and driver call sites outside this header.


### chunk_351d55f00dcc_0034 lines 80692-83126

# Chunk Research: chunk_351d55f00dcc_0034

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 80692-83126

## Scope

This chunk is part of a generated AMD NBIO 7.2.0 register shift/mask header. It contains only C preprocessor constants, not executable code. The exposed API is a large set of `#define` symbols with the naming form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these macros with MMIO/config-space register values to extract, compose, or test PCIe/NBIO bitfields.

The chunk starts in the middle of `BIFPLR3_0_PCIE_ESM_CAP_3` and ends in the middle of `BIFPLR4_0_PCIE_ESM_CAP_1`.

## API Surface

### BIFPLR3_0 ESM, Data Link, 16GT, Margining, and CCIX

Lines 80692-81631 continue the `BIFPLR3_0` register block:

- `BIFPLR3_0_PCIE_ESM_CAP_3` through `BIFPLR3_0_PCIE_ESM_CAP_7` define Equalization Shift Mode data-rate support bits. The visible range covers partial `CAP_3` fields for 14.0G-15.9G, then complete `CAP_4` 16.0G-18.9G, `CAP_5` 19.0G-21.9G, `CAP_6` 22.0G-24.9G, and `CAP_7` 25.0G-28.0G. Each rate has a one-bit shift and corresponding one-bit mask.
- `BIFPLR3_0_PCIE_DLF_ENH_CAP_LIST`, `BIFPLR3_0_DATA_LINK_FEATURE_CAP`, and `BIFPLR3_0_DATA_LINK_FEATURE_STATUS` define the Data Link Feature extended capability header and scaled-flow-control support/status fields.
- `BIFPLR3_0_PCIE_PHY_16GT_ENH_CAP_LIST`, `BIFPLR3_0_LINK_CAP_16GT`, `BIFPLR3_0_LINK_CNTL_16GT`, `BIFPLR3_0_LINK_STATUS_16GT`, local/RTM parity mismatch status, and `BIFPLR3_0_LANE_0_EQUALIZATION_CNTL_16GT` through `LANE_15` expose PCIe 16GT equalization capabilities and per-lane downstream/upstream TX preset fields.
- `BIFPLR3_0_PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, `MARGINING_PORT_STATUS`, and `LANE_0_MARGINING_LANE_CNTL/STATUS` through `LANE_15` expose PCIe lane margining controls and status fields. Each lane has receiver number, margin type, usage model, and payload fields, mirrored between control and status.
- `BIFPLR3_0_PCIE_CCIX_CAP_LIST`, headers, capability, required/optional ESM capability, ESM status/control, and `ESM_LANE_0_EQUALIZATION_CNTL_20GT/25GT` through `LANE_15` expose CCIX ESM operation. Important control fields include ESM data rates, perform calibration, enable, phase timeout selection, link reach target, retimer presence, and quick equalization timeout selection.
- `BIFPLR3_0_PCIE_CCIX_TRANS_CAP` and `BIFPLR3_0_PCIE_CCIX_TRANS_CNTL` end the visible `BIFPLR3_0` portion with transition capability/control reserved fields.

### BIFPLR4_0 PCI Bridge and PCIe Capability Space

Lines 81632-83126 start a new address block, `nbio_pcie0_bifplr4_cfgdecp`, and define `BIFPLR4_0` config-space masks:

- Basic PCI/bridge header registers: vendor/device IDs, command/status, class/revision, cache/latency/header/BIST, bus numbering, I/O and memory windows, prefetchable windows, bridge interrupt/control, vendor capability, adapter ID, and power management capability/status.
- PCIe standard capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP/CNTL/STATUS`, `LINK_CAP/CNTL/STATUS`, `SLOT_CAP/CNTL/STATUS`, `ROOT_CNTL/CAP/STATUS`, plus version 2 device/link/slot capability and control/status macros.
- MSI and SSID capability registers: MSI capability list/control, message address/data fields, subsystem ID capability, and MSI map capability/control.
- PCIe vendor-specific and virtual-channel extended capabilities: capability headers, vendor-specific payload words, port VC capabilities/control/status, and VC0/VC1 resource capability/control/status fields.
- Device serial number and Advanced Error Reporting: device serial number DW1/DW2, AER capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability control, TLP header logs, root error command/status, error source IDs, and TLP prefix logs.
- Secondary PCIe extended capability: link control 3, lane error status, and per-lane `PCIE_LANE_0_EQUALIZATION_CNTL` through `LANE_15` for downstream/upstream TX preset and RX preset hint fields.
- ACS, multicast, L1 PM substates, and DPC/RP PIO: ACS capability/control, multicast address/receive/block/overlay fields, L1 PM substate capability/control/timing fields, DPC capability/control/status/error source, RP PIO status/mask/severity/system-error/exception fields, and RP PIO header/prefix logs.
- `BIFPLR4_0_PCIE_ESM_CAP_LIST`, ESM headers, ESM status/control, and the beginning of `BIFPLR4_0_PCIE_ESM_CAP_1`, defining ESM support bits for 8.0G-10.8G within this chunk.

## Control Flow and State

There is no function-level control flow in this range. Runtime behavior is indirect: driver code includes this header, reads or writes NBIO/PCIe config registers, then uses these shift/mask constants to manipulate bitfields.

The represented hardware state includes:

- Supported PCIe/ESM link data rates and equalization presets.
- Link training, link width/speed, data-link feature state, parity mismatch state, and lane error status.
- Lane margining request/status payloads for lanes 0-15.
- CCIX ESM calibration, enablement, selected data rates, retimer/link-reach details, and per-lane 20GT/25GT equalization.
- Bridge configuration windows, PCI command/status bits, PM/PME state, MSI routing fields, VC resources, AER/DPC error state, ACS policy bits, multicast routing, and L1 substate timing/control.

## Dependencies

The macros depend on the hardware register layout for NBIO 7.2.0 and on adjacent generated headers that provide register addresses or higher-level accessor helpers. This file provides only bit positions and masks; it does not define the register offsets, read/write functions, or semantic enums for encoded fields.

Likely consumers are AMDGPU NBIO/PCIe code paths that combine these constants with register-offset headers and Linux DRM/PCI helpers. Fields with PCIe-standard names correspond to PCI/PCIe config-space capability structures, while `BIFPLR*` prefixes bind them to AMD's generated ASIC register namespace.

## Risks and Notes

- The chunk is mechanically generated and highly repetitive. The main maintenance risk is off-by-one or copied-mask drift in generated definitions, especially in lane-indexed groups and ESM data-rate ladders.
- Some identifiers intentionally look redundant, such as `..._ERR_MASK__..._MASK_MASK`, because the register is itself an error mask register and the suffix denotes the bit mask macro. Renaming or hand-normalizing would break consumers.
- `L`-suffixed constants are used for 16-bit and 32-bit masks, including full-width `0xFFFFFFFFL`. Consumers must use suitably wide unsigned types when shifting or combining them.
- Many fields are encoded multi-bit values, not booleans, even though they share the same `_MASK` pattern. Examples include link width/speed, timeout selections, payload values, bus/window ranges, ESM data rates, L1 timing values, and AER first-error pointers.
- Reserved fields are still exposed as masks. Treating reserved masks as writable policy fields may violate hardware expectations.

## Unresolved Cross-Chunk References

- The first visible lines belong to `BIFPLR3_0_PCIE_ESM_CAP_3`; the initial `ESM_14P0G` through `ESM_14P4G` shift definitions and the register comment are in the previous chunk.
- The complete `BIFPLR3_0_PCIE_ESM_CAP_1` and `CAP_2` sequence is outside this chunk, so the full ESM rate ladder for `BIFPLR3_0` requires prior chunks.
- This chunk starts `BIFPLR4_0` at `// addressBlock: nbio_pcie0_bifplr4_cfgdecp`; the corresponding register-address definitions and any `BIFPLR3_0` address block opening are outside this line range.
- The chunk ends inside `BIFPLR4_0_PCIE_ESM_CAP_1`; later `ESM_10P9G` and mask definitions, plus subsequent `BIFPLR4_0` ESM capability registers, continue in the next chunk.
- No local usage sites are visible here. Any semantics around write-one-to-clear error status bits, read-only capability fields, or hardware sequencing for DPC/ESM/margining must be resolved from driver code and hardware documentation outside this chunk.


### chunk_34f52d9f0cfc_0035 lines 83127-85550

# Chunk Research: chunk_34f52d9f0cfc_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 83127-85550

## Scope

This chunk is a generated AMDGPU NBIO 7.2.0 register bitfield mask/shift header slice. It contains only C preprocessor `#define` constants and register-section comments. There are no functions, structs, enums, runtime branches, local includes, or executable statements in this range.

The chunk starts in the middle of `BIFPLR4_0_PCIE_ESM_CAP_1`, continues through late `BIFPLR4_0` PCIe extended-speed, data-link, margining, CCIX, and ESM lane-equalization fields, then switches at line 84183 into `// addressBlock: nbio_pcie0_bifplr5_cfgdecp`. From there it defines the beginning and most of the PCIe configuration decode bitfields for `BIFPLR5_0`, ending inside `BIFPLR5_0_PCIE_RP_PIO_SEVERITY`.

## APIs And Exports

The exported API is a large set of preprocessor macros named with the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions.
- `<REGISTER>__<FIELD>_MASK` for masks already aligned to the field position.

This line range contributes 2165 `#define` macros across 257 commented register sections.

Major `BIFPLR4_0` groups visible here:

- `BIFPLR4_0_PCIE_ESM_CAP_1` tail and `BIFPLR4_0_PCIE_ESM_CAP_2` through `BIFPLR4_0_PCIE_ESM_CAP_7`, exposing supported ESM data-rate bitfields. The visible range covers 10.3G through 32.0G in 0.1G increments, split into 32-bit capability words.
- Data Link Feature capability/status groups: `BIFPLR4_0_PCIE_DLF_ENH_CAP_LIST`, `BIFPLR4_0_DATA_LINK_FEATURE_CAP`, and `BIFPLR4_0_DATA_LINK_FEATURE_STATUS`.
- 16GT PHY capability/control/status fields: `BIFPLR4_0_PCIE_PHY_16GT_ENH_CAP_LIST`, `BIFPLR4_0_LINK_CAP_16GT`, `BIFPLR4_0_LINK_CNTL_16GT`, `BIFPLR4_0_LINK_STATUS_16GT`, local/RTM parity mismatch status registers, and per-lane 16GT equalization control for lanes 0-15.
- Margining capability, port status, and per-lane margining control/status for lanes 0-15.
- CCIX extended capability fields: cap-list/header fields, CCIX capability flags, required/optional ESM capabilities, ESM status/control, per-lane ESM equalization controls for 20GT and 25GT lanes 0-15, and CCIX transaction capability/control.

Major `BIFPLR5_0` groups visible here:

- Conventional PCI configuration-space fields: vendor/device IDs, command/status, revision/class codes, cache/latency/header/BIST, bus-number and base/limit windows, bridge controls, capability pointer, ROM base, and interrupt line/pin.
- Capability structures for vendor-specific data, power management, PCIe capability, MSI, SSID, MSI map, PCIe vendor-specific enhanced capability, virtual channels, device serial number, advanced error reporting, secondary PCIe capability, ACS, multicast, L1 PM sub-states, and DPC.
- PCIe device/link/slot/root control and status fields, including first- and second-generation capability/control/status groups.
- MSI message address/data masks and virtual-channel resource fields for VC0 and VC1.
- Advanced Error Reporting fields for uncorrectable/correctable status, masks, severities, AER capability/control, header log words, root error command/status, error source ID, and TLP prefix log words.
- Lane-level secondary PCIe controls and lane error/equalization fields for lanes 0-15.
- Access Control Services, multicast address/block/overlay registers, L1 PM sub-state capability/control, Downstream Port Containment capability/control/status, and Root Port PIO status/mask/severity fields.

Because these are macros, consumers use them by including this header; there is no object symbol linkage and no type checking beyond preprocessor substitution.

## Control Flow

There is no executable control flow. The compile-time structure is a flat ordered stream of generated definitions:

1. Finish `BIFPLR4_0_PCIE_ESM_CAP_1` by adding the last few shift macros and all masks for rates 8.0G-10.9G.
2. Emit additional ESM capability words for higher rates, each with sequential bit positions and matching single-bit masks.
3. Emit feature-specific `BIFPLR4_0` PCIe extended capability sections, including repeated lane sections for 16GT equalization, margining, CCIX 20GT equalization, and CCIX 25GT equalization.
4. Switch to the `BIFPLR5_0` address block and emit PCI/PCIe configuration-space bitfield definitions in capability-list order.
5. End the chunk in the middle of `BIFPLR5_0_PCIE_RP_PIO_SEVERITY`; its remaining masks continue after this chunk.

Ordering is not used by the C compiler, but it is semantically useful for generated-header review: the sections mirror hardware register/capability order, and repeated lane groups depend on consistent naming and bit layouts.

## State And Data Model

The represented state is hardware register layout metadata, not live software state. Each macro describes how to extract or place a hardware register field:

- `__SHIFT` values are small integer bit offsets, usually hexadecimal literals such as `0x0`, `0x10`, or lane-specific bit positions.
- `_MASK` values are field-width masks shifted into their register positions, with `L` suffixes on most 32-bit constants.
- Single-bit feature flags use one-hot masks. Multi-bit fields use contiguous masks such as `0x0000FFFFL`, `0x000F0000L`, `0xFFF00000L`, `0x03FF0000L`, or `0xE0000000L`.
- Repeated lane groups use the same field layout per lane. For example, 16GT lane equalization fields expose downstream/upstream component presets, and margining lane fields expose command, payload, result, sample count, error count, and software-ready fields.
- Repeated error groups use the same positions across status/mask/severity-style registers. Root Port PIO fields separate CFG, IO, and MEM completion classes at bit positions 0-2, 8-10, and 16-18.

The `BIFPLR4_0` portion models capability data for one PCIe link/root-port-like block. The `BIFPLR5_0` portion models a separate PCIe configuration decode address block, starting from standard PCI header fields and extending into PCIe enhanced capabilities.

## Dependencies

This chunk depends on the surrounding header for the include guard, file-level generation context, and adjacent macro continuity. It has no local `#include` dependencies.

External dependencies are implicit:

- Consumers must use the matching NBIO 7.2.0 register offset/name header to know which register address pairs with these masks and shifts.
- Driver code commonly combines these macros with AMDGPU register helpers such as field extraction/update macros, but those helpers are not defined in this chunk.
- Correct interpretation depends on PCI/PCIe, CCIX, ACS, MC, L1 PM sub-state, DPC, and AER register specifications. This chunk names fields but does not document behavioral semantics.

## Risks And Fragility

- The file is generated hardware metadata. Manual edits to a shift or mask can silently corrupt bitfield extraction/programming while still compiling.
- The chunk starts and ends mid-register-section: `BIFPLR4_0_PCIE_ESM_CAP_1` begins before line 83127, and `BIFPLR5_0_PCIE_RP_PIO_SEVERITY` continues after line 85550. A merge must preserve both halves to avoid incomplete section summaries.
- Repeated lane and capability-word blocks are vulnerable to one-off generator drift. A single mismatched lane index, shift, or mask may only affect one lane or one data-rate bit.
- Some fields use 16-bit-style masks such as `0xFFFFL`, while many others use full 32-bit masks. Consumers must not assume a uniform register width from the suffix alone.
- Register-section comments are nonsemantic to the compiler but important for generated-structure validation. Moving definitions across section comments can make audits misleading.
- Cross-generation similarity is high across `BIFPLR4_0` and `BIFPLR5_0` blocks; copy/paste comparisons can miss that these prefixes identify different hardware address blocks.

## Unresolved Cross-Chunk References

- Lines before 83127 define the start of `BIFPLR4_0_PCIE_ESM_CAP_1`, including shifts for 8.0G through 10.2G and nearby ESM header/status/control fields. Those are needed for a complete ESM capability summary.
- Lines after 85550 complete `BIFPLR5_0_PCIE_RP_PIO_SEVERITY` and likely continue with related Root Port PIO system-error/exception/logging fields. Those are needed to finish the DPC/RP PIO capability-family map.
- The header's include guard, license/banner, and generation provenance are outside this chunk.
- The corresponding offset header for `nbio_7_2_0` is needed to map these bitfields to register addresses; this chunk only provides masks and shifts.
- The final per-file merged report should reconcile this chunk with neighboring chunks so `BIFPLR4_0` and `BIFPLR5_0` are not treated as independent files or complete APIs based only on this slice.


### chunk_15a194a0dbe2_0036 lines 85551-87978

# Chunk Research: chunk_15a194a0dbe2_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 85551-87978

## Scope

This chunk is a data-only slice of the generated AMD NBIO 7.2.0 shift/mask header. It contains C preprocessor constants for bit shifts and masks used to access fields in PCIe/NBIO configuration registers. There are no functions, structs, enums, inline helpers, or executable statements in the requested range.

The range starts in the middle of `BIFPLR5_0_PCIE_RP_PIO_SEVERITY`, covers the remainder of the `BIFPLR5_0` PCIe root-port/register block through CCIX transport capability/control fields, then crosses into a new address block comment, `nbio_pcie0_bifplr6_cfgdecp`, at line 86734. From there it defines the beginning and most of the PCIe bridge/root-port style `BIFPLR6_0` field masks through the first five shift definitions of `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`.

The chunk has 2,163 visible `#define` lines: 1,056 with `BIFPLR5_0` prefixes and 1,107 with `BIFPLR6_0` prefixes. Its macro API follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, usually as an `L`-suffixed hex literal.

## APIs And Data Defined

The public API surface is the set of preprocessor constants consumed together with `nbio_7_2_0_offset.h` register-address macros. In this chunk, the visible `BIFPLR5_0` field groups include:

- Root-port PIO error severity, system error, exception, TLP header log, and TLP prefix log fields for config, I/O, and memory unsupported-request/completer-abort/completion-timeout status classes.
- PCIe ESM capability headers, status/control, and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, which expose per-speed ESM support bits from `ESM_8P0G` through `ESM_28P0G`.
- Data Link Feature and 16 GT PHY capability/control/status fields, including link equalization request/vector fields and parity mismatch status.
- Repeated per-lane equalization controls for lanes 0-15 at 16 GT, margining controls/status for lanes 0-15, CCIX capability/header/ESM fields, and ESM per-lane equalization controls for 20 GT and 25 GT.
- CCIX optimized TLP format support and enable bits in `BIFPLR5_0_PCIE_CCIX_TRANS_CAP` and `BIFPLR5_0_PCIE_CCIX_TRANS_CNTL`.

The `BIFPLR6_0` section begins a new PCIe configuration block and defines field masks for:

- Standard PCI configuration identity and command/status fields: vendor/device IDs, command, status, revision/class code, cache line, latency, header type, BIST, bus numbers, I/O and memory base/limit windows, ROM base, interrupt line/pin, and bridge controls.
- Capability-list blocks for vendor capability, power management, PCIe capability, MSI, SSID, MSI map, vendor-specific enhanced capability, virtual channel, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, and L1 PM substate capability.
- PCIe device/link/slot/root capability, control, and status registers, including PCIe 2.0 style `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2` fields.
- Advanced Error Reporting fields for uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header/TLP prefix logs, root error command/status, and error source IDs.
- Secondary PCIe link control, lane error status, lane 0-15 equalization controls, ACS capability/control, and multicast capability/control/address/receive/block/overlay fields.
- The first part of `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`, ending before that register's remaining shift and mask definitions.

## Control Flow

This chunk has no runtime control flow. It influences behavior only when included C code compiles these constants into register read/modify/write sequences.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both `nbio/nbio_7_2_0_offset.h` and this `nbio/nbio_7_2_0_sh_mask.h`.
2. Register-access macros such as `RREG32_SOC15`, `WREG32_SOC15`, or field-update helpers use `reg...` address macros from the offset header and `...__SHIFT`/`..._MASK` macros from this header.
3. The shift and mask constants are used to isolate, test, clear, or compose hardware register fields.

Any changed constant in this chunk can therefore redirect control indirectly by making later code interpret a hardware status bit incorrectly or program a capability/control bit in the wrong position.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe fields in stateful hardware registers.

State affected by consumers includes PCIe root-port PIO error reporting, ESM capability reporting and enablement, PCIe link equalization/margining state, CCIX/ESM capability and control state, PCI command/status behavior, bridge windows, power-management capability/control, MSI programming, virtual-channel resources, AER status/masks/severity, root error reporting, ACS controls, multicast controls, and L1 PM substate capabilities.

The mask/shift pairs are an invariant data contract. For a field value `v`, consumers generally clear with `~MASK`, shift with `SHIFT`, then combine with `MASK`. If the mask and shift disagree, compile-time code still builds, but the resulting MMIO access can corrupt adjacent fields or fail to observe the intended hardware state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes this header and the matching offset header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` defines the associated register addresses and base indexes, for example `regBIFPLR5_0_PCIE_ESM_CAP_*`, `regBIFPLR6_0_PCIE_UNCORR_ERR_STATUS`, and `regBIFPLR6_0_PCIE_L1_PM_SUB_CAP`.
- SOC15/NBIO register access macros and helper code outside this header combine offset macros with these field masks/shifts.
- Neighbor generated headers, including `nbio_7_0_*` and `nbio_7_7_0_*`, carry related register contracts for other NBIO versions; they can look similar but are not authoritative substitutes for this ASIC version.
- The PCIe specification semantics are visible through field names such as AER, ACS, MSI, VC, L1 PM substates, and bridge window controls, but the authoritative bit layout for this driver comes from the generated AMD register database reflected in this header.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. These constants should not be hand-normalized, renamed, or deduplicated; token-pasting and direct macro references depend on exact names.
- Boundary-local analysis is incomplete because this requested range begins and ends mid-register. `BIFPLR5_0_PCIE_RP_PIO_SEVERITY` starts before line 85551, and `BIFPLR6_0_PCIE_L1_PM_SUB_CAP` continues after line 87978.
- Repeated lane blocks must preserve lane numbers and speed suffixes. Copy/paste errors across lane 0-15, 16 GT/20 GT/25 GT, downstream/upstream, or transmit/receive preset fields would compile but describe the wrong hardware lane or speed.
- Error-status, mask, severity, system-error, and exception registers intentionally share many field names and bit positions. Automated duplicate detection must distinguish expected register-family repetition from accidental duplication.
- Width-sensitive fields such as PCIe command/status bits, bus numbers, BAR/window fields, AER logs, and multicast address masks use 16-bit or 32-bit masks. Changing literal width or suffixes could affect type promotion in macro expressions.
- Some fields are hardware status/log fields while others are controls. The header does not encode read-only, write-one-to-clear, sticky, or reserved-bit behavior; consumers must preserve those semantics when using the masks.

## Unresolved Cross-Chunk References

- Lines before 85551 contain the beginning of `BIFPLR5_0_PCIE_RP_PIO_SEVERITY`, including `CFG_UR_CPL__SHIFT` and `CFG_CA_CPL__SHIFT`.
- Lines after 87978 contain the rest of `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`, including restore-time/power-on shift fields and all masks, followed by `BIFPLR6_0_PCIE_L1_PM_SUB_CNTL`, `BIFPLR6_0_PCIE_L1_PM_SUB_CNTL2`, and later registers.
- The offset header resolves addresses and base indexes for these fields, but absolute MMIO behavior also depends on SOC15 base-address tables and the specific NBIO instance selected by consuming code.
- Runtime paths that actually read, write, or interpret these fields are outside this chunk. The visible header alone cannot identify which of these generated register fields are actively used by the driver versus reserved for completeness.


### chunk_0440d2796420_0037 lines 87979-90356

# Chunk Research: chunk_0440d2796420_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 87979-90356

## Scope

This chunk is a generated NBIO 7.2.0 shift/mask header slice for PCIe/NBIO register fields. It contains only C preprocessor constants: paired `__SHIFT` and `_MASK` macros grouped under register-name comments. There are no functions, structs, enums, executable statements, or include-guard transitions in this range.

The range starts inside `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`, after the first L1 PM sub-capability support bits, and ends inside `BIFP0_PCIE_LINK_MANAGEMENT_STATUS`, before that register's remaining status masks. It contains 2,167 `#define` directives and 209 visible register comments, plus the partial starting register group.

## APIs And Data Defined

- The public API surface is the generated macro namespace `BIFPLR6_0_*__<FIELD>__SHIFT`, `BIFPLR6_0_*__<FIELD>_MASK`, `BIFP0_*__<FIELD>__SHIFT`, and `BIFP0_*__<FIELD>_MASK`.
- These macros provide bit positions and masks for NBIO/PCIe registers whose addresses are defined separately in `nbio_7_2_0_offset.h`, for example `regBIFPLR6_0_PCIE_DPC_CNTL`, `regBIFPLR6_0_MARGINING_PORT_CAP`, and `regBIFP0_PCIE_LC_CNTL7`.
- Most masks are 32-bit-looking hexadecimal constants with an `L` suffix. Some capability/status registers use 16-bit masks such as `0xFFFFL`, while link-control and port registers commonly use full 32-bit fields.
- The chunk exposes only layout constants. It does not encode reset values, access permissions, legal field enumerations, timing requirements, or required programming order.

Major visible register families:

- PCIe L1 PM substate tail and controls: `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`, `BIFPLR6_0_PCIE_L1_PM_SUB_CNTL`, and `BIFPLR6_0_PCIE_L1_PM_SUB_CNTL2` fields for L1.1/L1.2 support, ASPM/PM enables, common-mode restore time, LTR L1.2 threshold, and T_POWER_ON values.
- Downstream Port Containment and Root Port PIO error reporting: DPC enhanced capability header, DPC capability/control/status/source-ID, RP PIO status/mask/severity/system-error/exception bits, header logs, and prefix logs.
- PCIe ESM and data link feature capabilities: ESM capability list/header/status/control/capability registers, data-link feature capability/status registers, and CCIX/ESM-related capability/status/control later in the chunk.
- 16 GT/s PHY capability and equalization: 16 GT capability/control/status, parity mismatch status, and lane 0 through lane 15 equalization-control fields.
- Lane margining: margining capability/status and lane 0 through lane 15 margining control/status fields for software margining commands, payloads, timing, voltage, sampling, error counters, and status flags.
- CCIX and high-speed ESM fields: CCIX capability headers, ESM required/optional capability/status/control, ESM lane 0 through lane 15 equalization controls for 20 GT/s and 25 GT/s, and CCIX transition capability/control.
- `nbio_pcie0_bifp0_pciedir_p` address block: BIFP0 PCIe port, transmit path, flow-control credits, CCIX port/stacked range/status, receive path, error injection, captured LTR, private AER trigger/mask, link-control state machines, CDR/lane controls, equalization coefficient controls, and link-management status.

## Control Flow

There is no runtime control flow in this chunk. The consuming flow is compile-time macro expansion:

1. NBIO 7.2.0 code includes the generated offset header and this shift/mask header.
2. Register access helpers select an address macro such as `regBIFP0_PCIE_LC_SPEED_CNTL` or `regBIFPLR6_0_PCIE_DPC_STATUS`.
3. Field helpers combine that address with this chunk's `__SHIFT` and `_MASK` macros to pack values, isolate read fields, or perform read-modify-write updates.
4. The resulting MMIO/SMN operation programs or observes PCIe capability, link training, power management, error containment, margining, flow-control, and link-management state.

Wrong constants here change behavior indirectly. A bad shift writes a value into the wrong bit position, a bad mask can clear or preserve the wrong bits, and a wrong register/field prefix can break token-pasted accessors or silently target the wrong NBIO/PCIe field if a similar macro exists.

## State And Data Effects

- This header does not mutate software state by itself.
- The constants describe mutable hardware state for PCIe link power management, DPC/error handling, RP PIO error logging, ESM, data-link features, PHY equalization, margining, CCIX transition support, TX/RX datapath controls, flow-control credits, link training, and link-management status.
- Capability/status groups such as `*_CAP`, `*_STATUS`, `*_HDR_LOG*`, `*_PREFIX_LOG*`, `*_PARITY_MISMATCH_STATUS*`, `*_CREDITS_STATUS`, and `*_LC_STATE*` are likely read/observe paths, although write-clear or sticky behavior is not represented here.
- Control groups such as `*_CNTL`, `*_CTRL`, `*_LINK_CNTL_16GT`, `*_MARGINING_LANE_CNTL`, `*_TX_CNTL`, `*_RX_CNTL`, `*_ERROR_INJECT_*`, and `*_LC_*_CNTL*` are likely write/update paths that can affect live link behavior.
- Repeated lane groups encode per-lane state for lanes 0-15. The macros do not enforce that software applies consistent policy across active lanes or respects negotiated link width.
- Many fields gate sensitive behaviors such as DPC software trigger, poisoned-TLP blocking, interrupt enablement, margining commands, CCIX/ESM control, error injection, replay/ack timing, TX/RX flow-control credits, link speed/width change, CDR settings, equalization coefficients, SRIS handling, and link power state transitions.

## Dependencies

- Direct include sites found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`, which includes both `nbio/nbio_7_2_0_offset.h` and this `nbio/nbio_7_2_0_sh_mask.h`.
- Display resource files `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` include the paired `nbio_7_2_0_offset.h`; their use of shift/mask constants may be indirect or limited to register address tables.
- The required paired address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`.
- Related generated NBIO variants such as `nbio_7_0_sh_mask.h` and `nbio_7_0_offset.h` define similar register families with some field-name differences, so cross-ASIC copying must be checked against the exact NBIO revision.
- Runtime semantics depend on AMDGPU/NBIO register helpers, MMIO/SMN accessors, and hardware programming sequences outside this generated header.
- Semantic validation depends on the hardware register database or generator that produced this file. The chunk alone is insufficient to prove access type, reset value, reserved-bit policy, or legal value ranges.

## Risks And Invariants

- Numeric fidelity is the core invariant. These generated constants are hardware ABI data, so a one-bit shift or mask error can silently corrupt PCIe/NBIO programming.
- Every field should normally have a matching `__SHIFT` and `_MASK` macro with identical register and field prefixes. This chunk intentionally has incomplete pairs at both boundaries because it starts and ends inside register groups.
- Prefixes encode topology and register blocks. Confusing `BIFPLR6_0` with `BIFP0`, or confusing lane-indexed groups such as `LANE_0_*` through `LANE_15_*`, can compile but program the wrong port/lane/block.
- Reserved and capability-header fields should not be repurposed by consumers. Some registers expose generic PCIe capability-list fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR`; those must match PCIe extended capability layout expectations.
- Error and containment controls are risk-sensitive. DPC enable/status/source-ID fields, RP PIO masks/severity/syserror/exception fields, AER private masks/triggers, and error injection registers can affect fault isolation and interrupt behavior.
- Link bring-up and signal-integrity fields are risk-sensitive. LC speed/width/training controls, equalization, CDR, SRIS, coefficient forcing, lane margining, TX/RX controls, and flow-control credit fields can affect link stability or hang link training if programmed out of sequence.
- Status and control fields share the same macro style. Callers must know from external documentation whether a bit is read-only, write-one-to-clear, sticky, self-clearing, or ordinary read/write.
- The file is generated and very large. Manual edits are brittle and may diverge from the paired offset/default headers, sibling NBIO revisions, or silicon documentation.

## Unresolved Cross-Chunk References

- Lines before 87979 contain the start of `BIFPLR6_0_PCIE_L1_PM_SUB_CAP`, including the register comment and the support-bit shift macros for `PCI_PM_L1_2_SUPPORTED`, `PCI_PM_L1_1_SUPPORTED`, `ASPM_L1_2_SUPPORTED`, `ASPM_L1_1_SUPPORTED`, and `L1_PM_SUB_SUPPORTED`.
- Lines after 90356 contain the remaining `BIFP0_PCIE_LINK_MANAGEMENT_STATUS` masks for `POWER_DOWN_COMMAND_COMPLETE`, `BANDWIDTH_UPDATE`, `LINK_POWER_STATE_CHANGE`, `BW_REQUIREMENT_HINT`, `EQUALIZATION_REQUEST`, `LINK_PARTNER_ESM_REQUEST`, `LOW_SPEED_REQD_IMMEDIATE`, and `ESTABLISH_ESM_PLL_SETTINGS`, followed by `BIFP0_PCIE_LINK_MANAGEMENT_MASK`.
- Offset/address definitions, base indices, and default reset values are outside this chunk, primarily in `nbio_7_2_0_offset.h` and related generated default headers.
- Runtime programming sequences for L1 substates, DPC, RP PIO error handling, ESM/CCIX, 16 GT equalization, margining, TX/RX credit programming, link training, SRIS, and link-management events are implemented outside this generated header.
- Access permissions, sticky/write-clear behavior, legal enumerations, reset values, and reserved-bit requirements are not visible in this chunk.


### chunk_0ad252b4f7a4_0038 lines 90357-92703

# Chunk Research: chunk_0ad252b4f7a4_0038

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 90357-92703

## Scope

This chunk is a generated-style C preprocessor register field map for AMD NBIO 7.2.0 PCIe/BIF port registers. It contains only `#define` constants and register-block comments; there are no C functions, structs, enums, storage definitions, or executable statements.

The range starts in the middle of the `BIFP0_PCIE_LINK_MANAGEMENT_STATUS` mask group, then completes additional `BIFP0` link-management and link-controller definitions. It then covers a large contiguous `addressBlock: nbio_pcie0_bifp1_pciedir_p` block for `BIFP1`, and ends inside the early `BIFP2` receive-credit definitions.

## APIs And Exposed Constants

The public interface exposed by this chunk is a set of macro constants named with the pattern:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Consumers use the `SHIFT` value to position field values and the `MASK` value to isolate or update that field inside the corresponding MMIO register. The register address constants are not visible in this chunk; this file supplies field-level bit layout only.

Major groups visible in this chunk:

- `BIFP0_PCIE_LINK_MANAGEMENT_STATUS`, `BIFP0_PCIE_LINK_MANAGEMENT_MASK`, and `BIFP0_PCIE_LINK_MANAGEMENT_CNTL`: link speed, width, power-state, bandwidth, equalization, ESM request, and PLL-setting event bits for port 0.
- `BIFP0_PCIEP_STRAP_*`, `BIFP0_PCIE_LC_L1_PM_SUBSTATE*`, `BIFP0_PCIE_LC_CNTL8` through `CNTL12`, and `BIFP0_PCIE_LC_SAVE_RESTORE_*`: port 0 straps, L1 substate timing, link-controller tuning, equalization, clock gating, PHY/recovery behavior, and save/restore fields.
- Full `BIFP1_PCIEP_*`, `BIFP1_PCIE_TX_*`, `BIFP1_PCIE_RX_*`, `BIFP1_PCIE_FC_*`, `BIFP1_PCIE_CCIX_*`, `BIFP1_PCIE_ERR_*`, and `BIFP1_PCIE_LC_*` field sets for the `nbio_pcie0_bifp1_pciedir_p` address block.
- Initial `BIFP2_PCIEP_*`, `BIFP2_PCIE_TX_*`, `BIFP2_PCIE_FC_*`, `BIFP2_PCIE_ERR_CNTL`, `BIFP2_PCIE_RX_CNTL`, `BIFP2_PCIE_RX_EXPECTED_SEQNUM`, `BIFP2_PCIE_RX_VENDOR_SPECIFIC`, `BIFP2_PCIE_RX_CNTL3`, and the start of RX credit allocation fields for port 2.

Notable field categories:

- Link management status/mask/control: speed and width update events, failed negotiation, bandwidth hints, link power-state changes, equalization requests, ESM requests, and low-speed immediate requests.
- Link-controller state: `LC_STATE*`, training control, link width control, speed control, BW change control, CDR, lane corruption, L0/L1/L23 behavior, recovery, SRIS/SRNS, PLL/rate change, and RX standby handling.
- Equalization and coefficient control: forced 8GT and 16GT coefficients, best EQ settings, preset controls, FS/LF partner settings, and EQ request-phase overrides.
- Transaction/data-link control: TX requester IDs, sequence/replay counters, ACK latency, NOP DLLP, skid control, advertised/init/status credits, FCU thresholds, and RX expected sequence number.
- Flow control: posted, non-posted, completion, and VC1 credit fields for both advertised/init/status style registers and received credit allocation.
- Error handling and injection: error reporting disable bits, ECRC/LCRC generation/drop controls, AER private masks/triggers, physical-layer and transaction-layer error injection fields, NAK counters, and PCIe RX ignore controls for multiple malformed or unsupported request classes.
- PCIe feature straps and capabilities: lane reversal, E2E prefix, extended format, OBFF, LTR, CCIX enable/format support, L1 PM substates, BCH ECC, hot-plug general interrupt bits, and HCNT descriptors.
- CCIX-specific controls: request attribute memory type, CCIX traffic class, non-secure message request, source/target IDs, optional header receive enable, QoS, stacked base/limit, and misc unsupported-request status.

## Control Flow

There is no executable control flow in this chunk. The apparent ordering is declarative and generated:

1. Field definitions are grouped under `//<REGISTER>` comments.
2. Each register group generally lists all `__SHIFT` definitions first.
3. The same fields are then listed as `_MASK` definitions.
4. The file proceeds sequentially through BIF port register blocks, with an explicit transition comment to `nbio_pcie0_bifp1_pciedir_p` at line 90822 and to `nbio_pcie0_bifp2_pciedir_p` at line 92359.

Runtime control flow is created only by downstream driver code that includes this header and uses the constants in read/modify/write operations.

## State And Data Model

This chunk models hardware register state, not software-owned state. Each macro describes a fixed bit location or bit range in a 32-bit register value:

- Single-bit fields use one-bit masks such as `0x00000001L`, `0x00000002L`, or high-bit masks such as `0x80000000L`.
- Multi-bit fields define packed values, for example thresholds, counters, timing selectors, lane width encodings, link speed encodings, EQ coefficients, credit counts, and IDs.
- Repeated port prefixes (`BIFP0`, `BIFP1`, `BIFP2`) indicate parallel hardware instances with largely mirrored register layouts.

The constants are compile-time values. They do not allocate memory, mutate state, or enforce read/write permissions. Any semantic distinction between read-only status, write-one-clear bits, strap-derived configuration, and writable control fields must come from the hardware specification or caller logic outside this chunk.

## Dependencies

Direct dependencies visible in the chunk are minimal:

- The C preprocessor must parse `#define` constants with `L`-suffixed integer literals.
- Consumers must include this header from driver code that knows the corresponding register addresses and accessors.
- The naming scheme depends on other generated ASIC register headers in the same AMDGPU NBIO register family. This chunk does not define base addresses, register offsets, access macros, or helper functions.

Likely downstream dependencies, inferred from the macro names:

- AMDGPU/NBIO PCIe setup, link training, ASPM/L1 substate management, bandwidth management, error handling, and debug/diagnostic paths.
- Register accessor helpers that combine `*_MASK` and `*__SHIFT` values to read or update MMIO fields.
- Port-specific code that chooses the correct `BIFP0`, `BIFP1`, or `BIFP2` macro family for the active PCIe block.

## Risks And Edge Cases

- Boundary truncation: the chunk begins after the start of `BIFP0_PCIE_LINK_MANAGEMENT_STATUS`; earlier shift definitions and earlier mask fields for that register are outside this range. It also ends before `BIFP2_PCIE_RX_CREDITS_ALLOCATED_NP` can be followed by later RX credit and downstream BIFP2 definitions.
- Generated duplication: `BIFP1` and `BIFP2` repeat many names and layouts from other ports. Manual edits or partial regeneration could create subtle inconsistencies between port instances.
- Similar suffixes: names such as `..._MASK__SHIFT` and `..._MASK_MASK` are valid generated fields for a register named `*_MASK`, but they are easy for humans and scripts to misread.
- Hardware-side semantics are not encoded. A field named `ERR_REPORTING_DIS`, `RX_IGNORE_*`, `ERROR_INJECT_*`, `LC_RESET_LINK`, or `LC_GO_TO_RECOVERY` may have significant side effects if written by caller code.
- Some fields expose test, override, or error injection paths. Misuse by downstream code can intentionally create malformed TLP/DLLP/physical-layer conditions or suppress normal error handling.
- Bitfield widths must be respected by callers. Values larger than the field width will spill unless masked before shifting.
- The `L` suffix assumes C integer sizing rules appropriate for the target build. These are conventional for this header family, but callers should avoid sign-sensitive arithmetic around masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- The beginning of `BIFP0_PCIE_LINK_MANAGEMENT_STATUS` is outside this range, so the full field list for that register must be resolved from the previous chunk.
- Register offset/address definitions for all `BIFP*` registers are outside this chunk, likely in companion NBIO 7.2.0 register headers.
- The continuation of `BIFP2_PCIE_RX_CREDITS_ALLOCATED_NP` and any following BIFP2 register groups are outside this range and must be resolved from the next chunk.
- Semantic meanings of encoded values, such as link speed encodings, power-state encodings, equalization presets, SRIS modes, and threshold units, are not available here.
- Actual users of these macros are not visible in this chunk; mapping call sites requires searching AMDGPU driver code that includes this header.


### chunk_0fab97d59852_0039 lines 92704-95025

# Chunk Research: chunk_0fab97d59852_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 92704-95025

## Scope

This chunk is a generated-style slice of the NBIO 7.2.0 shift/mask header. It defines C preprocessor constants for PCIe/NBIO BIF port field layouts; there are no functions, structs, enums, storage objects, executable statements, or preprocessor conditionals in this range.

The range contains 2,186 `#define` lines: 1,097 `__SHIFT` constants and 1,089 `_MASK` constants. The symbols are grouped by 133 visible `BIF*` register comments plus one visible address-block marker. The chunk covers the tail of the `BIFP2` PCIe port field set, then starts the `nbio_pcie0_bifp3_pciedir_p` address block and continues through the first part of the `BIFP3` PCIe port field set. It starts at `BIFP2_PCIE_RX_CREDITS_ALLOCATED_CPL` and ends inside `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`.

## APIs And Data Defined

This header exports register field layout macros consumed by AMDGPU/NBIO PCIe code:

- `BIFP[23]_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a 32-bit register.
- `BIFP[23]_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major visible `BIFP2` register families:

- Completion RX credit allocation for `BIFP2_PCIE_RX_CREDITS_ALLOCATED_CPL`, with data/header credit fields.
- PCIe physical-layer and transaction-layer error injection controls, including lane/framing/SKP/LFSR/deskew/8b10b/sync-header faults and flow-control, replay, DLLP, TLP, ECRC, malformed TLP, unexpected completion, completer-abort, and timeout injection fields.
- NAK and LTR observation fields, including received/generated NAK counters and captured snoop/non-snoop LTR threshold value/scale/requester fields.
- AER private surprise-down mask/trigger fields.
- Link controller configuration and status fields: `LC_CNTL`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_N_FTS_CNTL`, `LC_SPEED_CNTL`, `LC_STATE0` through `LC_STATE5`, `LC_CNTL2` through `LC_CNTL12`, link-management status/mask/control registers, CDR control, lane control, bandwidth-change control, L1 PM substate registers, fine-grain clock gate overrides, and save/restore registers.
- Equalization and link-training coefficient fields: force coefficient, best EQ settings, force EQ request coefficients, and second coefficient blocks.
- Strap and sideband control fields: `STRAP_LC`, `STRAP_MISC`, `STRAP_LC2`, BCH ECC control, HPGI private/public fields, HCNT descriptor, performance count controls, and port ordering.

Major visible `BIFP3` register families:

- The address-block marker `nbio_pcie0_bifp3_pciedir_p`, then scratch/reserved/port-control fields.
- TX path controls: requester ID, vendor-specific payload/send bits, outstanding request controls, transmit sequence/replay/ACK-latency/NOP DLLP fields, skid-credit override, advertised/init credits for posted/non-posted/completion traffic, credit status bits, FCU thresholds, and CCIX transmit/stacked-address/status fields.
- Flow-control and lane-status readback: VC0/VC1 posted, non-posted, and completion credit fields plus physical lane reversal/link-width status.
- RX path controls: error control fields, RX controller behavior, expected sequence number, vendor-specific status/data, PASID/request ignore controls, and allocated RX credits for posted/non-posted/completion traffic.
- BIFP3 repeats the same physical/transaction error-injection, NAK/LTR, AER private, and link-controller families seen for BIFP2. In this chunk the repeated BIFP3 link-controller block reaches `BIFP3_PCIE_LINK_MANAGEMENT_STATUS`, `BIFP3_PCIE_LINK_MANAGEMENT_MASK`, and the beginning of `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`.

## Control Flow

There is no runtime control flow. This chunk has no calls, branches, loops, callbacks, locks, or inline helper logic. The only ordering is the generated register-map order:

1. Finish the BIFP2 receive/error/link-control/strap/debug/save-restore field definitions.
2. Enter the BIFP3 PCIe address block.
3. Define BIFP3 TX, credit, CCIX, flow-control, RX, error-injection, and link-controller field definitions.
4. Stop partway through `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`.

Actual sequencing for programming link speed, changing width, injecting errors, reading status, clearing interrupts, or managing power states is implemented in consumers that combine these constants with register offsets and MMIO/register-access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver structures, touch hardware, register callbacks, or alter build configuration.

The constants indirectly describe hardware state when used by consumers. Incorrect shifts or masks here could cause callers to read or write the wrong bits in PCIe port registers, affecting link reset, L0s/L1/L23 power behavior, ASPM and L1 substate handling, link width/speed renegotiation, FTS/EIEOS timing, equalization coefficients, CDR settings, credit accounting, NAK/LTR status reporting, AER surprise-down behavior, CCIX routing/status, and deliberate error injection.

The visible masks are 32-bit values with `L` suffixes. Multi-bit fields include counters, credit counts, LTR threshold values/scales, link width/speed encodings, LC state history, equalization coefficients, CDR timing, strap values, bandwidth thresholds, requester IDs, CCIX IDs, and flow-control credit values. Single-bit fields largely model enables, disables, status flags, clear/force bits, override bits, and error flags.

## Dependencies

Visible and inferred dependencies:

- Matching register address definitions are expected in the corresponding NBIO 7.2.0 offset header; this file slice only defines field positions and masks.
- Consumers depend on AMD register-access macros that pair address symbols with `__SHIFT` and `_MASK` definitions for read-modify-write operations.
- The symbol namespace must stay synchronized with generated ASIC register metadata. This chunk alone does not describe reset defaults, access permissions, write-one-to-clear behavior, polling requirements, or silicon side effects.
- BIFP2 and BIFP3 register groups are structurally similar, so consumer code may rely on repeated field names across port instances. The BIFP3 block also includes TX/RX/CCIX and flow-control registers whose BIFP2 counterparts are mostly outside this chunk.
- PCIe link-management, power-management, error-handling, diagnostics, and performance/debug code may consume these definitions directly or through generated register wrappers.

## Risks And Invariants

- Boundary risk: the chunk begins at `BIFP2_PCIE_RX_CREDITS_ALLOCATED_CPL`; adjacent BIFP2 RX allocated posted/non-posted credit definitions are immediately before the range.
- Boundary risk: the chunk ends inside `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`. It includes all 14 visible shift fields for that register but only the first 6 masks; the remaining masks and subsequent BIFP3 strap/link-power fields are in the next chunk.
- The shift/mask count mismatch in this range is explained by the end boundary cutting through `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`. Any automated pair validation must include the following chunk.
- Register names with `MASK` as part of the field name produce symbols like `BIFP3_PCIE_LINK_MANAGEMENT_MASK__LINK_SPEED_UPDATE_MASK_MASK`; consumers must distinguish the register/field name from the trailing mask suffix.
- Error-injection fields are intentionally hazardous: using physical or transaction injection masks outside diagnostics can create link errors, malformed traffic, completion failures, or timeout behavior.
- Link-controller fields affect reset, retraining, ASPM/L1 behavior, speed changes, lane-width changes, FTS counts, equalization, and receiver idle gating. Wrong field layouts can produce intermittent link instability rather than an obvious compile-time failure.
- Credit and flow-control fields have separate posted, non-posted, completion, header, data, VC0, and VC1 variants. Mixing similarly named fields can corrupt diagnostics or credit programming.
- Strap and override fields should be treated as hardware-contract data. Writing reserved or strap-derived bits without hardware guidance can desynchronize firmware, hardware defaults, and driver expectations.

## Unresolved Cross-Chunk References

- The BIFP2 TX/RX register families before `BIFP2_PCIE_RX_CREDITS_ALLOCATED_CPL`, including posted/non-posted RX credit allocation and earlier RX control fields, are in the previous chunk.
- The rest of `BIFP3_PCIE_LINK_MANAGEMENT_CNTL` is in the next chunk, beginning with the remaining masks after `BIFP3_PCIE_LINK_MANAGEMENT_CNTL__SPC_MODE_MASK`.
- BIFP3 strap, L1 PM substate, HPGI/performance/debug, clock-gating, later `LC_CNTL8` through `LC_CNTL12`, and save/restore definitions are not visible here but likely mirror the BIFP2 tail shown in this range.
- The matching register offsets, access semantics, reset values, and any required ordering between link-control writes are outside this header slice.
- Consumer code must resolve which fields are read-only status, write-one-to-clear status, destructive controls, or sticky strap values; this chunk only supplies bit positions.


### chunk_9048af589d2f_0040 lines 95026-97375

# Chunk Research: chunk_9048af589d2f_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 95026-97375

## Scope

This chunk is a generated AMD NBIO 7.2.0 register field header segment. It contains C preprocessor `#define` constants for bit shifts and bit masks, not executable code. The visible API is the macro namespace used by driver code to encode, decode, test, or modify NBIO PCIe register fields.

The chunk starts in the middle of `BIFP3_PCIE_LINK_MANAGEMENT_CNTL` mask definitions and ends in the middle of `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` shift definitions. Full interpretation of those two registers requires adjacent chunks.

## APIs And Register Macro Surface

The exported surface consists of `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. Values are numeric constants, generally 32-bit masks with an `L` suffix.

Major visible macro families:

- `BIFP3_*`: tail of PCIe port 3 link management plus strap, L1 substate, hot-plug, performance counter, Gen4/16GT equalization, clock-gate, save/restore, and LC control fields.
- `BIFP4_*`: a complete PCIe port 4 block beginning at `addressBlock: nbio_pcie0_bifp4_pciedir_p`. This includes TX, RX, flow-control, error, error injection, link control/training/status, power management, strap, hot-plug, performance, equalization, clock-gate, and save/restore fields.
- `BIFP5_*`: start of PCIe port 5 block at `addressBlock: nbio_pcie0_bifp5_pciedir_p`, covering reserved/scratch, port control, TX, flow-control, CCIX, lane status, error, RX, credits, error injection, NAK counter, and the start of captured LTR threshold fields.

Representative register groups in this chunk:

- Port control and scratch: `PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`.
- TX datapath and flow control: `PCIE_TX_CNTL`, `PCIE_TX_REQUESTER_ID`, `PCIE_TX_VENDOR_SPECIFIC`, `PCIE_TX_REQUEST_NUM_CNTL`, `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, `PCIE_TX_ACK_LATENCY_LIMIT`, `PCIE_TX_NOP_DLLP`, `PCIE_TX_SKID_CTRL`, advertised/init/status/threshold credit registers.
- RX datapath and flow control: `PCIE_RX_CNTL`, `PCIE_RX_CNTL3`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_VENDOR_SPECIFIC`, allocated P/NP/CPL credits, captured LTR registers.
- Error handling: `PCIE_ERR_CNTL`, AER private mask/trigger, physical and transaction-layer error injection, NAK counters.
- Link control/training: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, width/speed controls, N-FTS, state history registers `PCIE_LC_STATE0` through `PCIE_LC_STATE5`, bandwidth-change control, CDR, lane corruption, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, forced coefficients, best equalization settings, link management status/mask/control, L1 PM substates, save/restore.
- Strap and capability fields: `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, `PCIEP_STRAP_LC2`, BCH ECC, HPGI, HCNT descriptor.
- CCIX-related fields: `PCIE_TX_CCIX_PORT_CNTL0/1`, `PCIE_CCIX_STACKED_BASE`, `PCIE_CCIX_STACKED_LIMIT`, `PCIE_CCIX_MISC_STATUS`, plus strap fields such as `STRAP_CCIX_EN`.

## Control Flow

There is no runtime control flow in this chunk. Control behavior is implicit in how consuming code uses these constants with register access helpers elsewhere in the driver.

The register field themes imply several hardware state machines and control paths:

- PCIe link training and recovery: `LC_TRAINING_CNTL`, `LC_CNTL*`, `LC_SPEED_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_GO_TO_RECOVERY`, `LC_AUTO_RECOVERY_DIS`, and state-history registers.
- Speed and width negotiation: Gen2/Gen3/Gen4 strap enables, target speed override, software/hardware speed-change enables, advertised/current data-rate fields, lane-width reconfiguration and upconfigure controls.
- Equalization paths: 8GT and 16GT bypass, redo, search mode, forced preset/coefficient, best setting, EQ request, FOM, scheduled RXEQ evaluation, and ESM-related PLL/init controls.
- Power management: L0s/L1/L23 behavior, ASPM and PCI PM L1.1/L1.2 overrides, CLKREQ filtering, power-down timing, deferred L1.2 exit, L1/L23 entry and wake fields.
- Interrupt/status masking: link management status bits and corresponding mask bits for speed, width, bandwidth, power-state, equalization, ESM, and low-speed request events.
- Error reporting and injection: AER, ECRC/LCRC generation/drop controls, RX ignore controls, completion timeout controls, physical-layer and transaction-layer injection selectors.

## State Represented

The macros describe hardware register state, not C variables. Visible state categories include:

- Link state and history: current and previous LC states across `LC_STATE0`-`LC_STATE5`.
- Link capabilities and negotiated values: far-end width support, link power state, link-up and port-powered-down status, current data rate, advertised data rate, partner support bits, and lane status.
- Link control policy: ASPM/L1 behavior, L23 entry/exit, receiver idle gating, RX standby, electrical-idle detection, N-FTS values, CDR settings, training timers, and recovery behavior.
- Equalization state and policy: local presets/cursors, forced 8GT/16GT coefficients, requested coefficients, best EQ settings, EQ request receive bits, and ESM configuration.
- Flow-control and credits: posted, non-posted, completion, VC1 credit fields for advertised, initialized, status, threshold, and allocated credits.
- Error and debug state: expected sequence number, replay/NAK counters, AER trigger/mask bits, ECC threshold/status, physical/transaction error injection controls.
- Hot-plug and presence state: HPGI SMI/SCI enable/status bits, private presence detect bits, slot descriptor and port-active fields.
- Capability straps: lane reversal, LTR, OBFF, extended format, CCIX, ESM, BCH ECC, compliance, lane negotiation, receiver detection, and RTM presence support.

## Dependencies

This header chunk depends on the generated register map contract for AMD NBIO 7.2.0. It provides only field offsets and masks; it does not define register addresses, register accessors, read-modify-write helpers, or semantic enums for field values.

Likely consumers are AMDGPU/NBIO PCIe code that includes this header together with related offset headers and common bitfield helpers. Correct use depends on:

- Matching each `_SHIFT` macro with the same field's `_MASK` macro.
- Using the correct BIFP instance prefix (`BIFP3`, `BIFP4`, or `BIFP5`) for the hardware port/register being accessed.
- Combining these masks with register addresses from companion `*_offset.h` or similar generated headers.
- Preserving reserved bits during register writes through read-modify-write operations.

## Risks

- Boundary incompleteness: the first visible lines are only the mask half of `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`, and the final visible lines are only the first three shift macros of `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`.
- Generated-name ambiguity: fields such as `*_MASK__SHIFT` and `*_MASK_MASK` in `PCIE_LINK_MANAGEMENT_MASK` are easy to misread because the hardware field itself is named with `MASK`.
- Port-copy risk: BIFP3, BIFP4, and BIFP5 blocks repeat near-identical field names. A consumer can compile successfully while using the wrong port prefix.
- Bit-width risk: many fields span multiple bits, for example thresholds, coefficients, timers, credits, state IDs, FOM, and lane masks. Callers must shift and mask values rather than ORing unshifted raw values.
- Status/control collision risk: several registers mix control, status, status-clear, override, and force bits. Blind writes could reset counters, trigger speed/link changes, force recovery, mask errors, or inject errors.
- Hardware-behavior risk: link training, equalization, speed/width negotiation, ASPM/L1 substates, and error injection fields are timing-sensitive hardware controls. Incorrect values may cause link instability, degraded PCIe bandwidth, power-management faults, or misleading diagnostics.
- Signedness/width risk: masks use `L` suffix and high-bit values such as `0x80000000L`; consumers should use unsigned-width-safe expressions when combining or comparing masks.

## Unresolved Cross-Chunk References

- `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`: this chunk begins at line 95026 with masks for `CLOCK_RATE`, bandwidth hint/threshold/count, and EQ request receive bits. The corresponding comment, shift definitions, and earlier masks are in the preceding chunk.
- `BIFP3` block provenance: the visible slice includes the tail of BIFP3, but its `addressBlock` marker and earlier BIFP3 register groups are outside this chunk.
- `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`: this chunk ends after `RX_LTR_SNOOP_THRESHOLD_VALUE`, `RX_LTR_SNOOP_THRESHOLD_SCALE`, and `RX_LTR_SNOOP_THRESHOLD_REQR` shift macros. Remaining shift macros and masks for this register continue in the next chunk.
- `BIFP5` continuation: additional BIFP5 RX captured LTR, AER, LC, strap, power-management, and save/restore definitions likely continue after line 97375, based on the complete BIFP4 pattern in this chunk.
- Semantic field values are not defined here. Meanings of encoded values such as link widths, data rates, power states, ESM rates, timers, presets, and coefficient encodings require hardware documentation or other driver enums/tables.


### chunk_bc344289084b_0041 lines 97376-99695

# Chunk Research: chunk_bc344289084b_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 97376-99695

## Scope

This chunk is part of AMDGPU's generated NBIO 7.2.0 ASIC register shift/mask header. It contains C preprocessor constants only: each register field is exported as a `#define` ending in `__SHIFT` or `_MASK`. There are no functions, structs, enums, runtime branches, or storage definitions in this range.

The chunk begins mid-register in the `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` family and then covers the remainder of a large `BIFP5` PCIe link-control region. It switches at line 98507 to `// addressBlock: nbio_pcie0_bifp6_pciedir_p` and starts the parallel `BIFP6` PCIe directory block, ending mid-register in `BIFP6_PCIEP_STRAP_LC2`.

## API Surface

The API is the macro namespace consumed by AMDGPU register access helpers. For a field named `REG__FIELD`, the generated pair normally supplies:

- `REG__FIELD__SHIFT`: bit position for packing/unpacking field values.
- `REG__FIELD_MASK`: bit mask for isolating the field in a 32-bit register value.

The BIFP5 portion exposes PCIe link-management and link-training fields, including:

- `BIFP5_PCIE_LC_CNTL`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_N_FTS_CNTL`, `LC_SPEED_CNTL`, and `LC_STATE0` through `LC_STATE5`.
- Link-management status/mask/control registers: `BIFP5_PCIE_LINK_MANAGEMENT_STATUS`, `BIFP5_PCIE_LINK_MANAGEMENT_MASK`, `BIFP5_PCIE_LINK_MANAGEMENT_CNTL`, and `BIFP5_PCIE_LINK_MANAGEMENT_CNTL2`.
- Link-control extension registers `BIFP5_PCIE_LC_CNTL2` through `LC_CNTL12`, covering ASPM/L1/L23 behavior, reconfiguration, hot reset, lane powerdown, equalization, retimer presence, ESM, LSLD, refclk, rx-standby, and recovery controls.
- Equalization/preset families such as `BIFP5_PCIE_LC_FORCE_COEFF`, `LC_FORCE_COEFF2`, `LC_FORCE_EQ_REQ_COEFF`, `LC_FORCE_EQ_REQ_COEFF2`, and `LC_BEST_EQ_SETTINGS`.
- Strap and PM substate families: `BIFP5_PCIEP_STRAP_LC`, `STRAP_MISC`, `STRAP_LC2`, `BIFP5_PCIE_LC_L1_PM_SUBSTATE`, `LC_L1_PM_SUBSTATE2`, and `LC_PORT_ORDER`.
- Sideband/support registers such as `BIFP5_PCIEP_HPGI`, `HPGI_PRIVATE`, `HCNT_DESCRIPTOR`, `BCH_ECC_CNTL`, `PERF_CNTL_COUNT_TXCLK`, `PERF_CNTL_COUNT_TXCLK_LC`, and `LC_SAVE_RESTORE_1/2/3`.

The BIFP6 portion starts a new address block and exports the same style of constants for the sixth PCIe port/directory. It includes port, TX/RX, flow-control, error, error-injection, LTR, AER, and link-control families:

- Basic port/TX fields: `BIFP6_PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`, `BIFP6_PCIE_TX_CNTL`, `TX_REQUESTER_ID`, `TX_VENDOR_SPECIFIC`, `TX_REQUEST_NUM_CNTL`, `TX_SEQ`, `TX_REPLAY`, `TX_ACK_LATENCY_LIMIT`, `TX_NOP_DLLP`, and `TX_SKID_CTRL`.
- TX credit and CCIX fields: `TX_CREDITS_ADVT_*`, `TX_CREDITS_INIT_*`, `TX_CREDITS_STATUS`, `TX_CREDITS_FCU_THRESHOLD`, `TX_CCIX_PORT_CNTL0/1`, `CCIX_STACKED_BASE`, `CCIX_STACKED_LIMIT`, and `CCIX_MISC_STATUS`.
- Flow-control and RX fields: `PCIE_FC_*`, `PCIE_FC_*_VC1`, `PCIE_RX_CNTL`, `RX_CNTL3`, `RX_EXPECTED_SEQNUM`, `RX_VENDOR_SPECIFIC`, and `RX_CREDITS_ALLOCATED_*`.
- Error and diagnostics fields: `BIFP6_PCIE_ERR_CNTL`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`, `PCIEP_NAK_COUNTER`, LTR threshold fields, AER private mask/trigger fields, and the beginning of BIFP6 link-control/strap families.

## Control Flow

There is no executable control flow. Build-time control is limited to normal preprocessor symbol availability from including this header. Runtime behavior is created in callers that combine these constants with register read/modify/write helpers.

The apparent order is significant for human and generated-file navigation: BIFP5 link-control fields are grouped by register comment, then line 98507 starts the BIFP6 address block. The BIFP6 section first defines lower-level PCIe protocol/TX/RX/error fields before entering link-control fields that mirror BIFP5.

## State

This chunk defines no mutable software state. The constants describe hardware register state:

- Link state history appears through `LC_STATE0` through `LC_STATE5`, which expose current and previous link-controller state fields.
- Link speed, width, power, bandwidth, equalization, ESM, L1 substate, LSLD, and refclk fields describe live PCIe controller state or control knobs.
- TX/RX credit, replay, sequence, NAK counter, and flow-control fields represent PCIe protocol accounting.
- Error-control and error-injection macros expose hardware error generation, masking, logging, and status controls.
- Strap fields represent configuration inputs or latched capability controls rather than ordinary software-owned state.

## Dependencies

The chunk depends on the rest of `nbio_7_2_0_sh_mask.h` for header guards, neighboring register families, and complete BIFP5/BIFP6 coverage. The macros are expected to be paired with address/register-name definitions from related generated NBIO headers, commonly `*_d.h` or `*_offset.h` files in the same ASIC register tree. Callers also depend on AMDGPU's register access and bitfield helper conventions to combine `__SHIFT` and `_MASK` safely.

The BIFP5 and BIFP6 macro naming mirrors nearby BIF port blocks. Any generated consumer or script must preserve the full prefix, because otherwise same-named fields such as `LC_SPEED_CNTL__LC_CURRENT_DATA_RATE` would collide between ports.

## Risks

- Field names and masks are hardware-contract data. A one-bit error in either a `__SHIFT` or `_MASK` can silently program the wrong hardware field.
- Several control fields can affect link training, speed negotiation, ASPM/L1/L23 power transitions, receiver detection, equalization, hot reset, and error injection. Misuse by callers can destabilize PCIe links or hide real errors.
- Some register names contain `MASK` as part of the register name, for example `BIFP6_PCIE_LINK_MANAGEMENT_MASK__..._MASK_MASK`. Tools that split only on `_MASK` suffix can misparse these symbols.
- The chunk includes empty register comments with no field macros, such as `BIFP6_PCIE_TX_CNTL_2` and `BIFP6_PCIEP_RX_CAPTURED_LTR_CTRL_STATUS`. This may be intentional reserved/generated output, but simplistic validators could report missing definitions.
- The line range cuts through generated register families at both boundaries. A merged report must avoid treating the first and last visible families as complete.
- All constants use `L`-suffixed hexadecimal literals. Callers should use appropriately wide unsigned arithmetic when shifting or composing values, especially for high-bit masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- Lines before 97376 contain the beginning of `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`; this chunk only sees the final BIFP5 non-snoop LTR threshold shifts and all associated masks.
- Lines after 99695 contain the remaining masks for `BIFP6_PCIEP_STRAP_LC2` and likely continue the BIFP6 link-control/strap set.
- Address offsets, register indices, header guards, and helper macros are outside this chunk and must be resolved from adjacent generated headers or other chunks of this same file.
- Call-site semantics, including which fields are written during bring-up, power management, reset, debug, or error injection flows, are outside this header chunk and require driver-source references.


### chunk_37cf3c586f1e_0042 lines 99696-102096

# Chunk Research: chunk_37cf3c586f1e_0042

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 99696-102096

## Scope

This chunk is a generated-style bitfield mask section for AMD NBIO 7.2.0 register definitions. It contains C preprocessor macros that describe register field shifts and masks for BIFP6/PCIE/NBIO reset, power, performance, strap, PRBS, clock, CAM, and DMA dropped-log registers.

The visible range starts in the middle of `BIFP6_PCIEP_STRAP_LC2` and ends in the middle of `NP_DMA_DROPPED_LOG_LOWER`. Within the chunk, complete or mostly complete register groups include:

- BIFP6 PCIe link-control and strap fields: `BIFP6_PCIE_LC_L1_PM_SUBSTATE`, `BIFP6_PCIE_LC_CNTL8` through `CNTL12`, `BIFP6_PCIE_LC_FORCE_COEFF2`, `BIFP6_PCIE_LC_FORCE_EQ_REQ_COEFF2`, save/restore controls, HPGI, BCH ECC, port order, and TXCLK perf controls.
- `nbio_pcie0_pciedir` PCIE fields: general control/configuration, TX/RX tracking, master/slave behavior, AER mask, LC state/status history, TX/RX last-TLP capture, I2C expansion/data, link power management, P-layer status/control, CCIX TX/RX controls, SDP controls, CLKREQ mapping, attribute overrides, and performance counters.
- PCIe capability strap and test fields: `PCIE_STRAP_F0`, `PCIE_STRAP_NTB`, `PCIE_STRAP_MISC`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_PI`, `PCIE_STRAP_I2C_BD`, and PRBS control/status/error counters.
- Software reset fields: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_0/1`, `SWRST_CONTROL_0` through `SWRST_CONTROL_6`, and endpoint reset command/control.
- Clock/power and link-count fields: `CPM_CONTROL`, `CPM_SPLIT_CONTROL`, `CPM_CONTROL_EXT`, `SMN_APERTURE_ID_A/B`, `LNCNT_*`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, `LC_CPM_CONTROL_0/1`, RX margin controls, and presence-detect selection.
- Later address blocks: fast-register aperture, miscellaneous NBIO software interrupt/status controls, CAM target/index controls, and posted/non-posted DMA dropped-log bitmaps.

The requested 2401-line range contains 2178 `#define` lines, including 1091 `__SHIFT` definitions and 1102 mask-related definitions. The mismatch is expected at chunk boundaries and for non-shift mask names such as `NBIO_CLKREQb_MAP_CNTL__PCIE_CLKREQB_CNTL_MASK_MASK`.

## APIs And Definitions

The API surface is entirely preprocessor constants. There are no C functions, structs, enums, inline helpers, includes, or executable statements in this chunk.

Most entries follow a generated register-field pattern:

- A comment naming a register, such as `//PCIE_CNTL`.
- One or more `REGISTER__FIELD__SHIFT` macros giving the least-significant bit of each field.
- Matching `REGISTER__FIELD_MASK` macros giving the bit mask for each field.

Important macro families exposed by this chunk:

- Link/power-management fields for L1 substates, 8GT/16GT equalization, retimer presence, coefficient forcing, ESM timing, link save/restore, CPM clock gating, L1/L1.1/L1.2 power gating, and link-count controls.
- PCIe transaction/control fields for payload/read-request size overrides, 10-bit and extended tags, posted/non-posted/completion ordering attributes, atomic operation behavior, malformed/unsupported request handling, completion timeout behavior, and SDP sideband behavior.
- Status and debug capture fields for LC previous-state history (`PCIE_LC_STATE6` through `PCIE_LC_STATE11`), link width/status, TX idle/readiness status, WPR status, last received/transmitted TLP words, PRBS lock/error counters, and DMA dropped-log bitmaps.
- Reset command/control fields for per-port reset bits, PCS reset bits 0-15, BIF0 reset domains, endpoint hot/link-down/link-disable reset triggers, reset enable/attenuation/write-enable mirrors, and training hold controls.
- Strap fields that determine advertised PCIe features for F0 and NTB, including MSI, VC, DSN, AER, ACS, BAR, power, DPA, ATS, Page Request, PASID, ECRC, atomic, SR-IOV, ARI, LTR, OBFF, TPH, generation compliance, Gen4/16GT, margining, and clock PM capability.

These macros are intended to be paired with register address macros from `nbio_7_2_0_offset.h` or adjacent generated register headers. Consumers typically use the shift/mask macros with AMDGPU register access and bitfield helper patterns to construct read-modify-write values or decode status registers.

## Control Flow

There is no runtime control flow. The only ordering is generated textual ordering by hardware block and register.

The chunk transitions through these logical blocks:

- Tail of BIFP6 PCIe strap/link-control definitions.
- `addressBlock: nbio_pcie0_pciedir`, containing the main PCIe directory register field definitions.
- Empty or placeholder address-block markers for NB config and several PCIE0/NBIF1 shadow config decode blocks.
- `addressBlock: nbio_iohub_nb_fastreg_fastreg_cfgdec`, with `FASTREG_APERTURE`.
- `addressBlock: nbio_iohub_nb_misc_misc_cfgdec`, containing NBIO software interrupt/status, CAM, and DMA dropped-log field definitions.

Within repeated bitmap registers, fields are laid out monotonically by bit number. Examples include PCS reset controls, PRBS error counters, and `P_DMA_DROPPED_LOG_*` / `NP_DMA_DROPPED_LOG_LOWER`, where field suffixes `_0` through `_31` map directly to shifts `0x0` through `0x1f` and masks `0x00000001L` through `0x80000000L`.

## State And Data Model

This chunk defines immutable compile-time constants only. It does not allocate memory, define objects, mutate state, or perform I/O.

The data model is a register-field schema:

- The register name appears before the double underscore.
- The field name appears between the double underscore and the suffix.
- `__SHIFT` gives the field offset.
- `_MASK` gives the bit mask, generally as a 32-bit hexadecimal constant with an `L` suffix.

Several groups describe stateful hardware even though this file itself has no state:

- Link and power state: L1 substates, CPM power-gating state, LC status, inactive lane counts, training hold bits, and CLKREQ mapping.
- Transaction state and policy: request/completion ordering, split behavior, tags, payload sizes, atomic operations, poison handling, and SDP disconnect behavior.
- Debug/telemetry state: performance counter controls/counts, TX/RX last TLP capture, PRBS counters, LC previous-state history, WPR status, and DMA dropped logs.
- Reset state: command, status, enable, attenuation, and write-enable fields for port, PCS, BIF0, endpoint, and training reset domains.

Address-block comments indicate that these field macros span more than one register aperture, but the address offsets and access methods are outside this chunk.

## Dependencies

Direct compile-time dependencies are minimal because the chunk only defines macros. Practical use depends on:

- Matching register offset/address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`.
- AMDGPU/NBIO register access code that includes this header and uses the exact generated macro names.
- Bitfield helper conventions that combine `*_MASK` and `*__SHIFT` values safely during read-modify-write sequences.
- Adjacent chunks in this same header for incomplete boundary groups and for address-block context before and after the requested range.

No local symbols from this chunk depend on C types, functions, or declarations beyond the C preprocessor.

## Risks

- Boundary incompleteness: the chunk starts at `BIFP6_PCIEP_STRAP_LC2__STRAP_ESM_PHY_REACH_LEN_CAP_MASK`; the corresponding register comment, shift definitions, and first mask are immediately before line 99696.
- Boundary continuation: the chunk ends at `NP_DMA_DROPPED_LOG_LOWER__NP_DMA_DROPPED_LOG_LOWER_23_MASK`; masks 24-31 and `NP_DMA_DROPPED_LOG_UPPER` continue after line 102096.
- Generated-name fragility: consumers use exact macro names. A typo in register prefix, field spelling, `SHIFT`, or `MASK` suffix would produce compile failures or incorrect bit manipulation.
- Register semantic risk: many fields control PCIe link training, equalization, reset, power gating, request ordering, atomics, and error handling. Incorrect use in driver code can cause link instability, hidden errors, power-management regressions, or incorrect PCIe capability advertisement.
- Read/write semantic ambiguity: this header records bit positions only. It does not state whether fields are read-only, write-one-to-clear, sticky, strap-latched, hardware-owned, or safe for read-modify-write.
- Type-width assumptions: masks use an `L` suffix, including high-bit values such as `0x80000000L`. Driver code should rely on established unsigned register types/helpers rather than ad hoc signed arithmetic.

## Unresolved Cross-Chunk References

- `BIFP6_PCIEP_STRAP_LC2` begins before this chunk. Lines before 99696 contain the register comment, all visible shift macros, and `STRAP_ESM_MODE_SUPPORTED_MASK`; this chunk contains only the remaining masks for that register.
- `NP_DMA_DROPPED_LOG_LOWER` continues after this chunk. Lines after 102096 contain masks for bits 24-31 and then the `NP_DMA_DROPPED_LOG_UPPER` register.
- Address-block comments for NB config and PCIE/NBIF shadow config decode regions appear without field definitions in this chunk; their actual register content is outside the requested range or omitted from this generated section.
- Register offsets for all listed fields are unresolved here and must be taken from `nbio_7_2_0_offset.h` or another paired generated offset header.
- Hardware access semantics, reset sequencing requirements, and safe programming order are not documented in this mask header and must be resolved from driver call sites or ASIC documentation.


### chunk_c43b5c30ebcd_0043 lines 102097-104511

# Chunk Research: chunk_c43b5c30ebcd_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 102097-104511

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 shift/mask header for AMDGPU. It contains C preprocessor definitions for register bitfield shifts and masks. The content is data-only: there are no functions, structs, enums, inline helpers, or executable statements.

The requested range starts inside the `NP_DMA_DROPPED_LOG_LOWER` register definition, covers complete groups for NP DMA upper dropped-log bits, PCIe VDM controls, XBAR port stall controls, fast register apertures, scratch registers, trap capture/match machinery, secondary-bus bridge/configuration registers, MCA SMN interrupt fields, and the start of NB RAS parity-control/status fields. It ends inside the `PARITY_ERROR_STATUS_UCP_GRP3` definition.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk has 2,174 visible `#define` lines and 235 visible register/comment markers, including address-block comments.
- The first eight lines are only the high-bit masks for `NP_DMA_DROPPED_LOG_LOWER` bits 24-31; the corresponding low-bit shifts/masks are before this range.
- `NP_DMA_DROPPED_LOG_UPPER` provides one-bit shift/mask definitions for bits 0-31, completing the upper half of an NP DMA dropped-log bitmap.
- `PCIE_VDM_NODE0_CTRL4`, `PCIE_VDM_CNTL2`, and `PCIE_VDM_CNTL3` define fields for VDM bus-range/node presence and MCTP/APMTP master validity/ID selection.
- `STALL_CONTROL_XBARPORT0_0` through `STALL_CONTROL_XBARPORT6_1` define request and response stall enable fields for virtual channels 0-5 and 7 on XBAR ports 0-6. Each field is a two-bit lane placed at nibble-like offsets.
- `FASTREG_BASE_ADDR_*` and `FASTREGCNTL_BASE_ADDR_*` define MMIO enable, lock, and base-address bit slices for fast-register and fast-register-control apertures.
- `SCRATCH_4` and `SCRATCH_5` are full 32-bit scratch-field macros.
- `TRAP_STATUS`, `TRAP_REQUEST*`, `TRAP_RESPONSE*`, and `TRAP0_*` through `TRAP15_*` define the trap request/response payload fields and 16 programmable trap comparators with enable, address, command, address-mask, command-mask, and cross-trigger fields.
- `SB_*` registers define secondary-bus bridge fields: command bits, subordinate bus numbers, I/O and memory windows, prefetch windows, IRQ bridge control, extended bridge control, PMI state, slot power limits, CRS visibility, and ARI forwarding.
- `MCA_SMN_INT_*` defines SMN interrupt request address, MCM address, aperture ID, and MCA cross-trigger fields.
- The RAS/parity area starts after address-block comments for `nbio_iohub_mca_iohc_mca_map`, `nbio_iohub_nb_security_security_cfgdec`, and `nbio_iohub_nb_rascfg_ras_cfgdec`. It defines parity thresholds, parity error injection selectors, severity controls, global RAS status, uncorrectable/corrected/UCP parity error status bitmaps, and corrected parity counters.

## Control Flow

There is no runtime control flow in this chunk. These constants influence control flow indirectly when driver code includes the generated NBIO headers and uses register-access macros to compose read/modify/write operations.

The typical consuming flow is:

1. An NBIO or RAS implementation includes this `*_sh_mask.h` header together with the matching `nbio_7_2_0_offset.h`.
2. Driver code names a hardware register field and uses the generated `__SHIFT` and `_MASK` constants in token-pasted helper macros.
3. Helpers read an MMIO or SMN register, clear the target mask, shift the new field value into position, and write the updated register back.
4. For status paths, helpers read the register and test masked bits to decide whether to log, classify, clear, or escalate hardware errors.

The trap and RAS definitions are especially control-sensitive because their consumers can enable trap comparators, inject parity errors, or classify parity/RAS status as corrected, uncorrected, nonfatal, fatal, SERR, NMI, SCI, or SMI events.

## State And Data Effects

- This chunk itself has no mutable state and performs no hardware access.
- Its constants describe mutable hardware state owned by the NBIO/IOHUB block: PCIe VDM routing, XBAR stall policy, fast-register MMIO windows, scratch storage, trap request/response capture, secondary-bus bridge windows, MCA SMN interrupt mapping, and RAS parity status/control.
- `*_MASK` constants are intended to preserve unrelated bits during register updates. A wrong mask can corrupt neighboring fields even if the target field value is correct.
- `__SHIFT` constants define the encoding/decoding position for each field. A wrong shift can silently write plausible values to the wrong bit positions.
- RAS status bitmaps use repeated `ParityErrDetected_Id0..Id31` layouts. Each group maps up to 32 parity source IDs, and consumers must preserve the group/type distinction between uncorrectable, corrected, and uncontained parity status.
- Corrected parity counters `PARITY_COUNTER_CORR_GRP0..GRP7` expose 16-bit count fields and likely feed threshold or diagnostic logic outside this chunk.

## Dependencies

- The matching offset header is expected to provide register addresses for these field definitions: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`.
- Consumers depend on AMDGPU register helper macros and conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, `WREG32`, SMN/MMIO access helpers, and generated `*_MASK`/`__SHIFT` token naming.
- The register semantics belong to NBIO 7.2.0 hardware and adjacent IOHUB/RAS/MCA blocks. The header does not encode reset values, access permissions, write-one-to-clear behavior, privilege requirements, or side effects.
- The `TRAP*` fields depend on surrounding trap-control code that configures address/command matching and consumes trap request/response data.
- The RAS/parity fields depend on AMDGPU RAS handling code that classifies parity errors, controls injection, and maps group/id bits to hardware units.
- The chunk is generated; the authoritative register database or generator is outside this source range.

## Risks And Invariants

- The main invariant is exact generated bitfield fidelity. Any numeric change to a shift or mask can cause incorrect MMIO/SMN programming without a compiler error.
- The chunk is not a syntactically meaningful standalone hardware contract because it starts and ends in the middle of register definitions.
- Field-name spelling is part of the API. Token-pasting consumers require exact register and field names, including mixed-case names such as `VdmP2pMode`, `MCTPMasterID`, `TrapReqPassPW`, and `ParityErrDetected_Id*`.
- The XBAR stall-control blocks repeat a highly regular pattern across ports and request/response halves. Copy/paste or generator drift that changes only one port can be hard to notice in review.
- Trap comparator definitions repeat across 16 instances. Instance number, address field, command field, and mask field must stay aligned; a mismatched `TRAPn_*` macro can program the wrong comparator.
- `FASTREG_BASE_ADDR_LO` uses a base low slice starting at bit 20, while `FASTREGCNTL_BASE_ADDR_LO` uses a slice starting at bit 12. Treating these similarly would produce the wrong aperture alignment.
- RAS/parity status groups intentionally repeat identical bit layouts. Duplicate mask values across groups are expected, but duplicate macro names or shifted group numbering would be a serious error.
- Error-injection fields in `PARITY_CONTROL_1` include trigger and inject-allow bits. Misprogramming these fields could cause deliberate parity injection rather than passive status handling.
- The header does not document access type. Consumers must know externally whether status bits are read-only, sticky, write-one-to-clear, or require ordering around interrupt handling.

## Unresolved Cross-Chunk References

- Lines before 102097 contain the beginning of `NP_DMA_DROPPED_LOG_LOWER`, including shifts and masks for bits 0-23.
- Lines after 104511 contain the rest of `PARITY_ERROR_STATUS_UCP_GRP3`, including remaining shifts and masks, and likely later UCP groups and subsequent NBIO register fields.
- Register offsets for every field in this chunk are outside this file and must be resolved through the matching NBIO 7.2.0 offset header.
- The code that reads/writes these fields is outside the chunk, so actual runtime paths, locking, clear semantics, and error-reporting behavior cannot be verified here.
- The mapping from RAS parity group/id bits to named hardware subblocks is not visible in this generated mask slice.
- Reset values, legal field encodings, and hardware side effects require the generator metadata or hardware register specification, neither of which is present in this range.


### chunk_b621e017a61d_0044 lines 104512-106923

# Chunk Research: chunk_b621e017a61d_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 104512-106923

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice. It contains only C preprocessor `#define` constants and register/address-block comments; there are no functions, structs, conditionals, loops, or executable statements.

The range starts inside `PARITY_ERROR_STATUS_UCP_GRP3`, after the first several `ParityErrDetected_Id*__SHIFT` definitions, and ends inside `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL`, after the shift definitions but before its masks are complete. Within the requested range there are 2,150 visible `#define` lines and 242 visible comment/address-block lines.

The API convention is the generated AMD register-field convention:

- `REGISTER__FIELD__SHIFT` gives a field's starting bit.
- `REGISTER__FIELD_MASK` gives the packed field mask.
- Register-name comments such as `//MISC_RAS_CONTROL` or `//RCC_STRAP3_RCC_BIF_STRAP0` identify the register whose fields follow.
- `addressBlock:` comments identify generated register decode regions, but this header does not provide register addresses.

## APIs And Data Defined

The public API surface is a large set of macros for NBIO parity/RAS, BIF/BX, RCC strap, and RCC endpoint PCIe fields. These constants are intended to be paired with matching generated offset/register headers and AMDGPU register access helpers.

Major visible groups are:

- Parity status and counters: the tail of `PARITY_ERROR_STATUS_UCP_GRP3`, complete `PARITY_ERROR_STATUS_UCP_GRP4` through `_GRP7`, and `PARITY_COUNTER_UCP_GRP0` through `_GRP7`. The status groups map one bit per `ParityErrDetected_Id0` through `Id31`; the counters expose `ThresholdCounter` in bits 0-15 and `ResetEn` at bit 31.
- RAS severity/control and scratch state: `MISC_SEVERITY_CONTROL`, `MISC_RAS_CONTROL`, `RAS_SCRATCH_0`, and `RAS_SCRATCH_1`. These include severity selection, interrupt/link-disable/sync-flood output suppression, PCIe/SW NMI/SCI/SMI enables, and full-width scratch fields.
- RAS action-control registers: `ErrEvent_ACTION_CONTROL`, parity action controls, `PCIE0Port[A-G]*_ACTION_CONTROL`, and `NBIF1Port[A-C]*_ACTION_CONTROL`. Each action register uses the repeated field layout `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`.
- Sync-flood, poison, and APML reporting: `SYNCFLOOD_STATUS`, `NMI_STATUS`, `POISON_ACTION_CONTROL`, `EGRESS_POISON_STATUS_LO/HI`, `EGRESS_POISON_MASK_LO/HI`, `EGRESS_POISON_SEVERITY_DOWN/UPPER`, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
- `addressBlock: nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: `BIF_BX_PF2_MM_INDEX`, `BIF_BX_PF2_MM_DATA`, and `BIF_BX_PF2_MM_INDEX_HI`, providing a memory-mapped index/data access window with offset and aperture fields.
- `addressBlock: nbio_nbif0_bif_bx_SYSDEC`: `BIF_BX2_PCIE_INDEX/DATA`, `BIF_BX2_PCIE_INDEX2/DATA2`, SBIOS scratch registers 0-3, BIOS scratch registers 0-15, BIF interrupt control registers for RLC/VCE/UVD, and graphics MMIO register CAM address/remap/control/completion fields.
- `addressBlock: nbio_nbif0_syshub_mmreg_syshubdec`: visible only as an empty address-block marker in this chunk.
- `addressBlock: nbio_nbif0_rcc_strap_BIFDEC1`: BIF-wide strap registers, device-port strap registers, and endpoint function strap registers for DEV0 EPF0/EPF1. These define feature straps for PCIe generation control, VGA/ROM apertures, error ignore behavior, PME, SWUS, DLF, PHY 16GT, margining, ACS/ATS/PASID/DPA/DSN/VC/AER, resize BAR, MSI/MSI-X, SR-IOV/VF aperture sizing, class/vendor/device IDs, FLR, atomic support, interrupt pin, AUX power, subsystem IDs, and GPUIOV/VSEC behavior.
- `addressBlock: nbio_nbif0_rcc_ep_dev0_BIFDEC1`: DEV0 endpoint PCIe controls including scratch, endpoint PCIe control, interrupt enable/status, RX controls, bus/config controls, TX LTR controls, F1 and F0 DPA power allocations, strap misc fields, DPA capability/latency/control, PME control, reserved register, TX control, requester ID, error control, and the beginning of RX control.

Some comment-only register names appear without visible field macros in this chunk, such as `RCC_STRAP3_RCC_DEV0_EPF1_STRAP7`, and `RCC_STRAP3_RCC_DEV0_EPF1_STRAP10` through `_STRAP12`.

## Control Flow

There is no local C control flow. The chunk influences runtime behavior only when included by driver code that uses the macros to compose, extract, or preserve hardware register fields.

Typical external flow is:

1. An AMDGPU/NBIO source file includes this generated sh/mask header with matching NBIO 7.2.0 offset/register definitions.
2. Register helper macros combine a register address with this chunk's `*_MASK` and `*__SHIFT` values.
3. Driver code performs MMIO or indirect register reads/writes.
4. Hardware state changes in NBIO RAS, BIF/BX, RCC strap, or endpoint PCIe logic.

The repeated `*_ACTION_CONTROL` layout creates a regular policy surface for many error sources: enable APML error signaling, select interrupt generation, enable link disable, and enable sync-flood behavior. The header does not encode which combinations are legal for a specific ASIC state.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. It describes hardware state fields that are read or written elsewhere.

Visible hardware state categories include:

- Error observation state: parity-detected bits, sync-flood sources, NMI status, APML status, egress poison status, AER header log timer expiration, interrupt status, and function power/substate status.
- Error policy/configuration state: RAS severity, APML/NMI/sync-flood enables, PCIe/SW interrupt output enables, poison action and severity, per-port action controls, and endpoint error-reporting controls.
- Counter and threshold state: parity threshold counters and reset enables.
- Scratch/index/data windows: RAS scratch, SBIOS/BIOS scratch, BIF/BX PCIe index/data pairs, and PF2 MM index/data.
- Strap/configuration state: boot-time or strap-derived endpoint capabilities, PCIe generation behavior, feature enables, aperture sizing, class/vendor/device identifiers, power-management capabilities, SR-IOV/VF mapping, PASID/ATS/ACS/AER/DPA/DSN/VC support, MSI/MSI-X capabilities, and requester ID fields.
- Interrupt control state: RLC/VCE/UVD command/hang/VM-busy interrupt fields, endpoint PCIe interrupt enable/status bits, and per-source RAS action policies.
- PCIe link and transaction behavior: RX ignore controls, malformed atomic operations, LTR transmit settings, DPA power allocation/capability fields, PME service timing, TX ordering/no-snoop/TPH controls, and AER/error-message timing.

Names containing `STATUS`, `TIMER_EXPIRED`, `SCRATCH`, `INDEX`, or `DATA` should not be assumed writable or clearable just from this header. Names containing `MASK`, `CONTROL`, `STRAP`, `CNTL`, `En`, `Dis`, `TRIGGER`, or `ALLOC` are likely configuration or command fields, but access semantics and reset values are external.

## Dependencies

- This header depends on the C preprocessor and the file-level include guard outside this chunk.
- The constants must be used with matching NBIO 7.2.0 register offset/address definitions. This sh/mask file only defines bit positions and masks.
- Runtime users depend on AMDGPU register access helpers and hardware-specific NBIO/RAS/PCIe sequencing outside this file.
- The visible address-block comments tie the fields to generated register decode regions: `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_syshub_mmreg_syshubdec`, `nbio_nbif0_rcc_strap_BIFDEC1`, and `nbio_nbif0_rcc_ep_dev0_BIFDEC1`.
- The RAS/action-control macros likely interact with wider AMDGPU RAS handling and APML/NMI/sync-flood policy code, but this chunk does not include call sites or semantic documentation.

## Risks And Invariants

- Numeric fidelity is the main invariant. These are generated hardware-contract values; a wrong shift or mask can silently program a different hardware bit while still compiling.
- Several fields use bit 31 masks such as `0x80000000L`. Consumers should use the existing unsigned register-width idioms to avoid signedness surprises on platforms where `long` handling matters.
- The action-control and RAS fields can request severe hardware behavior such as sync-flood, link disable, NMI/SMI/SCI, APML signaling, or interrupt suppression. Misuse can turn recoverable errors into disruptive events or hide serious faults.
- Strap fields describe endpoint capabilities and identity. Treating strap macros like ordinary runtime knobs can conflict with hardware latching, firmware expectations, PCI configuration space, or SR-IOV/VF layout.
- Many register families are highly repetitive across ports, functions, groups, and severity classes. Copy/paste mistakes can target the wrong port or function while still using a valid macro name with the same bit layout.
- Status, mask, severity, control, trigger, and scratch registers all use the same macro style. This header does not indicate read-only, write-one-to-clear, sticky, latched, reserved, or reset-default semantics.
- The chunk contains generated empty/comment-only register sections. Parsers should tolerate register comments without following shift/mask pairs.

## Unresolved Cross-Chunk References

- Lines before 104512 contain the `//PARITY_ERROR_STATUS_UCP_GRP3` comment and the first shift definitions for `ParityErrDetected_Id0` through `Id19`; this chunk starts at `Id20__SHIFT` and includes all visible masks for group 3.
- Earlier chunks likely contain parity status groups before `UCP_GRP3` and any address definitions or address-block marker that introduced this RAS region.
- `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL` continues after line 106923. This chunk includes its shifts through `RX_TPH_DIS__SHIFT` and only the first mask line appears immediately after the requested range.
- Absolute register addresses, reset values, legal value enums, read/write permissions, and hardware sequencing rules are not present in this sh/mask slice.
- Equivalent RCC strap and endpoint fields for other devices/functions/ports may be outside this requested range; this chunk alone cannot establish whether DEV0 EPF0/EPF1 layouts are complete or mirrored for other endpoints.


### chunk_4a14bf06c06f_0045 lines 106924-109394

# Chunk Research: chunk_4a14bf06c06f_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 106924-109394

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It contains C preprocessor `#define` constants and address-block/register comments only. There are no functions, structs, enums, inline helpers, conditionals, or executable statements in this range.

The visible slice defines 2,138 `#define` lines. The constants follow the generated register-field convention:

- `REGISTER__FIELD__SHIFT` gives the starting bit position.
- `REGISTER__FIELD_MASK` gives the bit mask, usually with an `L` suffix.
- Address-block comments divide the constants by hardware decode region.

The chunk starts mid-register inside `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL` at line 106924 and ends at the final visible mask for `BIFPLR0_1_SLOT_CAP` at line 109394. Both boundaries therefore require adjacent chunks for full logical-register coverage.

## APIs

The API surface is a set of preprocessor symbols consumed by AMDGPU NBIO register programming code. These macros provide bitfield layouts; register addresses are not defined in this file slice.

Major address blocks and register families visible here:

- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`: downstream PCIe reserved/scratch/control/config/RX/bus/config-decode/strap fields, including hidden-register decode enables, FLR extension mode, immediate PMI disable, AER completion-timeout RO disable, and downstream strap fields.
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`: downstream-port PCIe error reporting, RX ignore/timeout controls, link-speed strap enables, link-control notification disables, multi-function strap, and LTR message information from endpoint.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: endpoint function RCC error logs, doorbell aperture enables, config memory size/reserved registers, and IOV function identifier/enable fields for three repeated function instances.
- `nbio_nbif0_rcc_dev0_BIFDEC1`: RCC device-level controls for SR-IOV errors, BACO request disable, doorbell aperture reset, vendor-defined-message support, PCIe margining parameters, GPUIOV/host VM/console IOV controls, peer register and framebuffer windows, bus number/devfn lists, XDMA apertures, feature controls, link controls, requester-ID restore, LTR switch latency, and multi-host arbitration.
- `nbio_nbif0_bif_bx_BIFDEC1`: BIF_BX strap, MM indirect access, bus/coherency controls, scratch registers, reset/link train controls, interrupt controls, pad controls, BIF feature/doorbell controls, doorbell interrupt state/clear/disable fields, FB access enables, BACO controls/timers, NBIF GFX address LUT entries, per-VF register-write/doorbell/FB enable and status bitmaps, HDP flush remap, BIF ring-buffer registers, mailbox index, GPUIOV config sizes, and low-power pad/memory-control fields.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`: PF-only BME/atomic error logging, self-ring doorbell GPA aperture, HDP coherency flush/invalidate controls, GPU HDP flush/invalidate request and done bitmaps for CP, SDMA, and reserved engines, transaction-pending state, mailbox message buffers/control/interrupts, and VM/HV mailbox flags.
- `nbio_nbif0_gdc_GDCDEC`: GDC/NGDC SDP, SHUB interface, MP4SDP, MGCG, power-gating, DPM, doorbell range, doorbell fence, S2A arbitration, early wakeup, and clock/power-control fields.
- `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`: GFX MSI-X vector table fields for vectors 0-3 across three repeated instances, including message address low/high, message data, vector mask bit, and pending-bit-array fields.
- `nbio_pcie0_bifplr0_cfgdecp`: PCI/PCIe configuration-space fields for vendor/device ID, command/status, class/revision, bridge windows, interrupt/bridge control, vendor/PMI/PCIe capability lists, device capability/control/status, link capability/control/status, and the visible slot capability fields.

Two address-block comments, `nbio_iohub_nb_nbcfg_nb_cfgdec` and `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec`, appear in this range without any field definitions between them.

## Control Flow

There is no runtime control flow in this chunk. The declarative ordering is:

1. Finish the visible part of endpoint PCIe RX control and link-speed strap definitions.
2. Define downstream RCC and downstream-port RCC PCIe controls.
3. Define endpoint-function RCC PF/VF decode fields.
4. Define device-level RCC controls and peer/bus/devfn/link fields.
5. Define BIF_BX global, per-VF, ring-buffer, mailbox, BACO, LUT, doorbell, and pad-control fields.
6. Define PF-only BIF_BX HDP, doorbell, mailbox, and transaction fields.
7. Define GDC/NGDC power, clock, credit, doorbell, and DPM fields.
8. Define endpoint-function GFX MSI-X vector fields.
9. Start PCIe bridge/root-port configuration-space fields under `BIFPLR0_1_*`, ending inside slot capability.

Consumer control flow lives in source files that include this header, pair these constants with register offsets, read/modify/write MMIO registers, and preserve or update fields with mask/shift helpers.

## State

The chunk stores no software state. It describes packed hardware register state that other driver code can read or write.

Visible state categories include:

- PCIe error handling and reporting state: UR/AER controls, RX ignore fields, completion-timeout disables, error status/clear/disable fields, device status bits, bridge secondary status, and atomic/BME error logs.
- Link and capability state: PCIe link speed straps, link notification disable bits, link capability/control/status fields, FLR extension mode, LTR switch latency, requester-ID restore, PCIe device capability/control/status, power-management capability/status, and slot capability fields.
- SR-IOV and virtualization state: endpoint-function IOV identifiers, IOV enable bits, GPUIOV region/config sizes, host VM enable, console IOV mode/offset/stride, per-VF register-write/doorbell/FB enable bitmaps, per-VF status bitmaps, and VM/HV mailbox handshakes.
- Doorbell and interrupt state: global and PF doorbell controls, self-ring aperture base/size/mode, doorbell interrupt status/clear/disable fields, doorbell range registers for SDMA/IH/VCN/RLC clients, GDC doorbell status, and doorbell fence enables.
- Power and reset state: BACO controls and exit timers, reset enables, link train enable, NGDC MGCG/power-gating/early-wakeup controls, SHUBCLK DPM controls/counters/weights, S5 memory-power controls, and pad controls for reset, power, refclk, clock request, wake, VAUX, and power brake signals.
- Addressing and coherency state: RCC config apertures, peer register/framebuffer ranges, NBIF GFX address LUT entries and bypass, HDP coherency flush/invalidate request/done fields, HDP flush remap addresses, and BIF ring-buffer base/read/write pointers.
- Mailbox and MSI-X state: PF mailbox transmit/receive buffers and valid/ack control, VM/HV mailbox interrupt/data/ack fields, GFX MSI-X message addresses/data/mask bits, and MSI-X pending-bit arrays.

Many registers expose one bit per client or VF. Examples include `BIF_BX2_VF_REGWR_EN`, `BIF_BX2_VF_DOORBELL_EN`, `BIF_BX2_VF_FB_EN`, corresponding status registers, and the PF HDP request/done bitmaps for `CP0`-`CP9`, `SDMA0`-`SDMA1`, and reserved engine slots.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_sh_mask.h`, so this macro surface is part of the NBIO v7.2 driver contract.
- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. This chunk defines field layout, not register addresses or base indices.
- Consumers depend on AMDGPU register access and field composition helpers outside this chunk to combine `*_MASK` and `*__SHIFT` constants safely.
- Hardware behavior depends on the NBIO 7.2.0 register specification or generator database. This header does not encode reset values, read/write attributes, write-one-to-clear behavior, side effects, or required sequencing.
- Several visible register groups are repeated across PF/VF/function instances or per-client bitmaps. Correct use depends on matching the macro prefix with the correct register address and instance.

## Risks

- Numeric fidelity is the primary invariant. A wrong mask or shift silently targets the wrong hardware bits while still compiling.
- This is macro-only API surface with no type checking. Callers must clamp values to field width before shifting, or use field helpers that apply the mask.
- The range includes many sensitive controls: reset, link training, FLR timing, BACO power-off/exit, hidden register decode, HDP flush/invalidate, doorbell aperture/fence, MSI-X vector masking, and error clear/disable bits. Incorrect writes can break PCIe enumeration, interrupt delivery, coherency, power management, or virtualization isolation.
- Reserved and full-width fields such as scratch/reserved/config memory/mailbox/data registers have broad masks. Whole-register writes can clobber reserved or side-effectful state unless consumers use documented sequences.
- Repeated macro families are easy to confuse: `_EN` versus `_STATUS`, `_REQ` versus `_DONE`, `_FLUSH_ONLY` versus `_INVALIDATE_ONLY`, PF versus global BIF_BX, and the repeated `_1`/`_2` endpoint-function/MSI-X instances.
- Some address blocks in this slice are empty, which may be intentional generator output. Consumers should not infer missing hardware solely from the absence of field macros in this chunk.
- The start and end cut through logical register groups, so chunk-local completeness checks will report false gaps for `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL` and `BIFPLR0_1_SLOT_CAP`.

## Unresolved Cross-Chunk References

- `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL` begins before line 106924. This chunk only includes part of its shift definitions and the corresponding masks for visible fields; earlier fields such as the register comment and initial RX-control fields are in the previous chunk.
- `BIFPLR0_1_SLOT_CAP` likely continues after line 109394 only if following chunks define subsequent PCIe capability registers; this chunk contains all visible fields for slot capability but stops before any next register comment.
- The `nbio_nbif0_rcc_dev0_epf0_BIFDEC2` MSI-X vector table starts here with vectors 0-3 only. Any additional vectors, MSI-X table metadata, or related interrupt plumbing must be resolved in adjacent chunks or offset/source files.
- The PCIe configuration-space block starts at `BIFPLR0_1_VENDOR_ID` inside this range and continues past the visible `BIFPLR0_1_SLOT_CAP` group in later chunks.
- Absolute register addresses, per-instance base mapping, reset defaults, access permissions, and sequencing constraints are outside this mask header chunk and require `nbio_7_2_0_offset.h`, NBIO v7.2 driver code, and hardware documentation.


### chunk_5b0072d3c822_0046 lines 109395-111825

# Chunk Research: chunk_5b0072d3c822_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 109395-111825

## Scope

This chunk is a data-only slice of the generated NBIO 7.2.0 shift/mask header. It defines C preprocessor constants for PCIe/NBIO register bit fields, mainly for `BIFPLR0_1` PCIe root-port capability space, then crosses into the next address block `nbio_pcie0_bifplr1_cfgdecp` and begins `BIFPLR1_1` bridge/configuration fields.

The range contains no functions, structs, enums, inline helpers, or executable statements. It contributes 2,161 visible `#define` lines across 267 register-comment blocks. Each visible field normally has a paired `__SHIFT` macro and `__MASK` macro, with numeric constants using hexadecimal literals and `L` suffixes for masks.

The requested slice starts exactly at `//BIFPLR0_1_SLOT_CNTL`. The preceding `BIFPLR0_1_SLOT_CAP` masks are outside this chunk. The requested slice ends inside `BIFPLR1_1_DEVICE_CNTL` after the `RELAXED_ORD_EN__SHIFT` define; the remaining `DEVICE_CNTL` shifts and all masks are outside this chunk.

## APIs And Data Defined

The public API surface is a generated macro namespace with names of the form:

- `BIFPLR0_1_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR0_1_<REGISTER>__<FIELD>_MASK`
- `BIFPLR1_1_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR1_1_<REGISTER>__<FIELD>_MASK`

These macros are meant to be consumed with the matching register-offset header and AMD register access helpers that compose field values with masks and shifts.

Major visible `BIFPLR0_1` groups include:

- PCIe slot/root/device/link capability fields: `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, `ROOT_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot capability/control/status 2 registers.
- MSI and subsystem identity capabilities: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data registers, `SSID_CAP_LIST`, `SSID_CAP`, `MSI_MAP_CAP_LIST`, and `MSI_MAP_CAP`.
- Vendor-specific and virtual-channel capabilities: `PCIE_VENDOR_SPECIFIC_*`, `PCIE_VC_ENH_CAP_LIST`, `PCIE_PORT_VC_*`, `PCIE_VC0_RESOURCE_*`, and `PCIE_VC1_RESOURCE_*`.
- PCIe device serial number and Advanced Error Reporting: `PCIE_DEV_SERIAL_NUM_*`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, source IDs, and TLP prefix logs.
- Secondary PCIe extended capability and equalization fields: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and lane 0-15 equalization controls.
- ACS and multicast capability groups: `PCIE_ACS_*` and `PCIE_MC_*`.
- L1 PM substates: `PCIE_L1_PM_SUB_CAP_LIST`, `PCIE_L1_PM_SUB_CAP`, `PCIE_L1_PM_SUB_CNTL`, and `PCIE_L1_PM_SUB_CNTL2`.
- Downstream Port Containment and RP PIO logging: `PCIE_DPC_*`, `PCIE_RP_PIO_STATUS`, `MASK`, `SEVERITY`, `SYSERROR`, `EXCEPTION`, header logs, and prefix logs.
- ESM and data-link feature capabilities: `PCIE_ESM_*`, `DATA_LINK_FEATURE_*`, `PCIE_PHY_16GT_ENH_CAP_LIST`, 16 GT/s link status/parity/equalization fields, margining capability/status, lane 0-15 margining control/status, CCIX ESM capability/control/status, and 20 GT/s plus 25 GT/s ESM lane equalization presets.
- End-of-`BIFPLR0_1` transfer controls: `PCIE_CCIX_TRANS_CAP` and `PCIE_CCIX_TRANS_CNTL`.

The visible `BIFPLR1_1` section starts a new address block at line 111541 and covers standard PCI/PCIe bridge configuration fields through the beginning of device control:

- Basic identity and command/status registers: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, cache/latency/header/BIST fields.
- Bridge bus and window configuration: `SUB_BUS_NUMBER_LATENCY`, `IO_BASE_LIMIT`, `SECONDARY_STATUS`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, upper prefetchable base/limit, and high IO base/limit.
- Capability pointer, ROM base, interrupt line/pin, bridge control, extended bridge control, vendor capability, adapter ID, power-management capability/status-control, PCIe capability list/header, `DEVICE_CAP`, and the first few `DEVICE_CNTL` shift definitions.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time metadata for bitfield packing and extraction.

The typical consuming flow is:

1. A driver source includes this header and the matching NBIO offset/base headers for the same ASIC/IP version.
2. Code selects a symbolic register and field name, usually through token-pasting register macros or generated register tables.
3. A field value is shifted by `__SHIFT`, masked by `__MASK`, then written through an MMIO/config-space update helper; or a read value is masked and shifted back to a logical field value.
4. Hardware behavior changes in the PCIe/NBIO block, not in this header.

Because this file contains only constants, all control-flow impact is indirect. Incorrect constants can make otherwise valid driver logic test, clear, report, or program the wrong PCIe capability bit.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state fields that consumers may read or update.

Important hardware state represented here includes:

- Hotplug, slot status, root PME, PME interrupt, and root error reporting enable/status bits.
- PCIe capability 2 controls such as completion timeout, ARI, AtomicOp routing/completion, IDO, LTR, OBFF, TLP prefix handling, emergency power reduction, and FRS support.
- Link speed/equalization state for 8 GT/s, 16 GT/s, 20 GT/s, and 25 GT/s paths, including per-lane presets and parity mismatch status.
- MSI message address/data fields and MSI mapping enable/fixed/type fields.
- Advanced Error Reporting status, masks, severity, header logs, root error command/status, and error source IDs.
- ACS, multicast, virtual-channel, L1 PM substate, DPC, RP PIO, ESM, DLF, margining, CCIX, and transfer capability/control state.
- Bridge configuration and decode state in the `BIFPLR1_1` portion: command/status bits, memory/IO windows, bus numbering, interrupt routing, power-management state, and PCIe device capability/control fields.

## Dependencies

- This header depends on consumers using the matching NBIO 7.2.0 register-offset definitions; masks/shifts alone do not identify register addresses.
- It is part of the AMDGPU ASIC register-header set under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/`.
- Callers likely use AMD register helper macros that expect the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern. Any token-pasting consumer depends on exact spelling.
- PCIe/NBIO implementation code outside this chunk supplies the semantic operations: enabling/disabling PCIe features, programming link state, handling AER/DPC/error interrupts, configuring bridge windows, or exposing capability data.
- Hardware-defined PCI/PCIe capability layouts are an external dependency. This header encodes those layouts for the NBIO 7.2.0 ASIC variant but does not explain the policy for when fields should be changed.

## Risks And Invariants

- The main invariant is register-map fidelity. A wrong mask, shift, prefix, or field name can compile cleanly while targeting the wrong bit in hardware.
- `__SHIFT` and `_MASK` pairs must remain aligned. Most fields in this chunk have both, but the chunk boundary cuts `BIFPLR1_1_DEVICE_CNTL` after only five shift macros, so local pair checking must account for continuation in the next chunk.
- Some registers are reserved and intentionally expose all-reserved masks, for example `DEVICE_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, `SLOT_STATUS2`, `LINK_CAP_16GT`, and `LINK_CNTL_16GT`. Consumers should not infer safe write behavior solely from a full-width mask.
- Error-status fields may be write-1-to-clear, sticky, or interrupt-coupled in hardware. The header does not encode access type, side effects, or clearing protocol.
- Per-lane repeated blocks for equalization and margining are mechanically similar across lanes 0-15. Copy/paste or generator drift can create subtle lane-number mismatches that are hard to detect by type checking.
- Cross-speed ESM capability bitmaps encode data-rate support in dense bit positions. Treating these as ordinary scalar values instead of capability bitsets would be wrong.
- The range crosses from `BIFPLR0_1` to `BIFPLR1_1` at line 111541. Tools grouping a chunk by one prefix must handle the address-block transition.
- Numeric masks use C integer constants with `L` suffixes. Mechanical conversion to signed narrower types can break fields above bit 31 or full-width masks such as `0xFFFFFFFFL`.

## Unresolved Cross-Chunk References

- The previous chunk contains the tail of `BIFPLR0_1_SLOT_CAP`, which defines slot power-limit and physical-slot fields immediately before this range.
- The next chunk contains the rest of `BIFPLR1_1_DEVICE_CNTL`, including remaining shift fields and the mask definitions for the same register.
- Register offsets, base addresses, and address-space selectors are outside this chunk; this report only covers masks and shifts.
- Access semantics such as read-only, write-clear, sticky status, reset values, and firmware ownership are not present in this generated mask header.
- The consuming AMDGPU/NBIO code paths that decide when to program hotplug, AER, DPC, ACS, L1 substates, link equalization, CCIX/ESM, or bridge windows are outside this line range.
- The source database or generator that produced `nbio_7_2_0_sh_mask.h` is not visible here, so the authoritative reason for reserved fields and repeated lane/capability layouts remains external.


### chunk_4d65099fcc72_0047 lines 111826-114249

# Chunk Research: chunk_4d65099fcc72_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 111826-114249

## Scope

This chunk is a generated AMD NBIO 7.2.0 register bitfield header slice. It contains only C preprocessor `#define` constants for register-field shifts and masks. There are no functions, structs, enums, branches, loops, runtime reads/writes, or local include directives in this line range.

The visible macro surface is mostly for PCIe bridge/root-port configuration registers under the `BIFPLR1_1_*` prefix. Near the end, the chunk starts the next address block, `nbio_pcie0_bifplr2_cfgdecp`, and begins `BIFPLR2_1_*` PCI bridge configuration-space fields. The chunk starts in the middle of `BIFPLR1_1_DEVICE_CNTL` and ends in the middle of `BIFPLR2_1_ROM_BASE_ADDR`.

## APIs And Exported Macros

The exported API is macro-based. Each hardware register field is represented by a pair of constants:

- `...__<FIELD>__SHIFT`: bit offset of the field within the register word.
- `...__<FIELD>_MASK`: mask selecting the field bits.

Major macro groups visible in this chunk:

- `BIFPLR1_1_DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, and `ROOT_STATUS` at lines 111826-112010: PCIe device/link/slot/root capability, control, status, error enable, PME, link width/speed, hotplug, and power-management fields.
- `BIFPLR1_1_DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot v2 registers at lines 112011-112141: PCIe extended capability fields for completion timeout, ARI, atomic operations, LTR, 10-bit tags, OBFF, link speed control/status, equalization status, DRS, and reserved slot fields.
- `BIFPLR1_1_MSI_*`, `SSID_*`, and `MSI_MAP_*` at lines 112142-112191: MSI capability list, MSI message control/address/data, subsystem ID capability, and MSI mapping capability fields.
- `BIFPLR1_1_PCIE_VENDOR_SPECIFIC_*` and `PCIE_VC_*` at lines 112192-112294: vendor-specific enhanced capability headers/scratch registers plus virtual channel capability, control, status, and VC0/VC1 resource capability/control/status fields.
- `BIFPLR1_1_PCIE_DEV_SERIAL_NUM_*` and `PCIE_ADV_ERR_RPT_*` at lines 112295-112521: device serial number fields and Advanced Error Reporting fields for uncorrectable/correctable status, masks, severity, first-error pointer, ECRC control, header logs, root error command/status, source IDs, and TLP prefix logs.
- `BIFPLR1_1_PCIE_SECONDARY_*`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and `PCIE_LANE_0..15_EQUALIZATION_CNTL` at lines 112522-112680: secondary PCIe capability fields, lane error status, and per-lane equalization control with downstream/upstream port transmitter presets.
- `BIFPLR1_1_PCIE_ACS_*`, `PCIE_MC_*`, and `PCIE_L1_PM_SUB_*` at lines 112681-112816: Access Control Services capability/control, multicast capability/control/address/receive/block/overlay BAR fields, and L1 PM Substates capability/control fields.
- `BIFPLR1_1_PCIE_DPC_*` and `PCIE_RP_PIO_*` at lines 112817-112986: Downstream Port Containment capability/control/status/error source plus Root Port PIO status, mask, severity, system-error, exception, header log, and prefix log fields.
- `BIFPLR1_1_PCIE_ESM_*` at lines 112987-113420: ESM capability list/header/status/control and ESM capability bitmaps for link-rate support, calibration, lane/preset support, reach, retimer, and quick-equalization behavior.
- `BIFPLR1_1_PCIE_DLF_*`, `DATA_LINK_FEATURE_*`, `PCIE_PHY_16GT_*`, and lane 16GT equalization fields at lines 113421-113552: Data Link Feature capability/status, 16GT PHY link capability/control/status, parity mismatch status, and per-lane 16GT equalization presets.
- `BIFPLR1_1_PCIE_MARGINING_*` and `LANE_0..15_MARGINING_LANE_*` at lines 113553-113855: PCIe lane margining capability/status plus per-lane margining control/status payload fields.
- `BIFPLR1_1_PCIE_CCIX_*`, `PCIE_CCIX_ESM_*`, `ESM_LANE_0..15_EQUALIZATION_CNTL_20GT`, `ESM_LANE_0..15_EQUALIZATION_CNTL_25GT`, and `PCIE_CCIX_TRANS_*` at lines 113856-114089: CCIX capability headers, ESM support/control/status, 20GT/25GT per-lane ESM equalization presets, and CCIX optimized TLP format capability/control.
- `BIFPLR2_1_VENDOR_ID` through the first field of `BIFPLR2_1_ROM_BASE_ADDR` at lines 114092-114249: start of the next address block, covering PCI bridge config-space identity, command/status, class/revision, header/BIST, bus numbering, I/O and memory windows, prefetchable memory windows, upper base/limit halves, capability pointer, and the first ROM base-address shift.

Consumers combine these masks and shifts with register-address definitions from companion headers and with AMDGPU register helper macros or inline code that performs read/modify/write and bit extraction.

## Control Flow

There is no executable control flow in this chunk. The logical flow is declarative and follows PCIe configuration-space and enhanced-capability ordering:

1. Continue standard `BIFPLR1_1` PCIe device-control fields from the previous chunk.
2. Define device, link, slot, and root status/control fields.
3. Define PCIe capability version 2 fields, MSI/SSID/MSI-map capabilities, vendor-specific and virtual-channel capabilities.
4. Define AER, secondary PCIe capability, per-lane equalization, ACS, multicast, L1 PM substates, DPC, and Root Port PIO fields.
5. Define ESM, Data Link Feature, 16GT PHY, lane margining, CCIX, 20GT/25GT ESM equalization, and CCIX transport fields.
6. Start the next `BIFPLR2_1` bridge configuration-space address block.

Runtime sequencing is external. For example, link training, AER interrupt handling, DPC recovery, lane equalization, ESM calibration, margining, and CCIX/ESM enablement must be implemented by driver code that includes this header; this chunk only supplies symbolic bit positions.

## State Model

The represented state is hardware register state, not C memory state. Key categories exposed by this chunk include:

- PCIe device/link/root/slot state: error enable/status bits, payload/read-request sizes, relaxed ordering, no-snoop, link speed/width, link training, hotplug, PME, and slot power/indicator fields.
- Extended PCIe device state: completion-timeout behavior, ARI forwarding, atomic operation support/control, ID-based ordering, LTR, 10-bit tags, OBFF, TLP prefix support, and DRS/link status.
- Capability-list state: MSI, SSID, MSI-map, vendor-specific, VC, serial number, AER, secondary PCIe, ACS, multicast, L1 PM, DPC, ESM, DLF, 16GT PHY, margining, CCIX, and CCIX transport capability headers all expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` style fields where applicable.
- Error and containment state: AER uncorrectable/correctable status/mask/severity, root error command/status, error source IDs, TLP prefix/header logs, DPC trigger/reason/interruption bits, and Root Port PIO status/mask/severity/system-error/exception/log fields.
- Per-lane PHY/link state: lane error status, 8GT and 16GT lane equalization presets, 20GT/25GT ESM lane equalization presets, and margining control/status for lanes 0-15.
- Power and link management state: ASPM-related capabilities, L1 PM substates, common-clock and clock-power-management controls, low-power thresholds, and link status/control fields.
- Bridge-window state for the beginning of `BIFPLR2_1`: primary/secondary/subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable base/limit, and upper address halves.

Most fields are 16-bit or 32-bit masks with an `L` suffix. Some fields are single-bit booleans, while others are packed multi-bit values such as link speed, width, payload size, port number, error pointer, capability version, lane presets, timer values, and address-window fragments.

## Dependencies And Integration

This chunk has only preprocessor dependencies. It assumes normal C preprocessing and does not itself include or require a type definition.

Important integration dependencies are external:

- Companion NBIO register-offset headers must define the matching register addresses for these `BIFPLR1_1_*` and `BIFPLR2_1_*` mask/shift names.
- Driver code must apply the `SHIFT` and `MASK` pairs consistently when constructing register values or extracting fields. The header does not provide helper functions or range checks.
- Register access helpers in AMDGPU/DRM code determine access width, register aperture, ordering, locking, and whether a field is read-only, write-one-to-clear, write-one-to-set, or read/write.
- Hardware documentation or the generator input is required for reset values, legal enumerations, side effects, and reserved-bit handling.
- The capability-list `NEXT_PTR` fields imply interaction with adjacent capability definitions outside this chunk; this slice does not prove the complete capability chain.

## Risks

- The chunk begins mid-register: earlier `BIFPLR1_1_DEVICE_CNTL` field shifts before `MAX_PAYLOAD_SIZE` are outside this chunk, while the visible mask list includes fields such as `CORR_ERR_EN`, `NON_FATAL_ERR_EN`, `FATAL_ERR_EN`, `USR_REPORT_EN`, and `RELAXED_ORD_EN`.
- The chunk ends mid-register: only `BIFPLR2_1_ROM_BASE_ADDR__BASE_ADDR__SHIFT` is visible, so its mask and any remaining ROM-base fields are outside this chunk.
- These generated constants must remain mathematically consistent. A wrong mask, shift, or field name can compile cleanly but corrupt hardware programming.
- Many status registers include error or interrupt bits. Calling code must know whether writes clear status bits, set enables, or are ignored; the macro names alone do not encode write semantics.
- Reserved fields are exposed as masks in several groups. External code should not write reserved masks unless the hardware spec explicitly requires it.
- Per-lane repeated groups for lanes 0-15 are highly repetitive. Generator or copy/paste drift could affect only one lane and be hard to notice without cross-lane validation.
- Multi-bit controls such as payload size, read request size, timeout values, lane presets, ESM rates, margining payloads, and memory-window fragments require semantic validation by callers. This header only masks bit positions.
- `BIFPLR1_1` and `BIFPLR2_1` names are similar but refer to different bridge/root-port address blocks. Mixing masks across blocks in caller code would be a compile-time success if macro names exist but a hardware-programming error.

## Unresolved Cross-Chunk References

- Lines before 111826 contain the beginning of `BIFPLR1_1_DEVICE_CNTL`, including the register comment and earlier shift definitions for error enables and ordering controls.
- Lines after 114249 contain the rest of `BIFPLR2_1_ROM_BASE_ADDR` and likely the continuation of the `nbio_pcie0_bifplr2_cfgdecp` address block.
- Register address definitions for all visible fields are outside this chunk, likely in a companion offset header for NBIO 7.2.0.
- Include guards, generation metadata, and file-level comments are outside the requested range.
- Runtime users that program PCIe capabilities, AER/DPC handling, lane equalization, ESM calibration, margining, CCIX transport mode, and bridge windows are outside this header slice.
- Adjacent chunks are needed to verify that repeated per-lane groups, repeated bridge configuration blocks, and capability-chain `NEXT_PTR` values are consistent across the full generated file.


### chunk_adc3021bf901_0048 lines 114250-116668

# Chunk Research: chunk_adc3021bf901_0048

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 114250-116668

## Scope

This chunk is a generated AMD NBIO register field header segment. It contains only preprocessor constants for register bit positions and masks, using the repeated shape:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The range begins in the middle of the `BIFPLR2_1_ROM_BASE_ADDR` register definition and then covers most of the remaining `BIFPLR2_1_*` PCIe bridge/root-port configuration field masks for `addressBlock: nbio_pcie0_bifplr2_cfgdecp`. Near the end, it transitions into `addressBlock: nbio_pcie0_bifplr3_cfgdecp` and includes the first `BIFPLR3_1_*` definitions through part of `BIFPLR3_1_COMMAND`.

## APIs And Data Provided

There are no C functions, structs, enums, or runtime APIs in this chunk. The public surface is a large macro namespace consumed by AMDGPU/NBIO code that needs stable symbolic names for register field extraction, composition, and read-modify-write operations.

Main macro groups in this line range:

- Conventional PCI/PCIe bridge configuration fields for `BIFPLR2_1`, including interrupt line/pin, bridge control, vendor capability list, adapter ID, power-management capability/status/control, PCIe capability list, device capability/control/status, link capability/control/status, slot/root capability/control/status, MSI, SSID, MSI map, vendor-specific capability, virtual-channel resources, device serial number, and advanced error reporting.
- AER error/status/logging fields, including uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, source ID, and TLP prefix logs.
- Secondary PCIe extended capability fields, lane error status, and per-lane equalization controls for lanes 0-15.
- ACS capability/control, multicast capability/control/address/receive/block/overlay registers, L1 PM substate capability/control, DPC capability/control/status/error-source, and root-port PIO status/mask/severity/system-error/exception/header/prefix logs.
- ESM capability/header/status/control fields and large ESM capability registers `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, covering support/entry/exit timings, equalization phases, modified TS1/TS2 support, SKP OS, no-EI support, supported link speed encodings, and related ESM timing/behavior fields.
- Data Link Feature, PCIe 16 GT capability/control/status/parity/equalization fields, PCIe margining capability/status and per-lane margining control/status for lanes 0-15.
- CCIX capability/header/capability/status/control fields, ESM required/optional capability and control fields, per-lane ESM equalization presets at 20 GT and 25 GT for lanes 0-15, and CCIX translation capability/control fields.
- The beginning of `BIFPLR3_1` definitions: vendor ID, device ID, and a partial `COMMAND` register definition through `PARITY_ERROR_RESPONSE_MASK` at line 116668.

## Control Flow

This chunk has no executable control flow. Its effective "flow" is declarative and follows hardware register layout order:

1. Continue the tail of `BIFPLR2_1` base/bridge PCI config space.
2. Enumerate standard PCIe capabilities and extended capabilities.
3. Enumerate per-lane repeated field sets for link equalization, 16 GT equalization, margining, and CCIX/ESM equalization.
4. End `BIFPLR2_1` with CCIX transaction support/control.
5. Start the next address block, `nbio_pcie0_bifplr3_cfgdecp`, with the first PCI config fields.

Consumers are expected to combine these macros with register addresses from companion `*_d.h` headers and with common bitfield helpers. A typical use reads a register value, applies `FIELD_MASK`, and shifts by `FIELD__SHIFT`; writes usually clear a mask and OR in `(value << SHIFT) & MASK`.

## State And Semantics

The file itself stores no mutable state. The macros describe hardware-visible state in NBIO/PCIe configuration registers.

Important state categories represented here:

- Device enablement and error reporting: command bits, bridge control, device control/status, root control/status, AER status/mask/severity, DPC control/status, and PIO error classifications.
- Link configuration and negotiated state: link speed/width, ASPM/PM settings, retrain/disable bits, equalization status, secondary PCIe link controls, 16 GT status, and ESM link-speed/phase support.
- Power management: PCI PM capability/status/control and L1 PM substate capabilities and thresholds.
- Interrupt and capability discovery: interrupt line/pin, MSI capability and address/data fields, capability IDs, versions, and next pointers for standard and extended capabilities.
- Isolation and peer-to-peer behavior: ACS fields and multicast controls.
- Diagnostics/logging: AER header/prefix logs, RP PIO header/prefix logs, lane error status, parity mismatch status, and per-lane margining status.
- Lane-level training/margining/equalization: repeated lane 0-15 fields expose DSP/USP presets, receiver numbers, margin type, usage model, payload/status, and 20 GT/25 GT ESM presets.
- CCIX and ESM transport behavior: CCIX enablement, optimized TLP format support/control, ESM required/optional features, timeouts, retimer presence, and link reach target.

## Dependencies

Direct dependencies are implicit rather than expressed with `#include` in this chunk:

- Register address definitions in the matching NBIO 7.2.0 register-definition header, commonly the companion `nbio_7_2_0_d.h`.
- AMDGPU/NBIO code that includes this header for symbolic field masks when accessing NBIO PCIe registers.
- Common AMD register access and bitfield helpers/macros used elsewhere in the driver, such as read/write register wrappers and field extraction/composition helpers.
- PCI/PCIe specification semantics for capability IDs, next pointers, command/status bits, AER, ACS, DPC, L1 PM substates, lane margining, equalization, ESM, and CCIX fields.

## Risks And Edge Cases

- The range starts at line 114250 with only `BIFPLR2_1_ROM_BASE_ADDR__BASE_ADDR_MASK`; the corresponding register comment and shift macro are immediately before this chunk. Any per-register inventory should merge with the previous chunk to avoid treating this as a one-line standalone register.
- The range ends at line 116668 in the middle of `BIFPLR3_1_COMMAND`; masks for `AD_STEPPING`, `SERR_EN`, `FAST_B2B_EN`, and `INT_DIS`, plus following `BIFPLR3_1_STATUS`, are outside this chunk.
- Many repeated per-lane definitions are structurally identical but lane-numbered. Mechanical edits, generation bugs, or manual consumers can easily use a lane-N mask with a different lane-N register name; the compiler will not detect semantic lane mismatches.
- These masks use `L`-suffixed constants. Call sites should ensure the target value type is wide enough, especially for full 32-bit masks like `0xFFFFFFFFL` and high-bit masks such as `0xE0000000L` or `0xFFF00000L`.
- Reserved-bit handling is not encoded here. Consumers must not infer that unlisted bits can be modified safely; read-modify-write code should preserve reserved bits unless the hardware programming guide says otherwise.
- Capability-list `NEXT_PTR` fields describe linked capability chains. A wrong address or mask pairing can break capability traversal or expose malformed PCIe config space to higher layers.
- Error/status fields may be write-one-to-clear or have side effects at the hardware level. This header does not encode access type, reset values, or side-effect semantics.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `BIFPLR2_1_ROM_BASE_ADDR` and covers earlier `BIFPLR2_1` PCI bridge base/limit registers before line 114250.
- Next chunk: completes `BIFPLR3_1_COMMAND` and continues `BIFPLR3_1` configuration/capability masks after line 116668.
- Per-file merged research should connect these macros to the matching address definitions and any call sites that use `BIFPLR2_1_*` or `BIFPLR3_1_*` names; this chunk alone does not show those consumers.


### chunk_7fa5fdc0adaa_0049 lines 116669-119083

# Chunk Research: chunk_7fa5fdc0adaa_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 116669-119083

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header segment for the `nbio_pcie0_bifplr3_cfgdecp` address block, which starts at line 116643 just before this range. The requested lines contain 2,415 source lines: 2,168 `#define` macros and 247 register comment anchors. There are no functions, structs, enums, variables, includes, or executable statements in the chunk.

The visible range is entirely within the `BIFPLR3_1_*` PCI/PCIe register family. It starts at the tail of `BIFPLR3_1_COMMAND`, where only the final command masks are visible, then covers most of the `BIFPLR3_1` PCI bridge configuration and PCIe capability/extended-capability field map. It ends inside `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT`, before that register's mask macros appear.

## APIs And Macro Surface

The exported API is a compile-time preprocessor contract. Each hardware field is represented by constants following the AMDGPU register-helper naming convention:

- `REGISTER__FIELD__SHIFT` gives the field bit offset.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask.

The chunk's visible macro groups include:

- Tail of `BIFPLR3_1_COMMAND` masks: AD stepping, SERR, fast back-to-back, and interrupt-disable masks. The earlier shift definitions and lower command masks are in the previous chunk.
- Standard PCI bridge/header fields: `STATUS`, revision/program/class IDs, cache/latency/header/BIST, primary/secondary/subordinate bus numbers, I/O and memory base/limit windows, prefetchable memory upper/base/limit fields, ROM base, interrupt line/pin, bridge control, vendor capability, subsystem ID, and power-management capability/status/control fields.
- PCIe capability registers: capability list/header, device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, and second-generation device/link/slot capability/control/status fields.
- MSI and identification capability fields: MSI list/message control, MSI address/data registers, SSID capability, and MSI mapping capability/control.
- Vendor-specific and virtual-channel extended capabilities: vendor-specific headers/payload words, VC capability/control/status, port VC capability/control/status, and VC0/VC1 resource capability/control/status.
- Device serial number and Advanced Error Reporting fields: serial-number dwords, AER capability header, uncorrectable/correctable error status/mask/severity, AER control, TLP header logs, root error command/status, error source ID, and TLP prefix logs.
- PCIe secondary, link equalization, ACS, multicast, L1 PM substates, DPC, and root-port PIO capability groups.
- ESM-related PCIe and CCIX capability groups: `PCIE_ESM_*` capability/header/status/control and dense capability bitmaps; data-link feature and 16GT PHY/link status/equalization fields; margining enhanced capability and lane 0-15 margining control/status; CCIX capability/header/ESM control/status/required/optional capability fields.
- Per-lane equalization presets: standard PCIe equalization lane controls for lanes 0-15, 16GT lane controls for lanes 0-15, and 20GT ESM lane equalization controls from lanes 0 through the first two shift definitions of lane 11.

These macros are the field-level API consumed by register access helpers. The companion offset header provides register locations such as `regBIFPLR3_1_COMMAND`, `regBIFPLR3_1_PCIE_ESM_CAP_*`, `regBIFPLR3_1_PCIE_CCIX_*`, and `regBIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is the generated register-layout order:

1. Complete the tail of the `BIFPLR3_1_COMMAND` field masks.
2. Define PCI bridge/header configuration-space fields.
3. Define PCIe base capability fields.
4. Define PCIe extended capabilities: MSI, vendor-specific, VC, serial number, AER, secondary link/equalization, ACS, multicast, L1 PM substates, DPC, and root-port PIO.
5. Define high-speed link features: ESM capability bitmaps, data-link features, 16GT PHY/equalization, margining, CCIX ESM, and 20GT per-lane equalization presets.

Runtime behavior is external to this header. Driver code includes the header, reads or writes registers, and uses these constants with helpers such as `REG_GET_FIELD` and `REG_SET_FIELD` to isolate specific bits.

## State Represented

The chunk describes hardware register state, not software-owned storage. Visible state classes include:

- PCI bridge configuration state: command/status bits, class/revision IDs, bus numbering, memory and I/O windows, bridge control, interrupt line/pin, ROM base, and subsystem IDs.
- Power-management and MSI state: PM capability/status/control fields, MSI enable/multiple-message/64-bit capability, MSI message addresses/data, and MSI mapping controls.
- PCIe device/link/slot/root state: payload/read-request sizing, error-reporting enables, FLR support, link speed/width/training, ASPM/clock/power management controls, hot-plug and slot events, root PME and SERR controls.
- PCIe extended error state: AER correctable and uncorrectable status bits, masks, severity bits, ECRC controls, first-error pointer, root error reporting, source IDs, TLP header logs, and prefix logs.
- Link equalization and high-speed PHY state: link speed support, target speed, compliance controls, equalization completion/phase status, lane preset/hint fields, 16GT equalization presets, 20GT ESM lane DSP/USP TX presets, and CCIX/ESM data-rate selection.
- Isolation and routing features: ACS capability/control bits, virtual-channel resource controls, multicast address/receive/block/overlay fields, DPC trigger/status/error-source fields, and root-port PIO status/mask/severity/system-error/exception classes.
- Low-power and margining state: L1 PM substates, T_POWER_ON settings, margining port capability/status, and per-lane margining receiver/type/usage/payload control/status fields.

Some registers are packed aliases in PCI configuration space. For example, the offset header shows several logical field groups sharing offsets, so consumers must combine the correct register address with the correct field mask.

## Dependencies

This chunk depends on the surrounding generated AMD register infrastructure:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies the `regBIFPLR3_1_*` register offsets and base indexes. This chunk only supplies field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_sh_mask.h` with the matching offset header, making it a visible C consumer for NBIO 7.2 generated register definitions.
- AMDGPU register helper macros depend on exact generated names. A field helper can derive `BIFPLR3_1_LINK_STATUS__CURRENT_LINK_SPEED_MASK` and `BIFPLR3_1_LINK_STATUS__CURRENT_LINK_SPEED__SHIFT` only if the naming pattern remains intact.
- Hardware semantics are inherited from PCI/PCIe/CCIX concepts and AMD's register database. The header does not encode access permissions, reset values, side effects, or ordering requirements.

## Risks

- Boundary truncation risk: line 116669 starts after the `BIFPLR3_1_COMMAND` comment and shift definitions, and line 119083 stops before the `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT` masks.
- Generated-header drift risk: shifts and masks must match the ASIC register database and offset header exactly. Manual edits can silently corrupt low-level PCIe/NBIO programming.
- Register-width risk: the chunk mixes 8-bit, 16-bit, and 32-bit fields. Consumers must use the correct register width and access path for PCI config, extended capability, and MMIO-style register accesses.
- Packed-name risk: fields in mask registers naturally produce names like `..._MASK_MASK`. This is generated convention, not necessarily duplication, but text-based tooling can misclassify it.
- Reserved-bit risk: several groups define full reserved masks, such as `DEVICE_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and optional capability placeholders. Writes should preserve reserved bits unless the programming guide says otherwise.
- Dense bitmap risk: ESM capability registers enumerate many 0.1 GT/s-style data-rate bits across `PCIE_ESM_CAP_1` through `CAP_7`. A one-bit generator or transcription mismatch would report the wrong supported rate.
- Repetition risk: lane equalization and margining blocks repeat across lanes 0-15 and across 16GT/20GT groups. Copy/paste or generator drift between lanes is difficult to detect by visual review alone.
- Control/status pairing risk: many capability groups pair status, mask, severity, command, and control registers with very similar names. Using a status mask where a control bit is expected, or vice versa, can break error handling or link training.

## Unresolved Cross-Chunk References

- Previous chunk must provide the beginning of `BIFPLR3_1_COMMAND`, including its register comment, all shift definitions, and lower masks through `PARITY_ERROR_RESPONSE_MASK`.
- Earlier file context outside this chunk provides the file guard, license, and prior address blocks before `nbio_pcie0_bifplr3_cfgdecp`.
- Next chunk must complete `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT` by adding the DSP/USP 20GT preset masks, then continue lanes 12-15, the 25GT lane equalization blocks, and following CCIX transfer capability/control fields.
- Runtime call paths that actually program these `BIFPLR3_1` fields are not visible in this header chunk. The whole-file merge should connect these masks to offset-header entries and any AMDGPU PCIe/NBIO logic that reads or writes them.
- Access type, reset value, write-one-to-clear behavior, and hardware side effects cannot be proven from this generated mask header alone; those require the register database, hardware documentation, or consumer code analysis.


### chunk_4d6b44b4f8fb_0050 lines 119084-121504

# Chunk Research: chunk_4d6b44b4f8fb_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 119084-121504

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header section. It contains preprocessor constants only: no functions, structs, enums, storage objects, inline helpers, conditional compilation, or executable code.

The requested range contains 2,166 `#define` lines across 253 visible register groups. It starts inside the tail of `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT`, continues through the end of the `BIFPLR3_1` 25GT equalization and CCIX transport fields, then enters `// addressBlock: nbio_pcie0_bifplr4_cfgdecp` and covers a large portion of the `BIFPLR4_1` PCIe root/bridge configuration-space field map. It ends inside `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`.

## APIs And Data Defined

The exported API is a generated macro convention:

- `BIFPLR*_1_<REGISTER>__<FIELD>__SHIFT`: bit offset for a named register field.
- `BIFPLR*_1_<REGISTER>__<FIELD>_MASK`: field mask for extracting or preparing that field.
- Register comment markers such as `//BIFPLR4_1_LINK_STATUS` group macros by hardware register.
- The address-block marker `// addressBlock: nbio_pcie0_bifplr4_cfgdecp` identifies the following `BIFPLR4_1` fields as part of the PCIe0 BIF PLR4 config decode block.

Major field families visible in this chunk:

- Tail of `BIFPLR3_1` ESM lane equalization fields: 20GT lane 11 masks, 20GT lanes 12-15 shift/mask pairs, full 25GT lanes 0-15 shift/mask pairs, and CCIX optimized TLP format capability/control bits.
- Standard PCI/PCIe bridge configuration fields for `BIFPLR4_1`: vendor/device IDs, command/status, revision/class/header/BIST, primary/secondary/subordinate bus numbers, I/O and memory base/limit windows, prefetchable windows, ROM base, interrupt line/pin, bridge controls, capability pointers, adapter ID, power-management capability/status/control, MSI and SSID capability groups, and MSI mapping capability fields.
- PCIe capability fields: device/link/slot/root capabilities, controls, and statuses; capability version/type/slot indicators; payload/read-request sizes; error reporting enables; link speed/width, ASPM, clock, retrain, bandwidth notification, equalization, slot power, hot-plug, and root event bits.
- PCIe extended capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, L1 PM substate, DPC, RP PIO, ESM, data-link feature, 16GT PHY, and margining capability blocks.
- AER fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header and TLP prefix logs, root error command/status, and error source ID.
- Per-lane equalization fields: PCIe lane 0-15 equalization control at the generic PCIe capability level and lane 0-15 16GT equalization controls, usually with downstream/upstream TX preset fields in low/high nibbles.
- ESM fields: capability list and headers, status/control, and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7` bitmaps for supported rates from 8.0G through 28.0G in 0.1G increments, represented as dense one-bit support flags.
- Data link feature fields: local/remote DLF support bitmaps and validity/exchange-enable bits.
- 16GT PHY fields: capability-list metadata, reserved link capability/control words, 16GT equalization status, local/RTM parity mismatch status, and lane 0-15 16GT TX preset controls.
- Margining fields: capability-list metadata, port capability/status, and lane 0-15 margining control/status registers. Lane margining control/status fields repeat receiver number, margin type, usage model, and payload fields with masks `0x0007`, `0x0038`, `0x0040`, and `0xFF00`.

## Control Flow

There is no runtime control flow in this chunk. The file section has no calls, branches, loops, read-modify-write helpers, polling logic, locking, or sequencing.

The only ordering is generated register-map order:

1. Finish `BIFPLR3_1` high-speed ESM equalization and CCIX transport fields.
2. Start the `BIFPLR4_1` config decode address block with conventional PCI bridge configuration-space fields.
3. Walk through PCIe base capability, MSI/SSID, vendor-specific, VC, serial-number, and AER extended-capability fields.
4. Define secondary PCIe, per-lane equalization, ACS, multicast, L1 PM substate, DPC, RP PIO, ESM, DLF, 16GT PHY, and margining field maps.
5. End mid-register at the first four `__SHIFT` definitions for `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`.

Any actual programming order, access width, write-one-to-clear behavior, reset sequencing, timeout, or reserved-bit preservation rule must come from consumers and hardware documentation, not this header.

## State And Data Effects

This chunk has no direct state effects. It defines compile-time numeric constants only and does not read or write MMIO, allocate memory, mutate software state, or emit executable code.

The constants indirectly affect hardware state when used with register offsets and AMDGPU/NBIO register access helpers. The represented fields can control or observe:

- PCI bridge enablement, bus mastering, memory/I/O decode windows, interrupt routing, bridge errors, and power management state.
- PCIe device/link/slot/root behavior, including payload sizing, link retraining, ASPM, common clocking, equalization, hot-plug, bandwidth management, PME, and error-reporting controls.
- AER and DPC status/mask/severity/reporting state, including fatal/non-fatal/correctable errors, header logs, prefix logs, root error summaries, RP PIO masks/severity/syserror/exception controls, and source IDs.
- ACS, multicast, L1 PM substate, DLF, ESM, 16GT equalization, parity-mismatch status, and receiver margining state.
- Per-lane TX preset values for 20GT, 25GT, generic PCIe equalization, and 16GT PHY equalization. The common pattern is DSP/downstream preset in bits 3:0 and USP/upstream preset in bits 7:4.

Incorrect shift or mask use would normally compile cleanly while targeting the wrong hardware bits. Likely failures include disabled decode, bad bridge windows, broken link training/equalization, misreported or uncleared PCIe errors, incorrect DPC or RP PIO handling, unsupported ESM/DLF interpretation, or invalid margining commands/status extraction.

## Dependencies

Visible and inferred dependencies:

- This header provides field-level shifts and masks only. Corresponding register offsets are expected in adjacent generated NBIO headers, especially `nbio_7_2_0_offset.h`.
- Consumers are expected to combine these macros with AMDGPU/NBIO MMIO or config-space access helpers. This chunk does not define register addresses, instances, base addresses, read/write helpers, or field packing helpers.
- The definitions depend on an external hardware register database or generator for bit layout accuracy. Reset values, access permissions, side effects, legal encoded values, sticky-bit semantics, and reserved-bit write rules are not visible here.
- PCIe capability-chain correctness depends on adjacent offset/header definitions: `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields expose the layout, but the actual capability offsets and traversal logic are outside the range.
- Repeated lane families depend on cross-register consistency. This chunk shows many 0-15 lane patterns, but validation against all other BIFPLR instances and complete lanes requires adjacent chunks or the generator source.

## Risks And Invariants

- Boundary risk: line 119084 starts after the `__SHIFT` definitions for `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT`; only its two mask macros are in this chunk.
- Boundary risk: line 121504 stops before the mask definitions for `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`; only its shift definitions are visible.
- These macros are untyped integer constants. They provide no range checking before callers shift user or firmware values into a field.
- Many status fields are likely sticky, write-one-to-clear, read-only, or hardware-updated, but this header does not encode those access semantics. Full-register writes using masks from this file can be unsafe unless callers preserve reserved and status bits correctly.
- Several fields are broad bitmaps, especially AER masks/severities, ESM speed support bits, DLF support bits, and RP PIO status/mask/severity groups. Treating bitmap fields as scalar enums would lose information.
- Repeated lane and direction naming is easy to confuse: `DSP` versus `USP`, `CNTL` versus `STATUS`, generic equalization versus `16GT` equalization, and lane numbers 0-15 all share similar masks and shifts.
- Reserved fields are explicitly named in places, for example `LINK_CAP_16GT` and `LINK_CNTL_16GT` are all-reserved masks. Callers should not infer writability from the presence of a mask.
- PCIe capability and extended-capability fields mirror architectural concepts, but the AMD-specific block and generated names may not match generic Linux PCI struct names one-to-one.

## Unresolved Cross-Chunk References

- The complete `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT` group begins before line 119084.
- Earlier `BIFPLR3_1` ESM 20GT lane 0-10 fields and surrounding BIFPLR3 address-block context are outside this chunk.
- `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS` continues after line 121504 with its mask definitions and possibly subsequent register groups.
- Register offsets, include guards, generation metadata, base-address/instance mappings, and any accessor macros live outside the requested range.
- Legal values for presets, payload sizes, link speeds, error bits, DPC/RP PIO controls, ESM support bits, DLF support bits, and margining commands/status payloads require hardware documentation or consuming driver code.


### chunk_1afb0f851846_0051 lines 121505-123929

# Chunk Research: chunk_1afb0f851846_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 121505-123929

## Scope

This chunk is part of a generated AMD NBIO 7.2.0 ASIC register shift/mask header. It exposes preprocessor constants only; there are no functions, structs, enums, storage definitions, or executable statements.

The visible API follows the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The line window contains 2,425 source lines with 2,164 `#define` macros. The chunk starts with trailing mask definitions for `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`, covers the end of the `BIFPLR4_1` CCIX/ESM capability area, then enters `addressBlock: nbio_pcie0_bifplr5_cfgdecp` and defines the beginning of the `BIFPLR5_1` PCI/PCIe configuration-space bitfields through part of lane 8 margining status.

## API Surface

The macros are register-field APIs for low-level AMD GPU driver code that packs values into MMIO/config-space registers or decodes readback values. Consumers are expected to combine values with the matching `__SHIFT` and `_MASK` constants.

Major visible groups:

- `BIFPLR4_1` tail: trailing lane 15 margining status masks, CCIX capability/header fields, CCIX ESM required/optional capability, ESM status/control, per-lane ESM equalization presets for lanes 0-15 at 20GT and 25GT, plus `PCIE_CCIX_TRANS_CAP` and `PCIE_CCIX_TRANS_CNTL`.
- `BIFPLR5_1` conventional PCI bridge config fields: vendor/device ID, command/status, revision/class/prog-interface, cache/latency/header/BIST, subordinate bus and I/O/memory/prefetchable windows, capability pointer, ROM base address, interrupt line/pin, bridge control, and extended bridge control.
- `BIFPLR5_1` PM/MSI/SSID/MSI-map capability fields: power-management capability/status-control, MSI message control/address/data fields, SSID capability, and MSI mapping capability.
- `BIFPLR5_1` PCI Express capability fields: PCIe capability list/header, device/link/slot/root capability-control-status families, and the second-generation device/link/slot capability-control-status registers.
- `BIFPLR5_1` vendor, virtual-channel, serial-number, and AER capability fields: vendor-specific enhanced capability headers/payload, VC port/resource capability-control-status registers, device serial number DWORDs, uncorrectable/correctable AER status/mask/severity/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- `BIFPLR5_1` secondary PCIe and lane equalization fields: link control 3, lane error status, and per-lane equalization controls for lanes 0-15.
- `BIFPLR5_1` ACS, multicast, L1 PM, and DPC capability fields: access-control service capability/control, multicast capability/control/address/receive/block/overlay registers, L1 PM substate capability/control, and downstream port containment capability/control/status/error-source/RP-PIO log registers.
- `BIFPLR5_1` ESM and data-link feature fields: ESM capability list/header/status/control/capability registers 1-7, data link feature capability/status, and related enhanced capability list entries.
- `BIFPLR5_1` 16GT PHY fields: 16GT capability/control/status, parity mismatch status, and per-lane 16GT equalization presets for lanes 0-15.
- `BIFPLR5_1` margining fields: enhanced margining capability list, port capability/status, and per-lane margining control/status fields visible for lanes 0-8. Lane 8 status is incomplete at the chunk end.

## Control Flow

There is no software control flow in this chunk. The observable sequencing model is encoded as hardware bitfields:

- PCI/PCIe capability traversal fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` define linked capability structures, but traversal is performed by code outside this header.
- Command/control fields such as `IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, link controls, slot controls, root controls, ACS controls, multicast controls, DPC controls, ESM controls, and margining lane controls represent hardware state changes when written by consumers.
- Status fields such as `INT_STATUS`, `CAP_LIST`, link status, slot status, root status, AER status, DPC status, ESM status, data link feature status, parity mismatch status, and margining status provide readback points that external driver control flow may poll or decode.
- Per-lane equalization and margining groups are regular generated repetitions. The chunk itself does not provide loops or helpers over lanes; consumers must map lane numbers to the corresponding macro names or use generated register metadata elsewhere.

## State Exposed

The chunk exposes bit positions and masks for these hardware state categories:

- PCI identity and bridge routing state: IDs, revision/class codes, bus numbers, I/O and memory windows, prefetchable upper/lower ranges, ROM base, interrupt routing, and bridge control flags.
- PCI command/status state: I/O and memory access enables, bus mastering, parity/SERR controls, interrupt disable/status, capability list presence, speed capability, transaction aborts, parity errors, and detected errors.
- Power-management and MSI state: PM capability version/PME support, power state, PME enable/status, MSI enable/multi-message/64-bit/vector-mask controls, MSI address/data payload fields, and MSI map enable/fixed/base address fields.
- PCIe link/device/root/slot state: max payload, phantom functions, extended tags, error reporting enables, relaxed ordering, no-snoop, max read request size, function-level reset, link speed/width, ASPM, retraining, common clock, bandwidth management, slot power/attention/hotplug fields, root error enables, PME requestor/status, and second-generation capability/control/status fields.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, first error pointer, ECRC controls, root error command/status, requester/source IDs, TLP header logs, TLP prefix logs, DPC trigger/reason/status, and RP PIO status/mask/severity/sys-error/exception/log registers.
- Lane/link-training state: lane error status, per-lane equalization presets and coefficients, 16GT link status and parity mismatch registers, and CCIX/ESM per-lane 20GT/25GT equalization controls.
- Power and protocol extension state: L1 PM substate capabilities and timers, ACS capability/control bits, multicast windows and block masks, VC arbitration/resource controls, data link feature exchange fields, and ESM data-rate/calibration/control/capability fields.
- Margining state: port readiness/software readiness, lane receiver number, margin type, usage model, margin payload, and corresponding status readback fields.
- Reserved bits: many fields are explicitly named `RESERVED` or cover unspecified portions of standard capability layouts. These define layout masks, not necessarily safe writable fields.

## Dependencies

This header chunk has no direct includes or type dependencies. Its dependencies are implicit:

- The C preprocessor, because all APIs are macros.
- Companion NBIO register-offset headers for the actual addresses. This `_sh_mask.h` file only defines field positions and masks.
- AMD DRM/NBIO register access helpers that apply masks and shifts when reading or writing device registers/config space.
- PCI/PCIe, CCIX/ESM, AER, DPC, L1 PM, ACS, VC, MSI, and lane-margining specifications or ASIC register metadata for legal values, reset values, side effects, and write ordering.
- Adjacent chunks in the same generated file for incomplete register groups at the boundaries and for the remainder of the `BIFPLR5_1` address block after lane 8 margining status.

## Risks

- Partial boundary at the start: lines 121505-121508 contain only trailing masks for `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`; the matching section comment and shift definitions are in the previous chunk.
- Partial boundary at the end: lines 123925-123929 define only the shift fields for `BIFPLR5_1_LANE_8_MARGINING_LANE_STATUS`; its masks and later lane margining definitions continue in the next chunk.
- Width mistakes are easy because some fields are one bit, others span multi-bit ranges, and some capability fields use full 16-bit or 32-bit masks. Consumers should use the masks rather than infer widths from names.
- Reserved-bit writes are hazardous. The header exposes masks for layout completeness, but it does not indicate which reserved fields must be preserved as read-modify-write.
- Status/control semantics are not encoded. Clear-on-write, write-one-to-clear, sticky error, polling timeout, and posted-write ordering rules must be resolved outside this chunk.
- Repeated lane macros invite copy/paste errors. Equalization and margining definitions differ by lane number but otherwise have similar fields and masks.
- Generated-header drift is a risk. Similar names may exist for other NBIO/BIFPLR revisions; mixing `BIFPLR4_1`, `BIFPLR5_1`, or other ASIC revision constants can silently target the wrong register layout.

## Unresolved Cross-Chunk References

- `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`: only trailing mask definitions are visible in this chunk; the register comment and shift definitions are outside the requested range.
- `BIFPLR5_1_LANE_8_MARGINING_LANE_STATUS`: only the section comment and shift definitions are visible; mask definitions and subsequent lane margining blocks are outside the requested range.
- The rest of `addressBlock: nbio_pcie0_bifplr5_cfgdecp` continues after line 123929, so later `BIFPLR5_1` registers are not covered here.
- Register addresses, accessors, reset values, legal field enumerations, and side-effect rules are not present in this `_sh_mask.h` chunk and must be resolved from companion generated headers, hardware documentation, or driver code using these macros.


### chunk_e22313cd5277_0052 lines 123930-126354

# Chunk Research: chunk_e22313cd5277_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 123930-126354

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register shift/mask header segment. It contains only preprocessor constants, not executable C. The visible range starts in the middle of `BIFPLR5_1` PCIe margining definitions, completes several `BIFPLR5_1` CCIX/ESM capability groups, then begins `addressBlock: nbio_pcie0_bifplr6_cfgdecp` and defines many `BIFPLR6_1` PCI/PCIe config-space field masks through the first fields of lane 1 margining status.

## APIs And Data Surface

The API surface is a set of `#define` macros named with the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers are expected to use the `__SHIFT` value for bit positioning and the `_MASK` value for extraction, clearing, or setting fields in memory-mapped or config-space register values. No helper functions or typed structures are introduced in this chunk.

Major register families visible here:

- `BIFPLR5_1_LANE_9_MARGINING_LANE_CNTL` through `BIFPLR5_1_LANE_15_MARGINING_LANE_STATUS`: per-lane PCIe margining control/status fields with common fields `RECEIVER_NUMBER`, `MARGIN_TYPE`, `USAGE_MODEL`, and `MARGIN_PAYLOAD`; status variants mirror these as `*_STATUS`.
- `BIFPLR5_1_PCIE_CCIX_*`: CCIX capability list/header, ESM capability/status/control, per-lane ESM equalization controls for 20 GT/s and 25 GT/s, and CCIX optimized TLP format capability/control.
- `BIFPLR6_1_*`: a new address block for PCI bridge and PCIe config decode registers, starting with standard PCI IDs, command/status/class/header/BIST, bridge bus and memory/io windows, capability pointers, ROM, interrupt and bridge control fields.
- `BIFPLR6_1_PMI_*`, `BIFPLR6_1_PCIE_*`, `BIFPLR6_1_MSI_*`, and `BIFPLR6_1_SSID/MSI_MAP/VENDOR_SPECIFIC/VC/DEV_SERIAL_NUM` families: standard PCI power-management, PCIe, MSI, subsystem, vendor, virtual-channel, and serial-number capability fields.
- `BIFPLR6_1_PCIE_ADV_ERR_*`: AER capability, uncorrectable/correctable status, masks, severities, ECRC controls, header/TLP prefix logs, root error command/status, and error source ID fields.
- `BIFPLR6_1_PCIE_SECONDARY_*`, lane equalization, ACS, multicast, L1 PM substates, DPC, RP PIO, ESM, DLF, PHY 16 GT/s, and margining capability families.

Representative bit layouts:

- Capability-list headers generally use `CAP_ID` at bits 0-15, `CAP_VER` at 16-19, and `NEXT_PTR` at 20-31 for enhanced capabilities; legacy capability-list headers use 8-bit `CAP_ID` and `NEXT_PTR`.
- Per-lane margining controls/status use receiver number bits 0-2, margin type bits 3-5, usage model bit 6, and payload bits 8-15.
- Per-lane equalization control groups repeatedly encode downstream/DSP and upstream/USP TX preset fields in low nibbles or paired nibbles.
- `BIFPLR6_1_PCIE_ESM_CAP_1` through `CAP_7` enumerate supported ESM rates by one bit per 0.1 GT/s-like step, covering visible ranges from 8.0G through 28.0G.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which follows hardware register layout:

1. Finish `BIFPLR5_1` lane margining definitions.
2. Define `BIFPLR5_1` CCIX and ESM capability/control/equalization fields.
3. Switch to `addressBlock: nbio_pcie0_bifplr6_cfgdecp`.
4. Define `BIFPLR6_1` PCI config header and capability chains.
5. Define advanced PCIe feature blocks: AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM, DPC, RP PIO, ESM, DLF, 16 GT/s PHY, and margining.

Actual reads, writes, sequencing, locking, polling, and error handling live in driver code that includes this header or in adjacent register offset headers.

## State And Side Effects

These macros describe hardware state but do not store or mutate state themselves.

State categories represented by the fields include:

- Static identity and enumeration state: vendor/device IDs, class codes, capability IDs/versions, serial number, subsystem/vendor IDs.
- Bridge configuration state: command/status, bus numbers, I/O and memory windows, ROM base address, interrupt pins, bridge controls.
- PCIe link/device state: payload size, read request size, error-reporting enables, link speed/width/status, slot/root status, link training and equalization fields.
- Error state: AER uncorrectable/correctable status/mask/severity, header logs, TLP prefix logs, root error state, DPC and RP PIO status/mask/severity/sys-error/exception fields.
- Power-management state: PMI status/control, L1 PM substate capability/control/timing fields.
- Link training and high-speed capability state: lane equalization presets, ESM enable/status/capabilities, DLF exchange capability/status, 16 GT/s parity/equalization status.
- Margining state: port readiness/software readiness and per-lane margining request/status fields.

When used by callers, side effects depend on the target register semantics. For example, writing control bits such as link retrain, ESM enable, DPC control, error masks, or margining payload fields can change hardware behavior even though this header does not perform the access.

## Dependencies

Direct dependencies are preprocessor-only:

- Callers must include this header together with the corresponding NBIO register offset/address header that provides register addresses.
- Callers need register access helpers elsewhere in the AMDGPU DRM driver, typically read/modify/write helpers that combine these masks and shifts.
- Field semantics depend on AMD NBIO 7.2.0 hardware definitions and PCI/PCIe capability layout conventions.

There are no local includes, functions, structs, enums, or build-time feature checks in this chunk.

## Risks

- This is a generated mask header; manual edits are risky because a single incorrect bit mask or shift silently corrupts hardware register access.
- The chunk crosses register-block boundaries. A consumer or researcher reading only this chunk could miss that line 123930 begins inside lane 8/9 margining continuity from a previous chunk and line 126354 stops before lane 1 margining status masks.
- Repeated lane macros are mechanically similar. Copy/paste or generation errors can be hard to see, especially in lane numbers and DSP/USP or downstream/upstream field names.
- Several fields are control bits with hardware side effects when written by callers, including link retraining, error reporting enables, ESM controls, DPC controls, ACS controls, multicast controls, and margining payload controls.
- Reserved/full-width masks such as `0xFFFFFFFFL` expose raw register words; callers must know which bits are safe to write rather than assuming every masked bit is writable.
- The `L` suffix gives these constants C `long` type. On normal kernel targets this is expected, but callers should still avoid signed arithmetic surprises by using the established register helper patterns.

## Unresolved Cross-Chunk References

- Lines before 123930 contain the start of the `BIFPLR5_1_LANE_8_MARGINING_LANE_STATUS` block and likely lane 0-8 margining control/status definitions. This chunk only shows the end of lane 8 status and lanes 9-15.
- Earlier chunks likely define the `BIFPLR5_1` register addresses and preceding PCIe capability groups that contextualize the CCIX/ESM fields visible here.
- Lines after 126354 should complete `BIFPLR6_1_LANE_1_MARGINING_LANE_STATUS` masks and likely continue margining lane blocks for lanes 2-15 plus any remaining BIFPLR6/next-address-block definitions.
- Register access semantics, reset values, volatility, write-one-to-clear behavior, and ordering requirements are not visible in this mask-only chunk; they must be resolved from AMD register documentation or driver call sites.


### chunk_89e52d6e8f0f_0053 lines 126355-128802

# Chunk Research: chunk_89e52d6e8f0f_0053

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 126355-128802

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header section. It exports C preprocessor macros only: no functions, structs, inline helpers, storage, or executable control flow are defined here. The visible macros describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for BIF PCIe/link/margining/configuration registers.

The chunk begins in the tail of `BIFPLR6_1_LANE_1_MARGINING_LANE_STATUS` mask definitions and ends inside `BIF_CFG_DEV1_RC1_LINK_CNTL` shift definitions, so both boundaries depend on adjacent chunks for full register-group coverage.

## APIs And Register Macro Surface

- `BIFPLR6_1_LANE_1_MARGINING_LANE_STATUS` tail masks: receiver number, margin type, usage model, and margin payload status masks.
- `BIFPLR6_1_LANE_2_MARGINING_LANE_CNTL` through `BIFPLR6_1_LANE_15_MARGINING_LANE_STATUS`: per-lane margining control/status fields. Each control/status pair uses a common layout for receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload at bits 8-15.
- `BIFPLR6_1_PCIE_CCIX_*`: CCIX enhanced capability list/header/capability macros, ESM required/optional capability, ESM status, and ESM control. These expose data-rate support bits for 2.5GT, 5GT, 8GT, 16GT, 20GT, and 25GT; calibration and enable bits; timeout fields; reach/retimer fields; and capability list next-pointer fields.
- `BIFPLR6_1_ESM_LANE_[0-15]_EQUALIZATION_CNTL_20GT` and `_25GT`: per-lane ESM equalization preset macros for downstream/upstream 20GT and 25GT transmit presets. Each lane has DSP and USP preset shifts at 0 and 4 with low/high-nibble masks.
- `BIFPLR6_1_PCIE_CCIX_TRANS_CAP` and `BIFPLR6_1_PCIE_CCIX_TRANS_CNTL`: CCIX transaction-layer support and control macros for optimized TLP processing, extended formats, request capabilities, PASID/atomic op support, and ESM traffic transition control.
- `BIF_CFG_DEV0_RC1_*`: a large root-complex PCI/PCIe configuration-space macro block for address block `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`. Visible registers cover vendor/device IDs, PCI command/status/class/header/BIST/BARs, bridge bus and memory windows, interrupt/bridge controls, power management, PCIe capability, device/link/slot/root capabilities and controls, MSI/SSID/MSI map, vendor-specific and virtual-channel extended capabilities, serial number, AER status/masks/severity/log/root error reporting, secondary PCIe capability, lane equalization, ACS, DLF, 16GT PHY/link/equalization/parity, and margining capability/lane controls.
- `BIF_CFG_DEV1_RC1_*`: the beginning of the analogous root-complex configuration block for address block `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`. The visible portion covers vendor/device IDs through the early `LINK_CNTL` shift fields.

All exported symbols follow the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field lsb.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask.

Consumers are expected to combine these with register offsets from companion `*_d.h` headers or generated accessor helpers elsewhere in the AMDGPU code.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is declarative ordering:

1. Complete the remaining BIFPLR6_1 margining lane status/control macro sequence.
2. Define BIFPLR6_1 CCIX, ESM, and transaction capability fields.
3. Start a new address block for `BIF_CFG_DEV0_RC1`.
4. Enumerate DEV0 RC1 legacy PCI config, PCIe base capability, extended capability, AER, lane/equalization, 16GT, and margining fields.
5. Start the next address block for `BIF_CFG_DEV1_RC1`.
6. Enumerate DEV1 RC1 fields until the chunk boundary cuts off `BIF_CFG_DEV1_RC1_LINK_CNTL`.

Compilation effects are limited to macro availability after preprocessing.

## State And Data Model

The state represented here is hardware register state, not software-owned memory. The macros model:

- PCI/PCIe configuration identity and bridge state: vendor/device IDs, command/status, class codes, header/BIST, BARs, bus numbers, I/O and memory aperture windows, interrupt line/pin, and bridge control.
- PCI power-management state: PME support/control, power state, data select/scale, PME status, and bus power enable.
- PCIe device/link/slot/root state: payload/read request sizes, error enable/status bits, link speed/width, ASPM and clock power management, retraining, data link active, bandwidth notifications, hot-plug/slot status, root error reporting, and completion timeout controls.
- AER state: uncorrectable/correctable error status, masks, severity, header logs, TLP prefix logs, root error command/status, and error source IDs.
- Link training/equalization state: 8GT lane presets, 16GT equalization completion/phase status, parity mismatch status, and lane-specific 16GT presets.
- Margining state: port readiness, software margining ownership, per-lane receiver/margin type/usage/payload control, and matching per-lane status.
- CCIX/ESM state: CCIX capability descriptors, ESM data-rate support/status/control, calibration, timeout, reach, retimer, and per-lane 20GT/25GT presets.

Repeated lane groups use identical layouts with only the lane number and register prefix changing. This repetition is intentional and reflects hardware register replication.

## Dependencies

- The chunk depends on C preprocessor semantics and integer constant expressions. The constants use `L`-suffixed hexadecimal literals, so consumers should treat them as long integer constants.
- Companion register-address headers are required to map these masks to actual MMIO/config offsets. This chunk supplies only shifts/masks, not register addresses.
- AMDGPU/NBIO code elsewhere is expected to use standard bitfield operations such as masking, shifting, and read-modify-write around these definitions.
- Generated naming must remain synchronized with other NBIO 7.2.0 headers and any scripts that produce or validate AMD register macro names.

## Risks

- Because this file is generated-style hardware description, manual edits risk silently desynchronizing driver bit operations from hardware documentation.
- Boundary truncation in this chunk is real: line 126355 starts after the first lane-1 status shifts and line 128802 ends before all `BIF_CFG_DEV1_RC1_LINK_CNTL` masks and later DEV1 blocks. Any merged report must reconcile these groups with neighboring chunks.
- Repeated lane blocks are highly regular. Copy/paste or generation errors in a single lane's number, shift, or mask would compile cleanly but target the wrong bitfield at runtime.
- `0xFFFFFFFFL` masks and high-bit masks such as `0xFF000000L`, `0xFFF00000L`, and `0x80000000L` can interact poorly with signed `long` assumptions on unusual compilation targets, although Linux driver code normally uses fixed-width unsigned register values around these macros.
- Status/error fields may be write-one-to-clear or have side effects in the actual hardware register semantics; this header does not encode access type, reset value, or side-effect metadata.

## Unresolved Cross-Chunk References

- The full definition of `BIFPLR6_1_LANE_1_MARGINING_LANE_STATUS` begins before this chunk, so its `__SHIFT` macros and possibly earlier masks must be read from the previous chunk.
- The `BIFPLR6_1` register family likely starts well before this chunk and may include the address offsets and related lane-0/lane-1 margining fields outside this range.
- The `BIF_CFG_DEV1_RC1_LINK_CNTL` group is incomplete at the end of this chunk; masks and following DEV1 RC1 link/status/slot/root/AER/equalization/margining definitions should continue in the next chunk.
- This chunk references address blocks by comment only. The associated address definitions and any generated register index tables are outside the visible range.
- Access semantics, reset values, hardware generation provenance, and consuming driver call sites are not visible in this header chunk.


### chunk_02f597825762_0054 lines 128803-131225

# Chunk Research: chunk_02f597825762_0054

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 128803-131225

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped by generated `//<register>` comments. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this line range.

The slice covers 2,423 source lines, including 2,150 `#define` lines: 1,072 shift constants and 1,130 mask constants. It starts in the middle of `BIF_CFG_DEV1_RC1_LINK_CNTL`, continues through most of the `BIF_CFG_DEV1_RC1` PCIe/root-port capability surface, switches at line 130075 to `addressBlock: nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, then covers the beginning and middle of the analogous `BIF_CFG_DEV2_RC1` block until it ends inside `BIF_CFG_DEV2_RC1_PCIE_ACS_CAP`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU register access code and generated register helpers:

- `BIF_CFG_DEV1_RC1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV1_RC1_<REGISTER>__<FIELD>_MASK` describe bit positions and raw masks for DEV1 root-complex PCI/PCIe configuration registers.
- `BIF_CFG_DEV2_RC1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV2_RC1_<REGISTER>__<FIELD>_MASK` describe the same style of fields for the next root-complex configuration address block.
- `//BIF_CFG_*` comments name the register whose fields follow; `// addressBlock:` comments identify generated hardware address-block boundaries. These comments do not emit C symbols.

The `BIF_CFG_DEV1_RC1` portion includes:

- Tail fields for PCIe link control and full link status, slot capability/control/status, root control/capability/status, device capability/control/status 2, link capability/control/status 2, and slot 2 registers.
- MSI, subsystem ID, MSI mapping, and vendor-specific capability list/header/data fields.
- Virtual channel capability, control, status, and VC0/VC1 resource fields.
- Device serial number, Advanced Error Reporting capability, uncorrectable/correctable error status/mask/severity, AER control, header logs, root error command/status, error source ID, TLP prefix logs, secondary PCIe capability, link control 3, lane error status, and per-lane 8 GT/s equalization controls for lanes 0-15.
- Access Control Services capability/control fields.
- Data Link Feature and PCIe PHY 16 GT/s capability fields, including link 16 GT status and per-lane 16 GT equalization control for lanes 0-15.
- PCIe margining capability, port status, and per-lane margining control/status for lanes 0-15.

The `BIF_CFG_DEV2_RC1` portion restarts the same generated PCI bridge/root-port register model from basic PCI configuration fields:

- Vendor/device ID, command/status, revision/class, cache/latency/header/BIST, BARs, bus numbering, I/O and memory windows, prefetchable windows, capability pointer, ROM base, interrupt line/pin, bridge control, and extended bridge control.
- Power Management Interface capability/status-control fields.
- PCIe capability, device/link/slot/root capability-control-status fields, and device/link/slot 2 fields.
- MSI, SSID, MSI map, vendor-specific capability, virtual-channel, serial-number, and AER fields.
- PCIe header/TLP logs, root error reporting, secondary enhanced capability, link control 3, lane error status, and per-lane 8 GT/s equalization controls for lanes 0-15.
- The chunk ends after the first three `BIF_CFG_DEV2_RC1_PCIE_ACS_CAP` shift definitions; its mask definitions and later ACS fields continue outside this range.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time macro substitution. Driver code outside this header reads or writes a hardware register value, uses a `_MASK` constant to isolate or update a field, and uses the matching `__SHIFT` constant to pack or unpack the field value.

The generated layout is regular:

1. A register comment identifies the register.
2. Field `__SHIFT` macros appear in bit-position order.
3. Matching `_MASK` macros follow in the same field order.
4. A new register comment starts the next register group.

Runtime sequencing is implied by the hardware features represented here, not implemented here. External code may use these fields while programming PCI bridge windows, enabling PCI command bits, configuring PCIe link state, enabling MSI or PME, managing hotplug/slot interrupts, setting AER masks and severities, reading error logs, applying ACS controls, configuring virtual channels, training/equalizing PCIe lanes, or running PCIe margining.

## State And Data Semantics

This header owns no mutable software state. The state described by the macros lives in NBIO PCI/PCIe configuration registers for AMD GPU root-complex devices.

Important state domains visible in this chunk include:

- PCI command/status state: I/O, memory, bus-master, parity, SERR, interrupt-disable, capability-list, error, and transaction status bits.
- PCI bridge aperture state: bus-number routing, I/O base/limit, memory base/limit, prefetchable memory windows, ROM base, and bridge-control behavior.
- PCIe device/link/slot/root state: max payload/read request sizes, error enables, relaxed ordering, no-snoop, link speeds/widths, retraining, ASPM-like power controls, slot hotplug status, PME request/status, CRS visibility, and link bandwidth notifications.
- Interrupt and identity state: MSI capability/control/address/data fields, subsystem ID capability, interrupt line/pin, MSI mapping, vendor-specific capability metadata, and device serial number words.
- Advanced error reporting state: uncorrectable and correctable status bits, masks, severity selection, ECRC controls, multiple header/TLP prefix logs, root error command/status, and source IDs.
- PCIe feature-extension state: virtual channels, ACS source/translation/P2P controls, data link feature exchange, secondary enhanced capability, 8 GT/s equalization presets, 16 GT/s PHY/equalization/parity status, and PCIe margining lane controls/status.

Many fields represent status, sticky status, write-enable controls, masks, capability constants, or write-one-to-clear style error bits. This chunk does not encode access mode, reset value, side effects, legal values, or sequencing constraints; those must come from generated register address headers, AMDGPU call sites, and hardware documentation.

## Dependencies

The direct language dependency is only the C preprocessor. The constants become useful when paired with:

- The matching NBIO 7.2.0 register address header that defines offsets or indexed addresses for `BIF_CFG_DEV1_RC1_*` and `BIF_CFG_DEV2_RC1_*` registers.
- AMDGPU/SOC15/NBIO register access helpers that read and write PCIe configuration or NBIO register spaces.
- Generic bitfield helper patterns that combine `FIELD_MASK`, `FIELD_SHIFT`, `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32`, `RREG32`, or AMDGPU-local equivalents.
- PCI/PCIe architectural semantics for capabilities, bridge registers, AER, MSI, VC, ACS, lane equalization, 16 GT/s PHY controls, and lane margining.

This chunk depends structurally on neighboring chunks because the source file is a single generated header with long repeated device blocks. The macro names here assume that register names, address macros, and matching masks in adjacent line ranges remain consistent.

## Risks

- The chunk starts mid-register. `BIF_CFG_DEV1_RC1_LINK_CNTL` shift definitions for earlier fields and its register marker are above line 128803, so a reader of this slice alone sees only the last two shift macros and all visible masks.
- The chunk ends mid-register. `BIF_CFG_DEV2_RC1_PCIE_ACS_CAP` continues after line 131225, so this slice only contains the first three ACS capability shift definitions and not their masks or remaining ACS fields.
- DEV1 and DEV2 blocks are highly repetitive and differ mainly by macro prefix and address block. C macros provide no type safety, so code can accidentally combine a DEV1 mask with a DEV2 register address or use a field from a similar-looking register generation.
- Error status, mask, and severity fields are adjacent in the macro namespace. AER code must not confuse status-clearing masks with enable/mask/severity programming masks.
- Bridge aperture and command fields are security- and routing-sensitive. Incorrect base/limit, bus-number, memory-enable, I/O-enable, or bus-master programming can expose the wrong address ranges or break downstream enumeration.
- Link training, equalization, 16 GT/s PHY, and margining controls are timing-sensitive. Writing fields out of the required hardware sequence can produce link instability or false diagnostics.
- Slot, PME, MSI, and root error interrupt fields can affect interrupt delivery. Incorrect masking or enable sequencing can lose events or create interrupt storms.
- Capability-list `NEXT_PTR` fields and enhanced capability IDs are static layout metadata; treating them as writable control fields would be a misuse unless the hardware explicitly supports it.
- The masks expose bit positions but do not convey reserved-bit requirements. Read/modify/write call sites must preserve reserved bits according to the hardware access rules.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIF_CFG_DEV1_RC1_LINK_CNTL`, including the register comment and the earlier field shift definitions, is above line 128803.
- Next chunk: the rest of `BIF_CFG_DEV2_RC1_PCIE_ACS_CAP`, its masks, likely `BIF_CFG_DEV2_RC1_PCIE_ACS_CNTL`, and any later DEV2 capabilities continue after line 131225.
- Earlier chunks define the start of the `BIF_CFG_DEV1_RC1` block and likely the DEV0/DEV1 base PCI configuration registers needed to compare the full generated repetition across devices.
- Later chunks are needed to confirm whether DEV2 receives the same DLF, 16 GT/s PHY, and margining capability groups visible for DEV1 in this chunk.
- Register address macros are outside this mask header slice; without them, this report cannot map fields to register offsets or identify direct versus indirect access paths.
- Runtime users and sequencing are outside this chunk. AER clearing, MSI setup, bridge-window programming, link training/equalization, ACS enablement, and margining flows must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.


### chunk_353ca17346a9_0055 lines 131226-133680

# Chunk Research: chunk_353ca17346a9_0055

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 131226-133680

## Scope

This chunk is a generated-style NBIO 7.2.0 register bitfield header slice. It contains C preprocessor constants only: 2,116 `#define` entries and register/address-block comments, with no functions, structs, enums, executable statements, include directives, or include-guard boundaries visible in this range.

The exported macro convention is the standard AMD register-header contract: `REGISTER__FIELD__SHIFT` gives the low bit position and `REGISTER__FIELD_MASK` gives the field mask. Consumers combine these masks and shifts with register address macros from `nbio_7_2_0_offset.h` and with AMDGPU register access helpers.

## APIs And Data Defined

The chunk starts in the middle of the `BIF_CFG_DEV2_RC1_PCIE_ACS_CAP` definitions and completes a DEV2 RC1 PCIe capability section:

- ACS capability/control fields for source validation, translation blocking, peer-to-peer redirect/egress control, upstream forwarding, direct translated P2P, and egress vector size.
- Data Link Feature capability/status fields and DLF enhanced capability-list headers.
- PCIe 16GT PHY capability-list headers, 16GT link status bits, local/RTM parity mismatch status fields, and lane 0-15 16GT equalization preset fields.
- PCIe margining capability/status fields and per-lane margining control/status fields for lanes 0-15.

At line 131689 the chunk switches to address block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` and defines a large `BIF_CFG_DEV0_EPF0_1_*` endpoint/function configuration-space API:

- Standard PCI configuration header fields: vendor/device IDs, command/status bits, revision/class fields, cache/latency/header/BIST, BAR1-BAR6, ROM base, capability pointer, interrupt line/pin, and timing fields.
- Power management and PCIe base capability fields: PM capability/status-control, PCIe capability header, device/link capability/control/status registers, device/link capability 2 and control/status 2.
- MSI and MSI-X fields: capability-list headers, MSI message control/address/data/mask/pending fields, 64-bit MSI variants, MSI-X table size/enable/function mask, table BIR/offset, and PBA BIR/offset.
- Vendor-specific and virtual-channel fields: VSEC headers/scratch registers, VC port capability/control/status, VC0 and VC1 resource capability/control/status, and traffic-class-to-VC mappings.
- PCIe extended capabilities: device serial number, Advanced Error Reporting uncorrectable/correctable status/mask/severity, AER capability/control, header/TLP prefix logs, resizable BAR capability/control for BAR1-BAR6, power budget, Dynamic Power Allocation, secondary PCIe capability, 8GT lane equalization, ACS, ATS, Page Request Interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, DLF, 16GT PHY, margining, VF resizable BAR, and GPUIOV VSEC fields.
- Virtualization/GPUIOV fields near the end: SR-IOV VF enable/count/page/BAR controls, VF resizable BAR1-BAR6 controls, GPUIOV VSEC header, SR-IOV shadow `VF_EN` and `VF_NUM`, and GPUIOV interrupt-enable bits for GFX, UVD, UVD1, VCE, and HVVM mailbox events.

Many register families are intentionally repeated by instance number. The lane equalization and lane margining blocks cover lanes 0-15; BAR and VF BAR blocks cover BAR1-BAR6; DPA substate power allocation covers substates 0-7; log and multicast address/receive/block registers appear as numbered pairs or groups. These suffixes are part of the macro API and are likely consumed through token-pasting or generated tables.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in the generated header, mirroring PCI configuration-space capability layout and address-block progression.

Typical consuming flow is indirect:

1. A NBIO implementation includes `nbio_7_2_0_offset.h` for register addresses and this `nbio_7_2_0_sh_mask.h` file for field encodings.
2. Driver code uses AMDGPU register helpers or direct mask/shift expressions to construct or decode register values.
3. The values are written to or read from NBIO/PCIe configuration registers.

Within this chunk, the semantic flow follows hardware feature negotiation and control areas rather than software branches: standard config-space identification and command/status, PM/PCIe/MSI/MSI-X capability handling, AER/error reporting, BAR sizing, power-budget/DPA controls, link equalization and margining, address translation and process-address features, SR-IOV/VF controls, and GPUIOV interrupt enables.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state that is mutable elsewhere:

- PCI command/status fields can enable I/O, memory, bus mastering, SERR, parity response, and interrupt disable behavior.
- Device/link capability and control fields govern payload/read request sizes, FLR initiation, relaxed ordering, no-snoop, link retraining/disable, ASPM/clock power management, target link speed, compliance entry, equalization status, DRS, and RTM presence.
- MSI/MSI-X fields describe interrupt message addresses/data/masks, pending bits, table sizing, and table/PBA BAR offsets.
- AER fields expose uncorrectable and correctable error status/mask/severity bits plus header and TLP-prefix logs.
- ACS/ATS/PRI/PASID/multicast/SR-IOV fields describe isolation, address translation, page request, process address space, multicast, virtual function, and migration controls.
- Resizable BAR, VF resizable BAR, power budget, and DPA fields describe negotiated memory aperture sizing and power-allocation data.
- 8GT/16GT equalization and margining fields describe per-lane PHY tuning/status and test payload controls.
- GPUIOV interrupt-enable fields gate virtualization-related GFX/UVD/UVD1/VCE completion, hang, FLR-needed, VM-busy, and hypervisor mailbox interrupts.

Because these are compile-time constants, local failures are not memory-safety bugs in this header. The practical effect of an incorrect constant is hardware misprogramming or mis-decoding in consumers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies matching register address and base-index macros. Examples for registers visible in this chunk include `regBIF_CFG_DEV2_RC1_PCIE_ACS_CNTL`, `regBIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL`, and `regBIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE`.
- AMDGPU register helper macros outside this chunk depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling pattern.
- Similar generated definitions exist in other NBIO generations such as `nbio_2_3_sh_mask.h`, `nbio_4_3_0_sh_mask.h`, `nbio_6_1_sh_mask.h`, and `nbio_7_7_0_sh_mask.h`; they are useful for comparison but are not substitutes for NBIO 7.2.0 values.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can silently set, clear, or interpret the wrong hardware bit in PCIe/NBIO configuration space.
- Macro names are API surface. Renaming a register, field, instance suffix, or `SHIFT`/`MASK` suffix can break token-pasting consumers even if the numeric value is unchanged.
- Repeated lane, BAR, DPA, VC, MSI, and VF blocks must remain aligned by instance number. Copy/paste drift across lane 0-15 or BAR1-BAR6 would compile but target the wrong hardware field.
- Several fields are full-width or high-bit masks such as message address/data, AER logs, BAR size-supported fields, and capability `NEXT_PTR` fields. Consumers must not assume every macro is a narrow boolean flag.
- Some registers describe high-risk controls: FLR initiation, bus mastering, SR-IOV enablement, ATS/PRI/PASID, ACS isolation, MSI/MSI-X interrupt delivery, AER severity/masks, and GPUIOV interrupt enablement. Incorrect values can affect device isolation, virtualization behavior, link stability, interrupt delivery, or error handling.
- This file is generated hardware contract data. Manual edits risk divergence from the authoritative register database and from the matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `BIF_CFG_DEV2_RC1_PCIE_ACS_CAP` comment and its first three shift definitions. This chunk begins at `P2P_COMPLETION_REDIRECT__SHIFT`, so a complete ACS capability block requires the previous chunk.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE` with `HVVM_MAILBOX_RCV_VALID_INTR_EN_MASK` at line 133681, then continue into the corresponding GPUIOV interrupt-status register. This chunk ends one mask before that enable register is complete.
- The file's include guard, earlier NBIO address blocks, later NBIO/GPUIOV fields, closing `#endif`, and generated provenance are outside this range.
- Absolute register addresses and base indices are outside this file in `nbio_7_2_0_offset.h`; this chunk only exposes field encodings.
- Default/reset values are not visible here and would need the matching NBIO default header(s) or hardware documentation.
- The exact runtime call sites that program each visible field are outside this chunk. The local search confirms the NBIO 7.2 implementation includes the header, but this chunk alone does not show which fields are actively read or written by driver code.


### chunk_5b208574c9a3_0056 lines 133681-136126

# Chunk Research: chunk_5b208574c9a3_0056

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 133681-136126

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 shift/mask header. It defines C preprocessor constants for register bit fields in AMD NBIO PCIe/SR-IOV/GPU IOV configuration space. The range is data-only: it contains no functions, structs, enums, inline helpers, or executable statements.

The chunk starts inside the `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE` register, with only the `HVVM_MAILBOX_RCV_VALID_INTR_EN_MASK` line visible from that previous group. It then covers the rest of the visible EPF0 GPUIOV field definitions, transitions at line 134157 to `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, and covers a large portion of EPF1 PCI configuration and extended capability fields. It ends mid-register inside `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE`, after the `VCE_CMD_COMPLETE_INTR_EN__SHIFT` definition and before the rest of that register's shift and mask macros.

## APIs And Data Defined

- The public API surface is a set of generated `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give the bit position for a field. `MASK` constants give the field bitmask, usually with an `L` suffix.
- The macros are consumed together with generated NBIO offset headers and register access helpers. This chunk supplies field extraction/update metadata, not register addresses.
- Lines 133681-136126 contain 2,446 source lines and 2,092 `#define` directives.

Major visible EPF0 GPUIOV groups include:

- GPUIOV interrupt status for GFX, UVD, UVD1, VCE, and HVVM mailbox events. The status bits mirror command-complete, hang self-recovered, hang-needs-FLR, VM-busy-transition, mailbox transmit-ack, and mailbox receive-valid signals.
- GPUIOV reset control with `SOFT_PF_FLR`.
- HVVM mailbox DW0-DW2. DW0 carries selected VF index, transmit message data/valid, receive message data, and receive ack. DW1 encodes transmit-ack and receive-valid bits for VF0-VF15. DW2 encodes the same for VF16-VF30 plus PF transmit-ack and receive-valid.
- GPUIOV context, total framebuffer, offsets, region selection, and P2P-over-XGMI enable fields.
- Per-VF framebuffer assignment registers for VF0 through VF30, each exposing `VF*_FB_OFFSET` and `VF*_FB_SIZE` fields.
- Scheduler dwords for UVD, VCE, GFX, and UVD1. Each scheduler block has DW0-DW8 fields represented here as full-width `VF_SELECT` masks.

Major visible EPF1 groups include:

- Standard PCI configuration fields: vendor/device ID, command/status, revision/interface/class codes, cache line, latency, header, BIST, BAR1-BAR6, ROM BAR, capability pointer, interrupt line/pin, and adapter/vendor capability fields.
- Power management capability and status/control fields, including PME support, D-state state, data select/scale, PME enable/status, and bus-power-clock control bits.
- PCIe capability, device capability/control/status, link capability/control/status, and PCIe capability 2/control 2/status 2/link 2 fields.
- MSI and MSI-X capability fields, including message control, address/data, mask/pending, table, and PBA metadata.
- PCIe vendor-specific, virtual channel, device serial number, advanced error reporting, header log, and TLP prefix log fields.
- Resizable BAR fields for PF BAR1-BAR6 and VF BAR1-BAR6.
- Power budget, dynamic power allocation, secondary PCIe capability, lane equalization, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, PCIe 16GT PHY, and PCIe lane margining fields.
- EPF1 GPUIOV enhanced capability/header/SR-IOV-shadow fields and the beginning of its GPUIOV interrupt-enable bit definitions.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time macro expansion by code that reads, writes, or modifies NBIO registers.

Typical consuming flow:

1. An NBIO implementation includes `nbio_7_2_0_sh_mask.h` with the matching NBIO offset header.
2. Register helper macros paste a register and field name into the generated `__SHIFT` and `MASK` constants.
3. The helper reads a register value, isolates a field with the mask and shift, or updates a field by clearing the mask and inserting a shifted value.
4. The resulting value is written back through MMIO/SMN/PCI configuration register access paths.

Incorrect constants in this chunk can therefore change runtime behavior indirectly by making otherwise-correct driver code test, set, clear, or preserve the wrong bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state fields in NBIO PCIe configuration and GPUIOV registers.
- State affected by consumers includes GPUIOV interrupt enable/status handling, PF/VF mailbox handshakes, PF function-level reset control, VF framebuffer partitioning, per-engine scheduler selection, PCI command/status bits, PCIe link and device capability state, MSI/MSI-X programming, AER status/masks/severity, ACS/ATS/PASID/page-request controls, SR-IOV VF enumeration and BAR sizing, PCIe 16GT/link margining state, and EPF1 GPUIOV enable/shadow state.
- Many visible fields are status or capability bits that consumers should read or report. Others are control fields that consumers may write, including command bits, interrupt enables, reset bits, SR-IOV controls, ACS/ATS/PASID controls, BAR sizing controls, and mailbox acknowledgements.
- Several field layouts repeat by instance: VF mailbox bits advance by two bits per VF, VF framebuffer fields repeat for VF0-VF30, PCIe lane equalization and margining fields repeat for lanes 0-15, and BAR/VF-BAR capability-control pairs repeat for BAR1-BAR6.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header directly.
- The matching offset/address definitions are in the NBIO 7.2.0 offset header for the same generated register namespace. This chunk only supplies masks and shifts.
- Related generated default-value headers, such as NBIO default headers, define reset/default values for similar register names; those defaults are outside this chunk.
- Runtime access depends on AMDGPU NBIO, SMN, PCI configuration, and register helper code that combines register offsets with these field constants.
- The visible PCIe fields also depend on PCIe architectural semantics outside this file: SR-IOV, MSI/MSI-X, AER, ACS, ATS, PASID, DPA, LTR, ARI, TPH, DLF, 16GT PHY, margining, and resizable BAR behavior are defined by the hardware/PCIe contract, while this header only encodes bit positions and masks for this ASIC.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any changed shift or mask can silently alter the wrong hardware bit while preserving compilation.
- `__SHIFT` and `MASK` macros must remain paired by exact generated name. Token-pasting helpers depend on the register and field spelling, including EPF instance, lane number, VF number, BAR number, and status/control suffix.
- The requested range starts mid-register. A chunk-local validator will see the final EPF0 GPUIOV interrupt-enable mask without the corresponding visible shift or earlier masks from the same register.
- The requested range ends mid-register. The EPF1 GPUIOV interrupt-enable group has visible shift macros only through `VCE_CMD_COMPLETE_INTR_EN__SHIFT`; later shifts and masks are outside this chunk.
- Repeated field patterns must not be collapsed manually. Similar-looking VF, lane, BAR, scheduler, and error-reporting macros encode distinct hardware fields.
- Full-width masks such as scheduler `VF_SELECT_MASK 0xFFFFFFFFL` are intentional data fields, not missing subfield decompositions.
- Some masks are narrower than 32 bits because the corresponding register field is part of PCI configuration layout rather than an ordinary 32-bit MMIO field. Width changes can break PCI config-space behavior.
- This generated header is not a standalone semantic source of truth for write safety. Some fields are read-only capability/status bits, some are write-one-to-clear style status bits, and some are writable controls; the macro names alone do not fully encode those access rules.

## Unresolved Cross-Chunk References

- Lines before 133681 contain the beginning of `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE`, including its register comment, earlier shift definitions, and earlier masks.
- Lines after 136126 contain the remainder of `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE`, likely including the remaining VCE/HVVM interrupt-enable shifts and all masks for that EPF1 register.
- Offset macros for the registers named here are outside this chunk; absolute register addresses cannot be resolved from this report alone.
- Runtime readers/writers and access-type rules are outside this generated field header, mainly in AMDGPU NBIO and PCI/SR-IOV handling code.
- Hardware-generator provenance is not visible here, so the source database that justifies field ordering, reserved gaps, repeated patterns, and access permissions remains external.


### chunk_b98cd954c8e0_0057 lines 136127-138578

# Chunk Research: chunk_b98cd954c8e0_0057

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 136127-138578

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, includes, executable statements, or include-guard boundaries are visible in this range.

The range contains 2,108 `#define` entries and 340 register/address-block comment markers. The visible generated API shape is:

- `REGISTER__FIELD__SHIFT` for a field's low bit position.
- `REGISTER__FIELD_MASK` for the field's packed bit mask.

The chunk begins in the middle of `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE` and ends in the middle of `BIF_CFG_DEV0_EPF3_1_PCIE_UNCORR_ERR_SEVERITY`, so both boundaries depend on adjacent chunks for complete register definitions.

## APIs And Data Defined

The public surface is the macro namespace consumed by AMDGPU/NBIO PCIe configuration code and any generated register helpers. The major visible register families are:

- Tail of `BIF_CFG_DEV0_EPF1_1` GPU IOV vendor-specific capability fields: interrupt enable/status bits for GFX, UVD, UVD1, VCE, and HVVM mailbox events; PF FLR reset control; HVVM mailbox DW0-DW2 fields; GPU IOV context, total framebuffer, offsets, region, and P2P-over-XGMI enable fields.
- Per-VF framebuffer allocation fields for `VF0_FB` through `VF30_FB`, each carrying `OFFSET` and `SIZE` field masks/shifts.
- Scheduler data-word registers for `UVDSCH_DW0` through `DW8`, `VCESCH_DW0` through `DW8`, `GFXSCH_DW0` through `DW8`, and `UVD1SCH_DW0` through `DW8`; these are full 32-bit scheduler payload fields.
- The `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` block, defining standard PCI/PCIe endpoint-function config fields for `BIF_CFG_DEV0_EPF2_1`: vendor/device IDs, command/status, class/revision/header/BIST, BARs, ROM, capability pointer, interrupts, vendor capability, adapter ID, power-management capability/status, USB legacy-related fields, base PCIe capability registers, device/link capability/control/status registers, MSI/MSI-X capability fields, vendor-specific scratch fields, AER status/mask/severity/capability/header logs/prefix logs, BAR enhanced capability fields, power-budgeting, dynamic power allocation, ACS, PASID, ARI, TPH requester capability/control, and `TPH_ST_TABLE_0` through `TPH_ST_TABLE_63`.
- The `addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` block, beginning the equivalent `BIF_CFG_DEV0_EPF3_1` endpoint-function config field set. This chunk covers EPF3 standard config header fields, power management, PCIe device/link capability fields, MSI/MSI-X, vendor-specific capability fields, and AER uncorrectable error status/mask plus the first part of uncorrectable error severity.

Several register groups intentionally repeat with numeric suffixes for VF index, scheduler data word, BAR number, TPH steering-table entry, or endpoint function. Those suffixes are part of the API contract because downstream code may reference exact macro names or build them through generated tables.

## Control Flow

There is no runtime control flow in this chunk. All behavior is indirect through macro expansion in consumers.

Typical consuming flow:

1. A C file includes the matching NBIO 7.2.0 offset header for register addresses and this shift/mask header for field layout.
2. Driver code reads a PCIe config/MMIO register or builds a value for write.
3. The relevant `__SHIFT` and `_MASK` macros are used to isolate, encode, clear, or test individual bits.

The visible fields can influence downstream control flow in PCIe enumeration, SR-IOV/GPU IOV setup, virtual-function framebuffer partitioning, mailbox handshakes, interrupt routing, reset handling, MSI/MSI-X setup, error reporting, BAR management, ACS/PASID/ARI/TPH negotiation, and power-management decisions. None of those algorithms are implemented in this header.

## State And Data Effects

This file slice defines no mutable software state and performs no IO. The represented state is hardware configuration state:

- GPU IOV interrupt enable/status and reset-control bits describe virtualization events and PF reset requests.
- HVVM mailbox and mailbox-status fields describe PF/VF message payload, valid, ack, transmit-ack, and receive-valid state across VF0-VF30 plus PF-related bits in DW2.
- GPU IOV framebuffer fields describe total framebuffer, per-VF offsets, and per-VF sizes.
- Scheduler DW registers expose opaque 32-bit scheduling payloads for UVD, UVD1, VCE, and GFX partitions.
- EPF2/EPF3 PCIe config fields describe standard endpoint identity, command/status, BARs, power management, link/device capability and control, MSI/MSI-X tables, AER status/mask/severity/log state, enhanced BAR capability, DPA, ACS, PASID, ARI, and TPH requester tables.

Incorrect values here would not corrupt memory locally, but they can cause consumers to program or decode the wrong hardware bits. That can silently change interrupt enables, mailbox state, VF memory partitioning, PCIe link behavior, error masking/severity, or capability negotiation.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_sh_mask.h`; this is the direct NBIO 7.2.0 C consumer found in the inspected tree.
- The matching address/offset definitions live outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. This shift/mask slice cannot be used to access hardware without those register address constants.
- Consumers depend on AMDGPU register-access helpers and generated register naming conventions that pair `cfgBIF_CFG_DEV0_EPF*_1_*` address symbols with these field layout macros.
- Hardware semantics come from AMD NBIO/PCIe/SR-IOV specifications or the generated register database. This header does not encode legal enum values, reset values, access width, write-one-to-clear behavior, lock ordering, polling rules, or firmware ownership.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any changed shift or mask can compile cleanly while targeting the wrong PCIe, GPU IOV, mailbox, MSI, or AER bit.
- Macro spelling is API. Endpoint-function suffixes (`EPF1_1`, `EPF2_1`, `EPF3_1`), VF numbers, BAR numbers, scheduler DW numbers, and TPH table indices must remain exact.
- Parallel status/mask/severity families are easy to confuse. `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, and `PCIE_UNCORR_ERR_SEVERITY` carry similar field names but have distinct hardware effects.
- Some generated names legitimately end in `_MASK_MASK` when both the register/field name and generated suffix contain `MASK`; this is expected and should not be "cleaned up" manually.
- Full-register fields such as scheduler DW payloads, MSI masks/pending bits, header logs, prefix logs, and scratch registers must not be treated as narrow bitfields by consumers.
- The chunk includes repeated EPF2 and EPF3 layouts. Copy/paste or generation drift affecting only one endpoint function can create hard-to-spot asymmetry.
- Manual edits risk divergence from the authoritative ASIC register source and from the companion offset header.

## Unresolved Cross-Chunk References

- The start boundary is mid-register. Lines before 136127 contain the `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE` comment and earlier GFX/UVD/UVD1/VCE shift definitions through `VCE_CMD_COMPLETE_INTR_EN`.
- Earlier chunks define the preceding `EPF1_1` PCIe/SR-IOV/VF resize-BAR fields and the GPU IOV capability/header/SR-IOV shadow registers that lead into this chunk.
- The chunk ends mid-register at `BIF_CFG_DEV0_EPF3_1_PCIE_UNCORR_ERR_SEVERITY`. Lines after 138578 provide the remaining severity shift definitions for TLP-prefix and poisoned-TLP egress fields, all corresponding severity masks, and then continue into EPF3 correctable error status/mask.
- Runtime call sites that decide when to program GPU IOV, HVVM mailbox, per-VF framebuffer, AER, ACS, PASID, ARI, DPA, or TPH fields are outside this source range. This chunk only proves that the field macros are available to consumers.
- Absolute offsets, access paths, and any per-field access restrictions must be resolved from `nbio_7_2_0_offset.h`, generated register metadata, and the NBIO 7.2.0 hardware documentation.


### chunk_b0233dd1ccb4_0058 lines 138579-141068

# Chunk Research: chunk_b0233dd1ccb4_0058

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 138579-141068

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.2.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or runtime initialization.

The visible range starts inside `BIF_CFG_DEV0_EPF3_1_PCIE_UNCORR_ERR_SEVERITY`, continues through the end of the `BIF_CFG_DEV0_EPF3_1` PCIe capability/extended-capability field definitions, includes a complete `BIF_CFG_DEV0_EPF4_1` endpoint-function register-field block, and then includes the beginning of the `BIF_CFG_DEV0_EPF5_1` block through `MSI_MASK_64`. The range contains 2,120 visible `#define` lines, split into 1,053 `__SHIFT` macros and 1,067 `_MASK` macros across about 365 register/comment groups.

## APIs And Data Defined

The API surface is a generated macro namespace for extracting or composing NBIO PCI configuration register fields. Macro names have the shape:

- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>_MASK`

The chunk defines field positions and masks for three endpoint-function prefixes:

- `BIF_CFG_DEV0_EPF3_1`: starts mid advanced-error-reporting severity fields, then covers corrected-error status/mask, AER control/header/TLP-prefix logs, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, TPH requester capability/control, and all visible TPH steering-table entries 0-63.
- `BIF_CFG_DEV0_EPF4_1`: a complete endpoint-function block for standard PCI config fields and PCIe capabilities. It includes vendor/device ID, command/status, class/revision, BARs, ROM, capability pointers, interrupt fields, vendor capability, power management, PCIe device/link capabilities and controls, MSI/MSI-X, vendor-specific extended capability, AER, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, TPH requester, and TPH steering-table entries 0-63.
- `BIF_CFG_DEV0_EPF5_1`: the start of the next endpoint-function block, covering standard PCI config fields through PCIe device/link capability/control/status, second-generation device/link capability/control/status, and MSI fields through `MSI_MASK_64`.

Important field families visible in the chunk include:

- PCI command/status controls such as `IOEN_DN`, `MEMEN_DN`, `BUS_MASTER_EN`, parity/error status, capability-list support, and interrupt status.
- PCIe device/link controls such as payload size, read request size, relaxed ordering, no-snoop, FLR initiation, current/target link speed, negotiated width, retrain/link disable, ASPM/PM control, equalization status, DRS and crosslink-related fields.
- Interrupt delivery metadata for MSI/MSI-X: MSI enable and multiple-message fields, 64-bit capability, message address/data, mask and pending registers, MSI-X table/PBA BIR and offset fields.
- Advanced Error Reporting fields for uncorrectable/correctable status, masks, severity, first-error pointer, ECRC controls, header logs, and TLP-prefix logs.
- Extended capabilities for BAR sizing/control, power budget data, dynamic power allocation substates, access control services, PASID, ARI, and TPH requester steering tags.

## Control Flow

There is no direct control flow in this chunk. The macros are compile-time constants consumed by driver code and register-access helpers.

The typical consuming flow is:

1. A source file includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field layout.
2. Register helpers read or prepare a register value using the matching address macro.
3. Callers isolate a field with `value & <FIELD>_MASK`, shift by `<FIELD>__SHIFT`, or compose a field value by shifting then masking.
4. The resulting register value is passed to MMIO/indirect config-space access helpers.

This chunk influences runtime behavior indirectly. If a shift or mask is wrong, consumers may enable, disable, report, or clear the wrong PCIe/NBIO hardware field.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. The constants describe mutable hardware state owned by NBIO/PCIe configuration space.

Consumers may use these fields to observe or modify:

- Endpoint PCI command/status and class/header metadata.
- PCIe link state, training, speed, width, ASPM, equalization, DRS, and compliance controls.
- Device error enables/status and AER severity/mask/status reporting.
- MSI/MSI-X message address, data, masks, pending bits, table, and PBA location.
- BAR sizing/control and ROM/base-address-visible fields.
- Power management, power budgeting, DPA substate status/control/allocation.
- ACS, PASID, ARI, and TPH requester capabilities and control state.

The repeated EPF3/EPF4/EPF5 naming is part of the state model: the same logical register field appears under different endpoint-function instances, and callers must choose the prefix matching the hardware function they are accessing.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this exact header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` is the matching address header. These shift/mask macros are not useful for register access without the corresponding offset macros.
- Common AMDGPU register helpers and macros outside this chunk provide the actual read/modify/write operations. This header only supplies numeric field metadata.
- Neighbor generated NBIO headers such as `nbio_7_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and other `nbio_*_sh_mask.h` files provide similar namespaces for related ASIC versions, but this file is the NBIO 7.2.0 contract.
- PCI/PCIe architectural semantics are external to the chunk: field names such as `MAX_PAYLOAD_SIZE`, `LTR_EN`, `ACS_CNTL`, `PASID_ENABLE`, `ARI_FORWARDING_EN`, and AER status bits rely on PCIe register definitions and AMD's generated register database.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A single incorrect mask or shift can silently target the wrong hardware bit.
- Macro names are API, not comments. Token-pasting or direct references require the exact `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>_{__SHIFT,_MASK}` spelling.
- Width and suffix preservation matter. Many masks use 16-bit, 32-bit, or full-register values with an `L` suffix; formatting tools must not reinterpret or truncate constants.
- The visible range is not a standalone header. It begins after the include guard and starts mid-register at `EPF3_1_PCIE_UNCORR_ERR_SEVERITY`.
- The chunk ends mid-`BIF_CFG_DEV0_EPF5_1` endpoint-function block after `MSI_MASK_64`; subsequent MSI pending, MSI-X, vendor-specific, AER, and later extended-capability fields are outside this range.
- Repeated blocks are intentional. EPF4 largely mirrors EPF3 and EPF5 field shapes, but prefixes distinguish endpoint-function instances. Deduplicating these macros would break consumers.
- Some field names include potentially surprising generated spellings, for example `TPH_REQR_EXTND_TPH_REQR_SUPPORED`; generated spelling must be preserved because downstream code may reference it verbatim.
- Cross-register workflows are not encoded here. For example, using TPH steering-table entries safely depends on the TPH requester capability/control fields, and AER logs are meaningful only with corresponding AER status and capability fields.

## Unresolved Cross-Chunk References

- Lines before 138579 contain the beginning of `BIF_CFG_DEV0_EPF3_1_PCIE_UNCORR_ERR_SEVERITY` and earlier EPF3 standard/MSI/MSI-X/AER fields.
- Lines after 141068 contain the remainder of the `BIF_CFG_DEV0_EPF5_1` block, including at least MSI pending, MSI-X, vendor-specific, AER, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, and TPH fields.
- The matching register offsets in `nbio_7_2_0_offset.h` are outside this chunk, so absolute register addresses cannot be resolved from this report alone.
- The code paths that decide when to program EPF3/EPF4/EPF5 fields are outside this generated header.
- The generator or authoritative AMD register database is not visible here, so the source of truth for repeated blocks, reserved bits, and capability-list ordering remains external.


### chunk_3103e621460a_0059 lines 141069-143556

# Chunk Research: chunk_3103e621460a_0059

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 141069-143556

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register field mask header slice. It contains C preprocessor constants only: each visible hardware field is represented by a `__SHIFT` bit-position macro and a `_MASK` raw bit-mask macro. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this range.

The slice spans 2,488 source lines and contains 2,119 `#define` lines: 1,069 `__SHIFT` definitions and 1,050 `_MASK` definitions. The imbalance is caused by chunk boundaries: the range starts after the `BIF_CFG_DEV0_EPF5_1_MSI_MASK_64__MSI_MASK_64__SHIFT` definition and ends before the `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2` mask definitions. The visible macro prefixes are `BIF_CFG_DEV0_EPF5_1_` at the tail of endpoint/function 5, a complete `BIF_CFG_DEV0_EPF6_1_` address block, and the beginning of `BIF_CFG_DEV0_EPF7_1_`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU NBIO code and generated register helpers:

- `BIF_CFG_DEV0_EPF<n>_1_<register>__<field>__SHIFT` gives the low bit position of a field in a PCI configuration-space style register for endpoint/function `EPF<n>`.
- `BIF_CFG_DEV0_EPF<n>_1_<register>__<field>_MASK` gives the unshifted register mask for the same field.
- `// addressBlock:` comments group generated definitions by NBIF BIF configuration decode page, but they do not emit symbols.
- `//BIF_CFG_...` register comments mark the register whose following field macros belong together.

The `EPF5` tail starts in MSI/MSI-X and then covers PCIe extended capability masks:

- MSI pending/mask data and MSI-X capability, message-control, table, and pending-bit-array fields.
- Vendor-specific extended capability header fields and two scratch registers.
- Advanced Error Reporting fields for uncorrectable status, uncorrectable mask, uncorrectable severity, correctable status/mask, AER capability/control, header logs, and TLP prefix logs.
- BAR enhanced capability fields for BAR1-BAR6 capability and control registers, including BAR size, support, resize count, and BAR entry selection.
- Power Budgeting and Dynamic Power Allocation fields, including data select, power budget payload fields, DPA capability/control/status, latency indicator, and eight substate power allocation registers.
- ACS, PASID, ARI, and TPH requester extended capabilities, including ACS capability/control bits, PASID/ARI capability and enable controls, TPH requester capabilities/control, and 64 steering-table entries.

The `EPF6` block is complete in this chunk and exposes the same generated field-mask surface for a full PCI config function:

- Standard PCI configuration header fields: vendor/device IDs, command, status, revision/class/prog-if, cache-line, latency, header type, BIST, BAR1-BAR6, CardBus CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor and power-management capabilities: vendor cap list, writable adapter ID, PMI cap list, PMI capability, PMI status/control, serial bus release number, FLADJ, and DBESL/DBESLD.
- PCIe base capabilities: PCIe cap list, PCIe capability header, device cap/control/status, link cap/control/status, device cap/control/status 2, and link cap/control/status 2.
- MSI/MSI-X registers for 32-bit and 64-bit message address/data, extended message data, vector masking, pending bits, MSI-X table and PBA descriptors.
- Vendor-specific and AER extended capabilities, including uncorrectable/correctable error status, masks, severity, AER control, header logs, and TLP prefix logs.
- BAR enhanced capability, Power Budgeting, DPA, ACS, PASID, ARI, TPH requester capability/control, and 64 TPH steering-table entries.

The `EPF7` block begins at its address-block marker and is visible through `DEVICE_CAP2` shift definitions:

- Standard PCI config header fields and vendor/power-management capability fields mirror the `EPF6` layout.
- PCIe capability, device capability/control/status, link capability/control/status, and the start of device capability 2 are present.
- The chunk ends after `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2__FRS_SUPPORTED__SHIFT`; the corresponding `DEVICE_CAP2` masks and all later `EPF7` registers are outside this range.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Optional address-block comments identify a repeated PCI configuration decode block.
2. A register comment identifies the register.
3. Field `__SHIFT` macros appear in bit-position order.
4. Matching `_MASK` macros normally follow in the same field order.

Runtime control flow belongs to users of the macros. Driver code can combine these constants with matching register address macros and read/modify/write helpers to enumerate PCI capabilities, program command and BAR control bits, configure MSI/MSI-X, handle AER status/masks, expose virtualization-related capabilities such as ACS/PASID/ARI, or manage TPH/DPA/Power Budgeting settings.

## State And Data Semantics

This chunk defines no in-memory state. It describes hardware state in NBIO BIF PCI configuration registers for device 0 endpoint/functions 5, 6, and 7.

Important state domains visible in the field names include:

- PCI configuration identity and decode state: vendor/device ID, class code, command enables, BAR base values, ROM BAR, subsystem IDs, and interrupt routing fields.
- PCIe link and device state: payload/read-request sizes, relaxed ordering, no-snoop, extended tags, FLR initiation, link speed/width, link training, link bandwidth notifications, clock power management, equalization, crosslink, DRS, and lane-margining-related capability bits.
- Power-management state: PME capability and status/control, D-states, DPA substate allocation, Power Budgeting data, emergency power reduction, LTR and OBFF support/enables, and completion-timeout controls.
- Interrupt state: MSI enable/multi-message fields, 64-bit message address/data fields, per-vector mask/pending bits, MSI-X enable/function-mask/table-size, table BIR/offset, and PBA BIR/offset.
- Error-reporting state: PCI status error bits, AER uncorrectable and correctable status/mask/severity, ECRC generation/checking controls, multiple-header-record support, root error command/status fields, and header/TLP prefix logs.
- Isolation and virtualization-facing capability state: ACS capability/control bits, PASID capability/control, ARI capability/control, atomic operation support/blocking, ID-based ordering controls, ten-bit tag controls, and TPH requester/steering table fields.

The masks do not encode access mode, reset value, write-one-to-clear behavior, sticky status behavior, privilege requirements, or sequencing rules. Many represented registers are protocol-sensitive: status bits may clear on write, control bits may self-clear, and table/address fields may have alignment requirements that are only implied by mask low bits.

## Dependencies

The direct language dependency is only the C preprocessor. These constants become meaningful when paired with:

- Matching NBIO 7.2.0 register address definitions from neighboring generated ASIC register headers.
- AMDGPU register access helpers that know whether the relevant BIF configuration space is reached through direct MMIO, indexed config access, SOC15 register helpers, or another NBIO-specific path.
- Linux PCI/PCIe semantic expectations for standard config-space and extended-capability fields, especially MSI, MSI-X, AER, ACS, PASID, ARI, DPA, TPH, and Power Budgeting.
- Hardware-generated metadata or AMD documentation for reset values, read/write permissions, side effects, legal field values, and ASIC stepping differences.

The naming pattern implies `EPF5`, `EPF6`, and `EPF7` are repeated endpoint/function config blocks. Consumers must use a mask prefix that matches the selected function's address macro; the preprocessor provides no type check for cross-function mixups.

## Risks

- The chunk starts mid-register. Line 141069 contains only the final `BIF_CFG_DEV0_EPF5_1_MSI_MASK_64__MSI_MASK_64_MASK`; its shift macro and register marker are in the previous chunk.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2` shift macros are visible, but the mask macros and following `EPF7` registers continue in the next chunk.
- Repeated `EPF5`/`EPF6`/`EPF7` macro families are easy to misuse with the wrong function's address constants. Such errors compile and can target the wrong PCI function.
- MSI/MSI-X fields include enable, function-mask, vector-mask, pending, table BIR, and table offset state. Incorrect programming can route interrupts incorrectly, mask vectors unexpectedly, or point MSI-X structures at the wrong BAR window.
- AER status, mask, severity, and logging fields are dense and include sticky/error-clearing behavior in normal PCIe semantics. A careless read/modify/write can clear diagnostics or change whether errors are fatal/nonfatal.
- BAR enhanced capability and standard BAR masks expose decode sizes and selection controls. Wrong size, BAR index, or enable values can break memory decoding or expose an unintended aperture.
- ACS/PASID/ARI/TPH and atomic-operation fields affect isolation, ordering, request routing, and IOMMU-facing behavior. Misconfiguration can cause security, DMA isolation, or transaction-ordering bugs.
- Power Budgeting, DPA, LTR, OBFF, emergency power reduction, and link power-management fields can affect link stability, latency, and power behavior; this header alone does not state safe programming sequences.
- The masks use `L`-suffixed constants. Callers doing arithmetic in narrower or signed types need to preserve 32-bit unsigned behavior, especially for masks using bit 31 such as `FRS_SUPPORTED_MASK` outside this chunk.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `BIF_CFG_DEV0_EPF5_1_MSI_MASK_64` and earlier `EPF5` PCIe capability definitions, including the register marker and missing shift macro for the first visible mask.
- Previous chunks likely contain the beginning of the `EPF5` function block, including standard config header, PCIe base capabilities, and `LINK_STATUS2` definitions immediately preceding this chunk.
- Next chunk: `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2` mask definitions, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X, AER, BAR enhanced capability, Power Budgeting, DPA, ACS, PASID, ARI, and TPH definitions for `EPF7`.
- Register address macros for `BIF_CFG_DEV0_EPF5_1_*`, `BIF_CFG_DEV0_EPF6_1_*`, and `BIF_CFG_DEV0_EPF7_1_*` are outside this slice, so this report cannot map the fields to config offsets.
- Runtime call sites and hardware access paths are outside this chunk. Validation of interrupt setup, error handling, BAR programming, TPH steering, DPA/power budgeting, ACS/PASID/ARI policy, and FLR/link-control sequencing requires AMDGPU NBIO driver code and hardware documentation.


### chunk_cc17e7090adf_0060 lines 143557-146030

# Chunk Research: chunk_cc17e7090adf_0060

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 143557-146030

## Scope

This chunk is a generated AMD NBIO 7.2 register shift/mask header slice. It contains C preprocessor constants only, not executable code. The exported API is the macro namespace for PCI/PCIe configuration-space register fields under `BIF_CFG_DEV0_EPF7_1_*` and `BIF_CFG_DEV1_EPF0_1_*`, where each field normally has a `__SHIFT` bit position and a `_MASK` bit mask.

The range starts in the middle of `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2`: the `__SHIFT` definitions for that register are in the previous chunk, while this chunk begins with its masks. It then finishes the `DEV0_EPF7` PCIe capability and extended capability field definitions, including TPH steering table entries 0-63. At line 144521 it enters `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, defines the conventional PCI header and PCIe capability fields for `DEV1_EPF0`, and ends inside `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51` after the two shift definitions but before the two masks.

## APIs And Data Defined

- Defines 2,116 preprocessor macros in this line range, including 1,049 `__SHIFT` macros and 1,067 `_MASK` macros. The higher mask count is due to the chunk starting with `DEVICE_CAP2` masks whose shifts are just before the boundary.
- Completes `BIF_CFG_DEV0_EPF7_1` PCIe capability structures for device control/status 2, link capability/control/status 2, MSI, MSI-X, vendor-specific enhanced capability, advanced error reporting, BAR enhanced capabilities, power budget, DPA, ACS, PASID, ARI, TPH requester capability/control, and TPH steering table entries 0-63.
- Starts a new `BIF_CFG_DEV1_EPF0_1` address block and defines standard PCI configuration header fields: vendor/device IDs, command/status, revision/class fields, cache/latency/header/BIST, base address registers, adapter/ROM/capability pointers, interrupt fields, vendor capability, power-management capability/status, and USB-style SBRN/FLADJ/DBESL fields.
- Defines `DEV1_EPF0` PCIe capability fields: PCIe capability list/capability register, device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2, MSI, MSI-X, vendor-specific capability, virtual channel capability and VC0/VC1 resource controls/status, advanced error reporting, BAR enhanced capability, power budget, DPA, secondary PCIe capability/link control 3/lane error status/lane equalization controls 0-15, ACS, PASID, LTR, ARI, and TPH requester capability/control.
- Defines repeated `DEV1_EPF0` TPH steering table entries 0-50 completely, with each table register split into `TPH_ST_LOWER_ENTRY` at shift `0x0` and mask `0x00FFL`, and `TPH_ST_UPPER_ENTRY` at shift `0x8` and mask `0xFF00L`. Entry 51 is incomplete in this chunk because only its two shifts are visible.

## Control Flow

There is no runtime control flow in this chunk. The file provides compile-time constants for other AMDGPU driver code.

The implicit consumer flow is:

- Driver code includes the NBIO 7.2 register address and shift/mask headers for an ASIC variant.
- Register helper macros or direct bitfield code combine these `__SHIFT` and `_MASK` constants with values before MMIO/config-space writes, or use them to extract fields after reads.
- PCIe setup, enumeration support, interrupt setup, power-management handling, error-reporting support, virtualization/IOMMU-related capabilities, and link-training/equalization paths consume the relevant fields for the selected endpoint/function namespace.

## State And Data Effects

- The chunk declares no storage and directly mutates no C state or hardware state.
- The macros indirectly define how callers read and write PCI/PCIe configuration state. Examples include enabling memory/bus mastering via command bits, interpreting link speed/width/status, configuring MSI/MSI-X, masking AER errors, selecting DPA power allocation, controlling ACS/PASID/ARI/LTR/TPH capabilities, and reading lane equalization status.
- `BIF_CFG_DEV0_EPF7_1_*` and `BIF_CFG_DEV1_EPF0_1_*` are distinct generated namespaces for different NBIO BIF configuration blocks/functions. Reusing a field name with the wrong endpoint/function prefix would target a different hardware configuration instance when paired with the companion address macros.
- Many fields are 16-bit PCI config fields, but extended capabilities and logs use 32-bit masks such as `0xFFFFFFFFL`, so consumers must use the register width expected by the companion access path.

## Dependencies

- Depends on companion generated register offset/address headers for `nbio_7_2_0`, because this file only supplies field shifts and masks, not register addresses.
- Depends on AMDGPU/NBIO register access helpers that know how to pair a register address macro with these field macros for packing and unpacking values.
- Depends on the PCI/PCI Express specification for semantic meaning of standard capability fields such as command/status, MSI/MSI-X, AER, ACS, PASID, LTR, ARI, DPA, virtual channels, lane equalization, and TPH.
- Depends on the hardware register database used to generate this header for the authoritative field widths, reserved bits, and endpoint/function layout.
- Depends on adjacent chunks for complete register blocks at both boundaries: the preceding chunk has `DEV0_EPF7 DEVICE_CAP2` shifts; the following chunk has `DEV1_EPF0 PCIE_TPH_ST_TABLE_51` masks and subsequent TPH table entries.

## Risks And Invariants

- Manual edits are high risk because this is generated hardware ABI data. A bad shift or mask can compile cleanly while corrupting PCIe config writes or decoding status incorrectly.
- Complete field definitions should retain paired `__SHIFT` and `_MASK` macros with identical prefixes. Boundary exceptions in this chunk are expected for `DEV0_EPF7 DEVICE_CAP2` and `DEV1_EPF0 PCIE_TPH_ST_TABLE_51`.
- Repeated table and lane definitions must remain mechanically consistent. TPH steering table entries use the same two 8-bit fields, and lane equalization controls 0-15 use repeated downstream/upstream preset/hint fields.
- Capability-list fields combine `CAP_ID`, version, and `NEXT_PTR` fields. Incorrect masks can break capability traversal or cause code to parse the wrong extended capability.
- Control fields such as command bits, MSI/MSI-X enable bits, AER masks/severity bits, ACS controls, PASID enable/exec/no-priv controls, ARI forwarding, DPA controls, and TPH enable fields have side effects when written by consumers. Callers must preserve unrelated bits and respect hardware sequencing.
- Reserved or unnamed bit gaps are implicit in the masks. Consumers should not synthesize writes outside the provided masks unless preserving readback values for read-modify-write operations.

## Unresolved Cross-Chunk References

- Lines before 143557 contain the `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2__*__SHIFT` definitions that pair with the first masks in this chunk.
- Lines after 146030 contain `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51__TPH_ST_LOWER_ENTRY_MASK`, `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51__TPH_ST_UPPER_ENTRY_MASK`, and later `DEV1_EPF0` TPH steering table entries.
- The companion address macros for all registers in this slice are outside this `*_sh_mask.h` chunk.
- Actual call sites that program NBIO PCIe configuration, link state, MSI/MSI-X, AER, ACS/PASID/ARI/LTR/TPH, DPA, virtual channel, and lane equalization behavior are outside this generated header.
- Legal enumerated values and reset/access attributes for many multi-bit fields are not visible here; they require the hardware register spec, generated address/default metadata, or the higher-level AMDGPU code that uses these macros.


### chunk_ea1be69960e2_0061 lines 146031-148504

# Chunk Research: chunk_ea1be69960e2_0061

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 146031-148504

## Scope

This chunk is a generated NBIO 7.2.0 PCIe configuration shift/mask slice. It contains C preprocessor `#define` constants and register/address-block comments only; there are no functions, structs, enums, conditionals, or executable statements.

The range starts inside `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51`, with only the lower/upper entry masks visible for table 51, then covers the tail of DEV1 EPF0's TPH, DLF, 16GT PHY, lane equalization, and lane margining definitions. It then switches at line 146528 to `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, covering a broad DEV1 EPF1 PCI/PCIe configuration-space macro block. At line 147844 it switches to `addressBlock: nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, covering the beginning and middle of DEV2 EPF0 configuration-space definitions. The chunk ends inside `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS`, after the `RCV_OVFL_STATUS_MASK` line and before the rest of that register's masks.

Within the requested range there are 2,125 visible `#define` lines: 1,066 `__SHIFT` macros and 1,059 `_MASK` macros. The local API convention is:

- `REGISTER__FIELD__SHIFT` gives the field's starting bit.
- `REGISTER__FIELD_MASK` gives the packed field mask, usually with an `L` suffix.
- Register comments such as `//BIF_CFG_DEV1_EPF1_1_COMMAND` group the following field macros.
- `addressBlock` comments identify generated PCIe config decoder blocks for device/function instances.

## APIs And Data Defined

The public surface is a large set of preprocessor symbols for extracting and composing NBIO PCIe configuration-space bitfields. These symbols are intended to be used with matching generated offset definitions, register access helpers, and AMDGPU token-pasting macros.

Major visible register families include:

- DEV1 EPF0 tail: TPH steering table entries 51-63, Data Link Feature enhanced capability/list/status fields, 16GT PHY enhanced capability list, 16GT link status/equalization/parity fields, lane 0-15 16GT equalization presets, PCIe margining capability/status, and lane 0-15 margining control/status fields.
- DEV1 EPF1 conventional PCI header/config fields: vendor/device IDs, command/status, revision/class/interface, cache/latency/header/BIST, BAR1-BAR6, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability list.
- DEV1 EPF1 power and PCIe capability fields: PMI capability/list/status/control, serial bus release number, frame-length adjust, DBESL/DBESLD, PCIe capability/list, device capability/control/status, link capability/control/status, device/link capability 2, control 2, and status 2.
- DEV1 EPF1 interrupt capabilities: MSI capability/list/message control, MSI address/data/ext-data/mask/pending variants including 64-bit forms, plus MSI-X capability/list/message control/table/PBA.
- DEV1 EPF1 extended capabilities: vendor-specific capability/header/scratch registers, Advanced Error Reporting status/mask/severity/correctable-error/capability/log fields, BAR enhanced capability and BAR1-BAR6 sizing/control fields, power-budgeting capability/data, Dynamic Power Allocation capability/status/control/substate allocation, ACS, PASID, ARI, TPH requester capability/control, and TPH steering tables 0-63.
- DEV2 EPF0 conventional PCI header/config fields: the same vendor/device/command/status/class/header/BAR/capability/interrupt/basic power-management pattern as DEV1 EPF1.
- DEV2 EPF0 PCIe capability and interrupt fields: PCIe capability/list, device/link capability/control/status including generation-2 fields, MSI/MSI-X definitions, vendor-specific enhanced capability/header/scratch registers.
- DEV2 EPF0 Virtual Channel and AER start: VC enhanced capability, port VC capability/control/status, VC0/VC1 resource capability/control/status, AER enhanced capability list, and the beginning of uncorrectable error status.

Field examples show standard PCI/PCIe semantics encoded as bit layouts: command enables (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `INT_DIS`), status bits (`CAP_LIST`, abort/parity/system-error flags), link training/speed/width fields, completion timeout/ARI/atomic/LTR/OBFF controls, AER error bits, MSI/MSI-X enable/mask/table fields, ACS/PASID/ARI isolation and addressing controls, and TPH steering table lower/upper entries.

## Control Flow

There is no direct runtime control flow in this chunk. It affects runtime behavior only through code that includes this generated header and uses the macros to build read/modify/write values for hardware registers.

Typical consuming flow is:

1. NBIO 7.2 code includes `nbio_7_2_0_offset.h` and `nbio_7_2_0_sh_mask.h`.
2. Register helpers paste register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` symbols.
3. Driver code reads a PCIe/NBIO register, clears or preserves masked bits, inserts shifted field values, and writes the result through MMIO or indexed register helpers.
4. The hardware-visible state changes in NBIO PCIe endpoint/function configuration spaces, including link, interrupt, error-reporting, power, TPH, margining, ACS/PASID/ARI, VC, and BAR-size controls.

Because these are preprocessor constants, bad masks or wrong instance names generally compile successfully and fail as incorrect hardware programming.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. It describes mutable hardware state addressed elsewhere.

Hardware state represented in this slice includes:

- DEV1 EPF0 PCIe 16GT and margining state: link equalization completion/phase/request bits, local/retimer parity mismatch status, per-lane downstream/upstream 16GT TX presets, margining readiness, software readiness, receiver number, margin type, usage model, payload, and matching per-lane status mirrors.
- DEV1 EPF1 PCI configuration state: command enables, status/error flags, BAR and ROM base fields, capability pointers, class/header metadata, subsystem IDs, interrupt routing bytes, and PCI power-management state.
- DEV1 EPF1 PCIe link/device state: max payload, phantom functions, extended tags, L0s/L1/ASPM controls, relaxed ordering, no-snoop, AUX power, DRS, link speed/width/training, device/link generation-2 capabilities, completion timeout, ARI, atomic operations, ID-based ordering, LTR, OBFF, ten-bit tags, and end-to-end TLP prefix controls.
- DEV1 EPF1 interrupt state: MSI enable, multiple-message capability/enable, 64-bit and per-vector masking support, MSI address/data/mask/pending registers, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- DEV1 EPF1 reliability and isolation state: AER uncorrectable/correctable status, masks and severity, ECRC controls, header/TLP prefix logs, ACS control, PASID capability/control, ARI capability/control, and TPH requester mode/table state.
- DEV1 EPF1 power/state extensions: power budgeting selection/data/system allocation and DPA substates, latency indicators, enabled substate status, and per-substate power allocation bytes.
- DEV2 EPF0 state for the same PCI/PCIe, MSI/MSI-X, vendor-specific, VC, and early AER surfaces visible before the chunk boundary.

Names containing `STATUS`, `CAP`, `SUPPORTED`, `PENDING`, `LOG`, `SIZE`, or `CURRENT` are likely status/capability/readback fields by convention. Names containing `CNTL`, `EN`, `MASK`, `SEVERITY`, `SELECT`, `LOAD`, `MAP`, or `BASE_ADDR` are likely configuration/control fields. This header does not encode access permissions, reset values, side effects, or write-one-to-clear rules.

## Dependencies

- Direct users of this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`, which includes both `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h`.
- Display resource files `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` include the matching NBIO 7.2.0 offset header for register-address definitions.
- The constants depend on matching generated offset symbols in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`; this chunk supplies field layout only, not register addresses or base indexes.
- Register access depends on AMDGPU NBIO/MMIO helper code outside this generated header.
- The source of truth is likely AMD's generated ASIC register database. This file is a generated C projection, so exact token spelling and numeric values are part of the contract.
- Neighboring chunks provide the missing start of DEV1 EPF0 TPH table 51, earlier DEV1 EPF0 config-space fields, and the continuation of DEV2 EPF0 AER plus later DEV2 EPF0 capability blocks.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently set the wrong PCIe configuration bit.
- Instance prefixes matter. `BIF_CFG_DEV1_EPF0_1`, `BIF_CFG_DEV1_EPF1_1`, and `BIF_CFG_DEV2_EPF0_1` describe different generated device/function blocks; their repeated field layouts should not be interchanged unless the caller intentionally targets that instance.
- The chunk starts and ends mid-register. Completeness checks for shift/mask pairs will produce false positives unless adjacent chunks are considered.
- Many fields are repeated across lanes 0-15, TPH tables 0-63, BAR1-BAR6, and DEV1/DEV2 blocks. Copy/paste mistakes can compile cleanly while addressing the wrong lane, table entry, BAR, function, or device.
- AER status, mask, and severity registers use very similar field names with different suffixes. Confusing status with mask or severity can hide errors, report the wrong severity, or fail to clear/report a PCIe fault as intended.
- MSI and MSI-X controls include enable, mask, pending, table, PBA, 32-bit, and 64-bit variants. A consumer must preserve unrelated fields and use the correct variant for the negotiated interrupt mode.
- Capability-list and enhanced-capability `NEXT_PTR` fields describe linked PCIe capability traversal. Incorrect values could expose a malformed capability chain to software reading config space.
- VC control/status fields include load/status handshakes. Setting `LOAD_*` bits without respecting hardware completion status could race VC arbitration/resource programming.
- Generated spelling is part of the API. Names such as `TPH_REQR_EXTND_TPH_REQR_SUPPORED`, `SURPDN_ERR_*`, and repeated `*_MASK_MASK` forms should not be normalized casually.

## Unresolved Cross-Chunk References

- Lines before 146031 contain the comment and shifts for `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51`; this chunk only includes that register's lower/upper entry masks.
- Earlier chunks define DEV1 EPF0's conventional PCI/PCIe headers and TPH table entries before 51, so the full DEV1 EPF0 capability block cannot be reconstructed from this chunk alone.
- Lines after 148504 complete `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS` with the remaining masks for malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic egress blocked, TLP prefix blocked, and poisoned TLP egress blocked status. They also continue into DEV2 EPF0 AER mask/severity/correctable-error and later capabilities.
- Absolute register offsets, base indexes, reset defaults, access permissions, and write-clear semantics are not present in this sh/mask slice and require the matching offset header, generated default/access data if available, driver code, or hardware documentation.
- This chunk exposes only some endpoint/function instances. Other chunks are needed to determine whether the repeated DEV1 EPF1 and DEV2 EPF0 layouts are identical by hardware design, generated template reuse, or partial instance specialization.


### chunk_201a0060c2b7_0062 lines 148505-150975

# Chunk Research: chunk_201a0060c2b7_0062

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 148505-150975

## Scope

This chunk is a generated C preprocessor shift/mask slice for NBIO 7.2.0 PCIe configuration-space registers. It contains only `#define` constants and register-name comments. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

Within the requested range there are 2,115 visible `#define` lines and 354 visible comment/register marker lines. The chunk starts in the tail of `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS`, after its earlier field shifts and first status masks were defined in the previous chunk. It ends at `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26`, immediately before the marker for `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_27`; later table entries continue in the next chunk.

The generated naming convention is the API:

- `REGISTER__FIELD__SHIFT` defines the field start bit.
- `REGISTER__FIELD_MASK` defines the bit mask, usually with an `L` suffix for 32-bit literals or shorter 16-bit masks for PCI config capability words.
- Comment lines of the form `//REGISTER` delimit register field groups.

## APIs And Data Defined

The public surface is a large group of preprocessor symbols for packed PCIe/NBIO register fields. Consumers combine these symbols with matching offset/address definitions and register-access helpers to encode or decode MMIO/config-space values.

The visible chunk covers the latter part of endpoint/function `BIF_CFG_DEV2_EPF0_1` and the beginning through middle of `BIF_CFG_DEV2_EPF1_1`.

Major `BIF_CFG_DEV2_EPF0_1` families visible here include:

- Advanced Error Reporting continuation: uncorrectable error status tail, uncorrectable error mask, uncorrectable severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- BAR enhanced capability: capability-list fields plus BAR1 through BAR6 capability/control fields such as supported size, selected size, index, total count, and supported upper bits.
- Power Budgeting and DPA: power budget enhanced capability, data select/data/capability fields, dynamic power allocation capability, latency indicator, status/control, and substate power allocation 0 through 7.
- Secondary PCIe and link/lane equalization: secondary enhanced capability, link control 3, lane error status, 8 GT/s equalization controls for lanes 0 through 15, and 16 GT/s PHY capability/link/status/equalization fields.
- ACS, PASID, LTR, ARI, TPH, and Data Link Feature capabilities: capability-list headers, capability fields, control fields, TPH requester controls, and TPH steering table entries 0 through 63.
- PCIe margining for `EPF0_1`: margining capability/status plus per-lane margining control/status for lanes 0 through 15.

The `BIF_CFG_DEV2_EPF1_1` block begins at line 149851 with `addressBlock: nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`. Visible `EPF1_1` families include:

- Standard PCI config header fields: vendor/device ID, command, status, revision/interface/class, cache/latency/header/BIST, base address registers, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor and power-management capabilities: vendor capability list/adapter ID write fields, PMI capability list, PMI capability, PMI status/control, SBRN, FLADJ, and DBESL/DBESLD fields.
- PCIe core capability: PCIe capability list/capability, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI and MSI-X: MSI capability list/message control/address/data/extended data/mask/pending fields, 64-bit variants, MSI-X capability list/message control/table/PBA fields.
- Vendor-specific and AER: vendor-specific enhanced capability header/scratch fields, AER enhanced capability, uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, header logs, and prefix logs.
- BAR, Power Budgeting, DPA, ACS, PASID, ARI, and TPH requester fields for `EPF1_1`, ending with visible TPH steering table entries 0 through 26.

## Control Flow

There is no runtime control flow in this header chunk. The effective flow is in external consumers:

1. A driver includes the NBIO 7.2.0 offset header and this shift/mask header.
2. Register helper macros paste or reference symbolic register and field names.
3. Code reads a hardware register or config dword/word, masks and shifts fields, and writes modified values back when needed.
4. Hardware interprets the encoded values as PCIe endpoint capability, error-reporting, interrupt, BAR, power, ACS/PASID/ARI/TPH, lane equalization, or margining state.

Because these are raw preprocessor constants, there is no compile-time type checking that a field belongs to the register being accessed. Correctness depends on exact symbol spelling and matching the shift/mask header with the corresponding offset/header generation for the same ASIC version.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. It describes hardware state that other code may read or modify.

Hardware state represented here includes:

- PCIe AER status, masks, severity, first-error pointer, ECRC controls, and captured TLP header/prefix logs.
- Correctable and uncorrectable error classes such as data-link protocol, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, multicast-blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned-TLP egress blocked.
- BAR sizing and enhanced BAR capability controls for up to six BARs.
- Power budget and dynamic power allocation capability/control/status fields.
- PCIe link capability, target speed, negotiated link status, equalization state, supported speeds, 8 GT/s and 16 GT/s equalization presets, parity mismatch status, and lane error/margining state.
- Access-control and address-space features including ACS, PASID, ARI, LTR, TPH requester controls, and TPH steering tables.
- Standard endpoint function identity/configuration, MSI/MSI-X interrupt state, and vendor-specific scratch/capability fields for `EPF1_1`.

By naming, `*_STATUS`, `*_CAP`, `*_PENDING`, `*_HDR_LOG*`, `*_TLP_PREFIX_LOG*`, and parity/status groups are likely status or capability fields, while `*_CNTL`, `*_MASK`, `*_SEVERITY`, `*_EN`, and BAR/DPA/TPH steering entries may be writable controls. This chunk alone does not encode access permissions, reset values, side effects, or required write sequencing.

## Dependencies

- The direct in-tree include found for this mask header is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`.
- The matching register offset/address definitions are expected in the NBIO 7.2.0 offset header in the same generated ASIC register family. This chunk supplies field layout, not register addresses or base instances.
- Consumers depend on AMDGPU/NBIO register access macros and MMIO/config-space helpers outside this chunk.
- The exact macro names are generated hardware ABI. They likely originate from AMD register database tooling rather than being hand-authored C interfaces.
- PCIe semantic dependencies are external to this file: PCI/PCIe capability layout, AER, ACS, PASID, ARI, LTR, TPH, DPA, MSI/MSI-X, link equalization, and lane margining behavior are only represented here as bitfields.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently target an unrelated PCIe field while all C code continues to compile.
- This chunk contains many near-duplicate register groups for `EPF0_1` and `EPF1_1`, repeated lanes, repeated BARs, repeated TPH steering table entries, and repeated status/mask/severity triplets. Copy/paste or token-pasting mistakes can select the wrong endpoint function, lane, table entry, or capability block.
- The chunk starts and ends inside larger generated blocks. Chunk-local checks must not assume `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS` or the `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_*` array are complete here.
- Several field groups have access-sensitive naming. Error status fields may be write-one-to-clear in hardware, mask fields may suppress reporting, and severity fields can affect fatal/nonfatal classification. The header does not document those semantics.
- BAR size/control and ACS/PASID/ARI/TPH fields affect address decoding, isolation, requester identity, and steering. Using the wrong mask in driver code can cause security, virtualization, peer-to-peer, or routing defects even though this file is only constants.
- `L`-suffixed masks and mixed 16-bit/32-bit-looking values should be preserved as generated. Normalizing literal widths or suffixes could change warnings, macro expansion behavior, or generated comparisons in consumers.
- Some generated spellings appear hardware-database-specific and should not be "fixed" without checking all consumers. For example, `TPH_REQR_EXTND_TPH_REQR_SUPPORED` appears with the misspelling `SUPPORED` in both `EPF0_1` and `EPF1_1`.

## Unresolved Cross-Chunk References

- Lines before 148505 contain the beginning of `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS`, including its comment marker, all shift definitions, and early masks through at least `RCV_OVFL_STATUS_MASK`.
- Lines after 150975 continue the `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_*` sequence, beginning with `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_27` and likely continuing through later steering table entries.
- The preceding portion of the file is needed to understand earlier `BIF_CFG_DEV2_EPF0_1` standard PCIe header, device/link capability, MSI/MSI-X, and vendor-specific fields that lead into this chunk.
- The following portion of the file is needed to complete `EPF1_1` enhanced capability coverage after the visible TPH table entries.
- Register addresses, instance base selection, and actual read/write call sites are outside this chunk and require the paired NBIO offset header plus AMDGPU NBIO 7.2.0 driver code.
- Access permissions, reset values, write-one-to-clear behavior, and hardware sequencing constraints are not encoded in this generated mask header and must be resolved from driver code, generated register metadata, or external hardware documentation.


### chunk_2d43dbe524d4_0063 lines 150976-152483

# Chunk Research: chunk_2d43dbe524d4_0063

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 150976-152483

## Scope

This chunk is the final slice of the generated AMD NBIO 7.2.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, variables, branches, loops, or direct register-access statements appear in the requested range.

The range starts in the middle of the `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26` definition, continues through the end of the `BIF_CFG_DEV2_EPF1_1` TPH steering table at entry 63, then enters `addressBlock: nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` and defines the complete visible `BIF_CFG_DEV2_EPF2_1` PCI configuration and PCIe capability mask surface. It ends after `BIF_CFG_DEV2_EPF2_1_PCIE_TPH_ST_TABLE_63` and the file-level `#endif`.

## APIs And Data Defined

The chunk defines 1,276 public preprocessor constants: 638 `__SHIFT` macros and 638 `_MASK` macros. The naming convention is the generated AMD register form `REGISTER__FIELD__SHIFT` for the field bit offset and `REGISTER__FIELD_MASK` for the already-positioned bit mask.

Major macro groups visible in this range:

- `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26` through `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_63`. Each table register exposes `TPH_ST_LOWER_ENTRY` at shift `0x0` with mask `0x00FFL` and `TPH_ST_UPPER_ENTRY` at shift `0x8` with mask `0xFF00L`.
- `BIF_CFG_DEV2_EPF2_1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header fields, BAR1-BAR6, ROM BAR, capability pointer, interrupt line/pin, subsystem adapter IDs, and legacy PCI/PCI-PM fields.
- Standard PCIe capability fields for `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and their PCIe capability 2 counterparts.
- MSI and MSI-X capability fields, including message control, message address/data, masks, pending bits, table BIR/offset, and PBA BIR/offset fields.
- Vendor-specific and advanced error reporting capability fields, including uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- Resizable BAR capability/control fields for BAR1-BAR6, with repeated `BAR_SIZE_SUPPORTED`, `BAR_INDEX`, `BAR_TOTAL_NUM`, `BAR_SIZE`, and `BAR_SIZE_SUPPORTED_UPPER` fields.
- Power budget and dynamic power allocation fields, including data select/data/capability, DPA capability, latency indicator, DPA status/control, and substate power allocation entries 0-7.
- ACS, PASID, ARI, and TPH requester extended capability fields, including capability-list headers, capability bits, control bits, and TPH steering table entries 0-63 for `BIF_CFG_DEV2_EPF2_1`.

## Control Flow

There is no runtime control flow in this header slice. All behavior is indirect through compile-time macro expansion in AMDGPU code that combines these field constants with matching register-address macros and register access helpers.

The typical consuming flow is:

1. NBIO 7.2.0 code includes `nbio_7_2_0_offset.h` for register addresses and this `nbio_7_2_0_sh_mask.h` file for field positions.
2. Driver code reads, modifies, or constructs a register value through AMDGPU register helpers.
3. Bitfield helper macros paste register and field names to locate `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
4. The resulting value is written to hardware or decoded from hardware status.

Wrong masks or shifts in this chunk would therefore alter downstream control flow indirectly: a caller could enable the wrong PCIe feature, test the wrong error/status bit, clear the wrong sticky condition, or program the wrong TPH table entry even though this file has no executable statements.

## State And Data Effects

The chunk defines no mutable software state and performs no reads or writes. The represented state is NBIO PCI configuration and PCIe capability state for device 2 endpoint/function blocks.

Important hardware state domains represented here include:

- PCI command/status and identification state: vendor/device IDs, IO/memory/bus-master enables, interrupt disable, status/error bits, class code, header type, BIST, BARs, ROM BAR, and subsystem IDs.
- PCI power-management state: PMI capability bits, power state, PME enable/status, data select/scale, and auxiliary/bus-power fields.
- PCIe link/device state: payload and read-request sizes, relaxed ordering/no-snoop, FLR initiation, link speed/width, ASPM-related controls, link training/status, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, ten-bit tags, TLP prefix controls, and emergency power reduction fields.
- Interrupt-delivery state: MSI/MSI-X enable/capability fields, 32-bit and 64-bit message address/data fields, per-vector masks, pending bits, MSI-X table location, and pending-bit-array location.
- Error-reporting state: AER uncorrectable/correctable status, mask, severity, first-error pointer, ECRC controls, multi-header logging, completion-timeout logging, TLP header logs, and TLP prefix logs.
- Resource and power state: resizable BAR support/control, power budget records, dynamic power allocation transition latency, substate control/status, and per-substate power allocations.
- Isolation and transaction-tagging state: ACS source validation, translation blocking, peer-to-peer redirect/egress controls, PASID capability/control, ARI function grouping, and TPH requester/steering-tag state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes this header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies matching `regBIF_CFG_DEV2_EPF1_1_*` and `regBIF_CFG_DEV2_EPF2_1_*` address/base-index macros. This chunk supplies only field shifts and masks.
- AMDGPU register helpers such as SOC15/NBIO read-modify-write helpers and field helpers are required to apply these constants to actual MMIO or PCIe-port register values.
- PCI/PCIe architectural definitions are implicit semantic dependencies. Many fields mirror standard PCIe capability, AER, MSI/MSI-X, ACS, PASID, ARI, TPH, power budget, DPA, and resizable BAR register layouts.
- Neighbor generated NBIO headers for other ASIC revisions can help compare repeated generated shapes, but this header is the authoritative NBIO 7.2.0 shift/mask source for users that include it.

## Risks And Invariants

- The core invariant is generated register-map fidelity. A one-bit error in any shift or mask can silently corrupt PCIe configuration, interrupt delivery, error handling, power management, or transaction tagging.
- Every visible field in this chunk has both a `__SHIFT` and `_MASK` macro, but the requested line range begins with the four macro lines for `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26`; its register comment is in the previous chunk.
- Repeated TPH steering table entries are highly regular. Copy/generator drift in one index would compile cleanly while directing steering-tag programming to the wrong table entry or bit half.
- Similar-looking `BIF_CFG_DEV2_EPF1_1` and `BIF_CFG_DEV2_EPF2_1` names must not be mixed. Their TPH table fields have identical bit layouts but correspond to different device/function register addresses.
- Error status, error mask, and error severity macro groups intentionally have very similar field names. Callers must select the right register family because status bits, mask bits, and severity bits have different side effects and meanings.
- Several fields expose full-register masks such as `0xFFFFFFFFL` for BARs, MSI addresses, header logs, and TLP prefix logs. These are expected and should not be flagged as overly broad without register context.
- The file-level `#endif` at the end of the chunk closes the include guard for the whole generated header. Any merged report should treat this as the terminal chunk of the source file.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26`, including its register comment, and all earlier `BIF_CFG_DEV2_EPF1_1` PCIe/TPH definitions.
- Runtime call sites that use these specific `BIF_CFG_DEV2_EPF1_1` or `BIF_CFG_DEV2_EPF2_1` fields are outside this range. This chunk only establishes the macro API.
- Register offsets and base indexes for all fields named here must be resolved from `nbio_7_2_0_offset.h`; this report cannot infer addresses from the mask header alone.
- Reset values, access permissions, write-one-to-clear behavior, sticky status semantics, and ASIC errata are not encoded in this generated shift/mask file.
- The complete per-file narrative must merge this terminal `BIF_CFG_DEV2_EPF2_1` block with earlier chunks covering prior address blocks in `nbio_7_2_0_sh_mask.h`.

