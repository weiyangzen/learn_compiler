# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_396ee3dec16e_0001: lines 1-2467
- chunk_dd7bdead4a45_0002: lines 2468-4970
- chunk_acd4d875fe30_0003: lines 4971-7420
- chunk_9295b824f2eb_0004: lines 7421-9887
- chunk_18727fe2a3d5_0005: lines 9888-12361
- chunk_20cc113c121f_0006: lines 12362-14818
- chunk_e4a789e6007e_0007: lines 14819-17240
- chunk_4af8c43b4555_0008: lines 17241-19645
- chunk_ec46b9bd7400_0009: lines 19646-22055
- chunk_af867b624169_0010: lines 22056-24444
- chunk_2300a71c2022_0011: lines 24445-26849
- chunk_69e67dfdd249_0012: lines 26850-29289
- chunk_a434ecd8622f_0013: lines 29290-31730
- chunk_35c3fb5b95f2_0014: lines 31731-34201
- chunk_1edac8b4fe61_0015: lines 34202-36648
- chunk_23b03d65ea77_0016: lines 36649-39075
- chunk_c4ffa3e9320a_0017: lines 39076-41527
- chunk_11ea70c04f59_0018: lines 41528-43998
- chunk_03c1d78e1119_0019: lines 43999-46479
- chunk_8d9f7b3ccb74_0020: lines 46480-48935
- chunk_bbb7b99b1ac8_0021: lines 48936-51580
- chunk_716419b61288_0022: lines 51581-54253
- chunk_6cb91383d924_0023: lines 54254-56634
- chunk_c20c28d43403_0024: lines 56635-59036
- chunk_7050ec943f75_0025: lines 59037-61447
- chunk_51d69dcf8ed5_0026: lines 61448-63846
- chunk_c4fa45fd2280_0027: lines 63847-66233
- chunk_08effb4ffa2d_0028: lines 66234-68567
- chunk_9a02ac17a7df_0029: lines 68568-70901
- chunk_1d8a6d7efbec_0030: lines 70902-73235
- chunk_7a3a3749cd74_0031: lines 73236-75649
- chunk_5001b891e571_0032: lines 75650-78302
- chunk_5d880b679bdc_0033: lines 78303-80629
- chunk_80d7c8e4cf00_0034: lines 80630-83051
- chunk_78c931a16bfc_0035: lines 83052-85538
- chunk_bb51c02aaf7f_0036: lines 85539-88106
- chunk_db72a7c10be9_0037: lines 88107-90522
- chunk_d26d2205c18f_0038: lines 90523-92932
- chunk_3ac8e46aff00_0039: lines 92933-95337
- chunk_7f030fad118f_0040: lines 95338-97716
- chunk_84938ece24df_0041: lines 97717-100120
- chunk_e14a6f8d27f6_0042: lines 100121-102528
- chunk_dc5c2749ae19_0043: lines 102529-104963
- chunk_65a64c813987_0044: lines 104964-107428
- chunk_41d038fea2ca_0045: lines 107429-109888
- chunk_df8ce08d9598_0046: lines 109889-112367
- chunk_6fc388108463_0047: lines 112368-114824
- chunk_8aecfb61f502_0048: lines 114825-117411
- chunk_22efca3b043a_0049: lines 117412-118975

## Synthesized Findings

### chunk_396ee3dec16e_0001 lines 1-2467

# Chunk Research: chunk_396ee3dec16e_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 1-2467

## Scope

This chunk is the opening segment of a generated AMD NBIO 7.0 register shift/mask header. It starts with the AMD permissive license, opens the include guard `_nbio_7_0_SH_MASK_HEADER`, and then exposes preprocessor constants for bitfield positions and masks. There are no C functions, structs, enums, executable statements, or storage definitions in this range.

## API Surface

The exported API is a flat macro namespace. Each hardware register field generally has two macros:

- `...__FIELD__SHIFT`: bit offset for the field.
- `...__FIELD_MASK`: bit mask for the field value in the containing register.

Visible address-block groups:

- `nbio_iohub_nb_nbcfg_nb_cfgdec` at lines 25-214: `NB_NBCFG0_*` PCI configuration, SMN index/data windows, scratch registers, DRAM slot registers, index/data mutexes, and performance counter control fields.
- `nbio_iohub_iommu_l2_iommul2cfg` at lines 217-655: `IOMMU_L2_0_*` PCI config, IOMMU capability, MSI, MSI mapping, MMIO-control, range, DSFX/DSSX/DSCX dummy, poison/DVM, IOHC stall, and SMMU ID register fields.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` at lines 659-1815: a mostly complete `BIF_CFG_DEV0_RC0_*` PCIe root-complex capability map, including standard config, bridge windows, PM, PCIe capability, MSI, SSID, MSI map, vendor-specific capability, virtual channel, device serial number, AER, link equalization lanes 0-15, and ACS fields.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` begins at line 1818 and continues through the chunk boundary: `BIF_CFG_DEV1_RC0_*` repeats the same root-complex style layout through `PCIE_VC0_RESOURCE_CAP` shift definitions.

Representative register families visible in the chunk:

- PCI identity/configuration: vendor ID, device ID, command, status, revision, class/prog interface, cache line, latency, header, BIST.
- Bridge/resource windows: base address, bus numbering, I/O base/limit, memory base/limit, prefetchable base/limit, interrupt line/pin, bridge control.
- Power and interrupt capabilities: PMI, MSI, MSI address/data, MSI mapping, PME/root status.
- PCIe control/status: device/link/slot/root capability and control/status registers, PCIe capability version/type, link speed/width, payload/read request sizes, LTR, OBFF, ARI, atomic operation support.
- Error reporting: AER uncorrectable/correctable status, masks, severity, header logs, root error command/status, error source IDs, TLP prefix logs.
- Virtual channel and link training: VC capability/control/status, VC0/VC1 resources for device 0, lane error status, and per-lane equalization controls for lanes 0-15.
- IOMMU/SMMU capability: IOMMU base/range/misc capability fields, MMIO control feature flags, SMMU IDR/IIDR/AIDR capability fields.

## Control Flow

There is no runtime control flow. The only compile-time control structure in this chunk is the include guard opened at lines 21-22. The closing `#endif` is outside this range.

The comments group macros by register and address block, but they do not affect compilation. Consumers are expected to combine `_SHIFT` and `_MASK` constants with register reads/writes elsewhere.

## State Model

This header does not own mutable program state. It models hardware state by naming bit positions in NBIO, IOMMU, SMMU, PCI, and PCIe configuration/MMIO registers.

Important state categories represented here:

- Enable/control bits such as PCI command enables, bus mastering, MMIO enable, PME, MSI, SERR, link retrain/disable, ACS controls, and IOMMU enable.
- Status bits such as master/target abort, parity/system errors, PCIe link training, DL active, PME pending/status, AER error status, VC negotiation pending, and lane equalization status.
- Address/range fields such as DRAM top/base, IOMMU MMIO base high/low, MSI address/data, bridge I/O and memory windows, and MSI mapping address.
- Capability descriptors such as PCIe capability headers, SMMU feature ID registers, IOMMU feature flags, VC capabilities, ACS capabilities, and AER capabilities.
- Indexed access helpers such as `NB_NBCFG0_NB_SMN_INDEX_*`, `NB_NBCFG0_NB_SMN_DATA_*`, and `NB_NBCFG0_NB_INDEX_DATA_MUTEX*`, which imply external users must serialize indexed register access correctly.

## Dependencies

Visible dependencies are minimal:

- No `#include` directives appear in this chunk.
- The macros depend on consumers knowing the corresponding register addresses, likely from companion NBIO register offset headers or generated register access helpers elsewhere in the AMDGPU tree.
- The macro naming contract depends on AMD register generator conventions: register prefix, field name, `__SHIFT`, and `_MASK`.
- Numeric constants use C integer literals with an `L` suffix for masks; callers must use types wide enough for 32-bit register masks.

## Risks

- Because this is a generated hardware contract, incorrect edits can silently corrupt register access throughout AMDGPU NBIO/IOMMU/PCIe code.
- Reserved fields are named and masked in several places. Generic read-modify-write code must preserve reserved bits unless hardware documentation says otherwise.
- Many status bits are likely write-1-to-clear or hardware-updated in the real registers; this header does not encode access semantics, so users must rely on register documentation or higher-level accessors.
- The `NB_NBCFG0_NB_INDEX_DATA_MUTEX*` fields indicate potential synchronization requirements for indexed data windows; using the SMN index/data macros without the proper mutex protocol can race other firmware/driver paths.
- Device 0 and device 1 register families have nearly identical macro shapes. Copy/paste use of a `DEV0` macro against a `DEV1` register, or the inverse, would compile but target the wrong bitfield namespace.
- The chunk contains only masks/shifts, not register offsets. A mask can be correct while a caller still uses it with an incompatible register address from another generation or block.

## Unresolved Cross-Chunk References

- The include guard opened at line 21 is not closed in this chunk.
- The full `BIF_CFG_DEV1_RC0_*` address block continues beyond line 2467.
- The chunk ends mid-register at `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP`: line 2467 defines `MAX_TIME_SLOTS__SHIFT`, but the remaining shift/mask definitions for that register and subsequent VC/resource registers are outside this range.
- Any register address definitions, accessors, and call sites that consume these macros are outside this chunk.


### chunk_dd7bdead4a45_0002 lines 2468-4970

# Chunk Research: chunk_dd7bdead4a45_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 2468-4970

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains C preprocessor constants that describe bit positions and bit masks for PCI/PCIe configuration-space and NBIO register fields. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP`, covers the tail of the Dev1 RC0 PCIe capability field definitions, then switches through address blocks for `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec`, `nbio_iohub_nb_pciedummy1_pciedummy_cfgdec`, `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, and the beginning of `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`. It ends inside `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`.

## APIs And Data Defined

- The API surface is macro-only. Names generally follow `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This requested range has 2,149 visible `#define` lines: 1,077 shift macros and 1,072 mask macros. The mismatch is expected because the requested line range starts and ends inside logical register groups.
- The first visible group is partial: `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP` only includes `PORT_ARB_TABLE_OFFSET__SHIFT` plus four masks; its earlier shift definitions are before line 2468.
- Dev1 RC0 PCIe capability coverage includes VC resources, device serial number, advanced error reporting, root error status, TLP/header logs, secondary PCIe capability, lane equalization for lanes 0-15, ACS capability/control, and related error-mask/severity fields.
- The PCIE dummy blocks define compact vendor/device, status/command, class/revision, and header-type masks for two dummy config decoders.
- The Dev0 EPF0 block initially uses unprefixed register names such as `COMMAND__BUS_MASTER_EN_MASK`, `STATUS__CAP_LIST_MASK`, and `PCIE_CAP__DEVICE_TYPE_MASK`. This is visible under the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block and differs from the later `BIF_CFG_DEV0_EPF1_0_*` prefix style.
- Dev0 EPF0 coverage includes standard PCI config header fields, PM capability, PCIe capability, MSI/MSI-X, vendor-specific capability, virtual channel, AER, BAR capability, power budget, DPA, secondary PCIe, ACS, ATS, Page Request, PASID, TPH requester, multicast, LTR, ARI, SR-IOV, and GPU IOV vendor-specific fields.
- GPU IOV vendor-specific macros cover SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/VCE and HVVM mailbox events, soft PF FLR reset control, HVVM mailbox DW0-DW2 handshake bits, context/FB allocation metadata, per-VF FB offset/size fields for VF0-VF15, and UVD/VCE/GFX scheduling doublewords.
- The Dev0 EPF1 block begins at line 4769 and covers the standard PCI header, vendor capability, PM capability, PCIe capability list/capability, and the beginning of `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`.

## Control Flow

There is no runtime control flow inside this chunk. The control-flow relevance is indirect:

1. Consumers include `nbio_7_0_sh_mask.h` together with the matching NBIO offset/default headers.
2. Driver code uses field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, and direct mask/shift operations.
3. Those helpers paste the register and field tokens into the macro names from this header.
4. The resulting constants select, extract, or update individual bits in MMIO or PCIe config-space register values.

Known direct include sites in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`. The macros in this exact chunk are therefore part of the compile-time contract used by AMDGPU NBIO, SOC15, and SMU10-related code, even though many individual fields may be referenced only through generated token-pasting patterns or by sibling ASIC tables.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware state layout in PCIe/NBIO registers. Any state change occurs only when a consumer uses these masks and shifts with a hardware read/write helper.
- Dev1 RC0 fields can affect or report PCIe virtual-channel setup, AER status/masking/severity, root error reporting, equalization state, lane error status, and ACS behavior.
- Dev0 EPF0 and EPF1 standard config fields describe command/status enables, BARs, class/revision identifiers, PM state, PCIe link/device capabilities, MSI/MSI-X tables, and SR-IOV-visible capabilities.
- GPU IOV fields describe virtualization control/status state: VF enable/count shadowing, interrupt enable/status bits, PF FLR trigger, mailbox valid/ack bits, per-VF framebuffer partition fields, and scheduling metadata.
- Masks with all-bit values such as `0xFFFFFFFFL` represent whole-register fields such as serial numbers, header/TLP logs, MSI masks/pending bits, and BAR or scheduling data words.

## Dependencies

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`, supplies register offsets. This chunk only supplies field layout.
- The matching default header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`, supplies reset/default values for related registers.
- The include guard and file-level license/header are outside this chunk but are required for the full header to compile cleanly.
- Consumers depend on AMDGPU register helpers and macros from surrounding driver infrastructure, including SOC15/NBIO read/write helpers and field update helpers.
- Several field groups mirror PCI Express capability structures. Correct interpretation also depends on PCIe architectural semantics for AER, VC, ACS, ATS, PASID, SR-IOV, MSI/MSI-X, and power-management capabilities.

## Risks And Invariants

- Exact macro names are part of the API. Renaming or prefix-normalizing the unprefixed Dev0 EPF0 macros would break token-pasting consumers even if the numeric masks stay unchanged.
- Every field needs a coherent shift/mask pair across the full file. This chunk alone has incomplete pairs at both boundaries because the line range starts in `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP` and ends in `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`.
- Numeric mask fidelity is critical. A wrong bit mask in command, status, AER, ACS, SR-IOV, or mailbox fields can silently program or report the wrong hardware bit.
- Repeated PCIe capability shapes are intentional. For example, BAR1-BAR6 control fields and lane 0-15 equalization fields repeat the same layout with different register names. Duplicate-looking masks should not be collapsed unless the generator and all token-pasting consumers are accounted for.
- Some field names encode hardware generation terminology, such as UVD/VCE scheduling fields and GPU IOV mailbox bits. Treating them as generic software abstractions risks changing ABI-facing or firmware-facing behavior.
- The unprefixed Dev0 EPF0 names are globally visible C macros. They can collide with generic names in other generated headers if include ordering changes, so the existing include topology is part of the practical contract.
- Because this is generated hardware-description data, manual edits are high risk and hard to validate without the original register database or hardware/ASIC tests.

## Unresolved Cross-Chunk References

- Lines before 2468 contain the start of `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP`, including its earlier shift definitions.
- Lines after 4970 contain the remaining masks for `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP` and the rest of the Dev0 EPF1 PCIe capability/configuration block.
- The full include guard, earlier NBIO register families, later NBIO register families, and closing `#endif` are outside this chunk.
- The exact register offsets for all fields are outside this file and must be resolved through `nbio_7_0_offset.h`.
- Runtime behavior depends on consumers in AMDGPU, SOC15, SMU10, virtualization, PCIe, and firmware-management code; this chunk only exposes the bitfield constants those consumers use.


### chunk_acd4d875fe30_0003 lines 4971-7420

# Chunk Research: chunk_acd4d875fe30_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 4971-7420

## Scope

This chunk is part of a generated AMDGPU NBIO 7.0 register field header. It exports C preprocessor constants only: every visible `#define` names either a field shift (`__SHIFT`) or a field mask (`_MASK`) for PCI/PCIe configuration-space registers. The constants are consumed as a compile-time API by register access helpers and driver code that combine this file with the matching offset header, especially `nbio_7_0_offset.h`, whose `cfgBIF_CFG_DEV0_*` register address macros share the same register names.

The chunk contains 2,106 macro definitions: 1,050 shift constants and 1,056 mask constants. There are no functions, structs, enums, inline helpers, runtime branches, or storage definitions in this line range.

## API Surface

The macro naming contract is the main API:

- `BIF_CFG_DEV0_EPF1_0_<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position of a field.
- `BIF_CFG_DEV0_EPF1_0_<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.
- The same pattern is repeated for `BIF_CFG_DEV0_EPF2_0_*`.
- Comments of the form `//BIF_CFG_DEV0_EPF*_0_<REGISTER>` delimit logical registers, but they do not compile into symbols.

Visible EPF1 coverage starts mid-register with the trailing masks for `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`, then continues through PCIe device/link control, MSI/MSI-X, vendor-specific capability, virtual-channel capability, AER, BAR sizing/control, power budget, DPA, secondary/link equalization, ACS/ATS/PASID/TPH/MC/LTR/ARI/SR-IOV, and a large AMD vendor-specific GPUIOV block.

Visible EPF2 coverage begins at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` and includes standard PCI config header fields, power management capability fields, SATA capability/IDP fields, vendor-specific scratch fields, AER fields, BAR sizing/control, power budget, DPA, ACS, and the beginning of ARI control.

## Control Flow

There is no executable control flow in this chunk. The only "flow" is the generated register layout order:

1. Finish the EPF1 `DEVICE_CAP` field masks that began before this chunk.
2. Define EPF1 PCIe capability, interrupt, error-reporting, virtualization, and vendor-specific field constants.
3. Switch address block to EPF2 at line 6509.
4. Define EPF2 PCI header/capability fields and extended capabilities through the first mask of `PCIE_ARI_CNTL`.

Any runtime behavior is outside this header. Consumers decide when to read, write, set, clear, or decode fields using these constants.

## State And Register Domains

The constants describe hardware state, not C state. Important domains visible in this chunk include:

- PCIe device/link state: device control/status, link capability/control/status, completion timeout, LTR, OBFF, target link speed, equalization, and link bandwidth/status flags.
- Interrupt configuration: MSI and MSI-X capability list, message control, address/data, mask, pending, table, and PBA fields.
- Error state and policy: AER uncorrectable/correctable status, mask, severity, first-error pointer, ECRC controls, multiple-header recording, TLP prefix logging, and header log registers.
- Address/resource state: standard base address registers, enhanced BAR capability/control fields, SR-IOV VF base addresses, BAR sizing, and GPUIOV per-VF framebuffer size/offset fields.
- Virtualization and isolation: SR-IOV VF enable/control/status/counts, ACS, ATS, PASID, ARI, GPUIOV mailbox/interrupt/reset/context/framebuffer/scheduler fields.
- Power and latency: PCI power management, power budget, DPA substate allocation, LTR latency fields, and link power management fields.
- EPF2-specific SATA capability and IDP index/data fields appear in this chunk, implying EPF2 represents a function with SATA-related config-space capability layout.

The EPF1 GPUIOV area is the densest visible state group. It includes SR-IOV shadow fields, interrupt enable/status bits for GFX/UVD/VCE and HVVM mailbox events, soft PF FLR control, mailbox data/valid/ack fields, PF/VF mailbox status bits, context location/offset, total framebuffer accounting, per-VF framebuffer partitions for VF0-VF15, and scheduler DWORD windows for UVD, VCE, and GFX.

## Dependencies And Integration

This header depends only on the C preprocessor. It has no includes in this chunk and does not reference external types.

Practical use depends on companion generated register address headers. For example, `nbio_7_0_offset.h` defines offsets such as `cfgBIF_CFG_DEV0_EPF1_0_DEVICE_CNTL`, `cfgBIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, and `cfgBIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL`; this chunk provides the field masks and shifts for those same register names. Consumers typically combine address macros with these field macros through AMDGPU register read/write helpers.

The chunk also depends on generated naming stability across ASIC revisions. Similar symbols appear in other NBIO revision headers, but numeric offsets and supported fields can differ by generation. Code should include the revision-specific offset and mask headers selected for the target ASIC.

## Risks

- Boundary truncation: line 4971 starts in the middle of `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`; the corresponding `MAX_PAYLOAD_SUPPORT_MASK` and all `DEVICE_CAP` shifts are in the previous chunk. Line 7420 ends before the remaining `BIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL` masks.
- Mask/shift pairing is mechanical but fragile. A typo in either half can silently corrupt bitfield encode/decode operations at runtime.
- Many `_MASK_MASK` names are intentional consequences of registers whose field names end in `MASK`, such as AER mask registers. String-based tooling must not collapse those names.
- Several masks use high bits such as `0x80000000L` and full-width `0xFFFFFFFFL`. Consumer code should use unsigned-width arithmetic where needed to avoid sign-extension surprises on unusual compilation paths.
- This file exposes raw hardware contracts. Writing fields such as FLR, SR-IOV enable, ACS redirects, mailbox valid/ack, BAR sizing, error masks/severity, or GPUIOV reset can change device behavior immediately; the header itself provides no sequencing or locking.
- GPUIOV and SR-IOV fields imply coordination between PF, VF, hypervisor/host, and firmware-facing paths. Misuse can break VF isolation, framebuffer partitioning, or mailbox protocols.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of EPF1 config-space definitions, including the address-block marker for EPF1, EPF1 standard header fields, PCIe capability list/capability, and the missing start of `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`.
- Next chunk is needed for the rest of `BIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL` and subsequent EPF2 registers after line 7420.
- Whole-file research should reconcile this chunk with `nbio_7_0_offset.h` so every register field group here has a matching register offset and consumers can distinguish field masks from address constants.
- Any semantic interpretation of access permissions, reset values, write-one-to-clear behavior, or hardware side effects is not encoded in this chunk and must come from the register specification, surrounding generated headers, or driver code that uses these symbols.


### chunk_9295b824f2eb_0004 lines 7421-9887

# Chunk Research: chunk_9295b824f2eb_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 7421-9887

## Scope

This chunk is a generated AMD NBIO 7.0 shift/mask header slice. It contains preprocessor `#define` constants only: field shift macros named `REGISTER__FIELD__SHIFT` and field mask macros named `REGISTER__FIELD_MASK`, with `//REGISTER` and `// addressBlock` comments delimiting generated register groups. There are no functions, structs, enums, storage objects, include directives, preprocessor conditionals, or executable statements in this range.

The range defines 2,136 macros. It starts with the final two mask macros for `BIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL`, then covers the full `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp` address blocks, and then starts `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`. The EPF5 content stops inside `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY`, before the last two severity masks and before the EPF5 corrected-error status block.

Macro distribution in this chunk:

- `BIF_CFG_DEV0_EPF2_0_*`: 2 macros, both trailing `PCIE_ARI_CNTL` masks whose shift definitions are before the chunk.
- `BIF_CFG_DEV0_EPF3_0_*`: 790 macros across 123 register groups, a complete endpoint-function configuration block.
- `BIF_CFG_DEV0_EPF4_0_*`: 790 macros across 123 register groups, a complete endpoint-function configuration block.
- `BIF_CFG_DEV0_EPF5_0_*`: 554 macros across 76 visible register groups, an incomplete endpoint-function configuration block.

## APIs And Data Defined

The API surface is the generated macro namespace consumed by AMDGPU register helpers. Callers pass a register token and field token to macros such as `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`; those helpers token-paste names like `BIF_CFG_DEV0_EPF3_0_COMMAND__BUS_MASTER_EN__SHIFT` and `BIF_CFG_DEV0_EPF3_0_COMMAND__BUS_MASTER_EN_MASK`.

The two complete blocks, EPF3 and EPF4, expose the same register-field layout. Major groups include:

- Standard PCI configuration header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, BARs 1-6, `ADAPTER_ID`, `ROM_BASE_ADDR`, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor and power-management capabilities: `VENDOR_CAP_LIST`, writable adapter ID, `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, serial-bus revision `SBRN`, frame-length adjustment `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability block: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe capability version 2 fields in `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI and MSI-X capability fields: MSI capability pointer, message control, message address/data, mask and pending registers, 64-bit data/mask/pending variants, MSI-X message control, table BAR/offset, and PBA BAR/offset.
- SATA capability and indirect-port fields: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, and `SATA_IDP_DATA`.
- PCIe extended capabilities: vendor-specific extended capability list/header/scratch registers; advanced error reporting list, uncorrectable error status/mask/severity, corrected error status/mask, AER capability/control, header logs, and TLP prefix logs.
- BAR enhanced capability and per-BAR controls: `PCIE_BAR_ENH_CAP_LIST`, `PCIE_BAR1_CAP` through `PCIE_BAR6_CAP`, and `PCIE_BAR1_CNTL` through `PCIE_BAR6_CNTL`.
- Power budget and DPA capabilities: power-budget extended capability list, data select, data, capability, DPA extended capability list, DPA capability, latency indicator, status, control, and substate power allocation 0-7.
- ACS and ARI capabilities: ACS extended capability list, ACS capability/control, ARI extended capability list, ARI capability, and ARI control.

The partial EPF5 block repeats the same layout through AER uncorrectable error severity. It includes the standard PCI header, PM capability, PCIe base capability, MSI/MSI-X, SATA, vendor-specific extended capability, and AER uncorrectable status/mask/severity groups visible up to line 9887. Its ACS, ARI, BAR enhanced, power-budget, DPA, corrected-error status/mask, AER capability/control, and log groups continue after the chunk.

## Control Flow

There is no local runtime control flow. The only ordering is generated declaration order:

1. Finish the already-open EPF2 ARI control register masks.
2. Emit a complete EPF3 endpoint-function config-space field map.
3. Emit a complete EPF4 endpoint-function config-space field map.
4. Start EPF5 and emit its field map through most of `PCIE_UNCORR_ERR_SEVERITY`.

Runtime control flow is in consumers that include the NBIO 7.0 offset and shift/mask headers, choose a register instance, and perform register reads, writes, or read-modify-writes. This chunk only supplies compile-time constants used by those paths.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read or write MMIO, update PCI config space, acquire locks, or mutate driver data structures.

The constants indirectly affect hardware state when used by consumer code to pack values into NBIO/PCIe registers or decode status bits. Fields in this range can influence or report:

- PCI command/status behavior such as I/O enable, memory enable, bus mastering, SERR, interrupt disable, parity and abort status, and capability-list presence.
- PCIe device/link capabilities and controls, including payload size, read-request size, relaxed ordering, no-snoop, correctable/nonfatal/fatal error reporting, link speed/width, ASPM, common clock, extended sync, retrain, hardware autonomous width/speed disable, and de-emphasis.
- MSI/MSI-X enablement, vector count, maskability, table/PBA BAR selection, and pending bits.
- SATA capability metadata and indirect data-port addressing.
- AER status, masks, severity policy, ECRC controls, multiple-header recording, and TLP/header logs.
- ACS/ARI routing and function grouping, plus DPA and power-budget reporting.

Because the macros are field masks and shifts only, they are meaningful only when paired with the matching register address definitions and correct access path for the NBIO 7.0 hardware block.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` supplies matching register offset macros. This chunk does not define any `mm*` or base-index address constants.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h` and `nbio_7_0_smn.h` are sibling generated NBIO 7.0 headers in the same directory and may supply reset/default or SMN-level metadata for adjacent NBIO code.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c` includes both `nbio_7_0_offset.h` and `nbio_7_0_sh_mask.h`, making it the direct NBIO 7.0 runtime consumer for many generated field names.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c` also includes both NBIO 7.0 offset and shift/mask headers.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h` includes the NBIO 7.0 offset and shift/mask headers for older power-management code paths.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c` and `dcn21_resource.c` include the matching offset header; those paths depend on NBIO address constants even if they do not include this specific shift/mask header directly.
- The generic helper macros in `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` define `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`, which are the token-paste API these generated names are designed for.
- The generated hardware register database is an external source of truth. The local file shows field names, bit positions, and masks, but not reset behavior, access permissions, side-effect rules, or legal values.

## Risks And Invariants

- Boundary risk: lines 7421-7422 are only two trailing masks for `BIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL`; the corresponding register comment and shift macros are before this chunk.
- Boundary risk: EPF5 is incomplete. Line 9887 ends at `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY__MC_BLOCKED_TLP_SEVERITY_MASK`; the `ATOMICOP_EGRESS_BLOCKED` and `TLP_PREFIX_BLOCKED_ERR` severity masks are immediately after the chunk, followed by corrected-error status fields.
- EPF3 and EPF4 are highly repetitive generated blocks. The core invariant is that each endpoint-function prefix must use its own `EPF3`, `EPF4`, or `EPF5` token consistently; a wrong instance token can compile while targeting the wrong generated symbol or register address pairing.
- Field shift and mask pairs must stay synchronized. A one-bit error can corrupt adjacent PCIe control bits, misreport capability/status fields, mask the wrong AER condition, or change error severity policy.
- Some hardware field names themselves contain `MASK`, producing generated names like `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. String tooling must distinguish the semantic field name from the generated `_MASK` suffix.
- Several masks cover high bits or full 32-bit registers and use the `L` suffix, such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0xFFF00000L`. Kernel code normally treats register values as 32-bit unsigned data, but ad hoc signed arithmetic around these constants would be brittle.
- PCIe configuration fields include write-one-to-clear status bits, read-only capability bits, writable control bits, masks, severities, and BAR fields. This generated header does not encode access type, so consumers must know whether a field is safe to write, preserve, clear, or only read.
- Extended capability list `NEXT_PTR` and `CAP_VER` fields must match the actual config-space layout. Incorrect masks can break capability walking or make downstream PCIe logic see malformed capabilities.
- AER uncorrectable error, mask, and severity fields are security and reliability sensitive. Misinterpreting these bits can hide data-link/protocol/completion errors, classify fatal errors as nonfatal, or overreport benign conditions.
- Manual edits are high risk because this file is generated-style hardware metadata and must remain synchronized with offset/default headers, hardware documentation, and cross-generation NBIO variants such as `nbio_7_7_0_sh_mask.h`.

## Unresolved Cross-Chunk References

- The EPF2 `PCIE_ARI_CNTL` register group begins before line 7421; this chunk only sees the final two mask definitions.
- Earlier NBIO 7.0 chunks define EPF0, EPF1, EPF2, and other preceding register blocks. Those are needed to compare the full endpoint-function repetition pattern and to understand why this chunk begins mid-register.
- The next chunk, beginning at line 9888, completes `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY`, adds EPF5 corrected-error/AER/log/BAR/power/DPA/ACS/ARI groups, and continues the generated file.
- File-level license text, include guard, earlier address blocks, later address blocks, and the final `#endif` are outside this range.
- Register offsets and base indices are unresolved here and must be taken from `nbio_7_0_offset.h`.
- Reset values, access permissions, side effects, legal enum values, and required PCIe/NBIO sequencing are not encoded in this chunk. They must be resolved from the hardware register database, PCIe specification semantics, or consumer driver code.


### chunk_18727fe2a3d5_0005 lines 9888-12361

# Chunk Research: chunk_18727fe2a3d5_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 9888-12361

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains preprocessor constants for PCI/PCIe configuration-space bitfields in the NBIF BIF config decoder blocks, not executable C code.

The requested range starts inside `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY`, with only the final two severity masks visible for EPF5. It then covers the rest of the visible EPF5 advanced PCIe capability tail, the complete visible `DEV0_EPF6_0` block, the complete visible `DEV0_EPF7_0` block, and the beginning of `DEV1_EPF0_0` through `BIF_CFG_DEV1_EPF0_0_DEVICE_CNTL2`. The chunk ends immediately before `BIF_CFG_DEV1_EPF0_0_DEVICE_STATUS2`.

The address-block comments visible in this chunk are:

- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` starting at line 10173.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` starting at line 11089.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` starting at line 12005.

## APIs And Data Defined

- The public surface is a set of `#define` constants named like `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- Each register field normally has a `__SHIFT` macro giving the bit offset and a matching `_MASK` macro giving the field mask. The suffix convention is part of the API used by AMD register helper macros and token-pasting accessors.
- EPF5 content in this range is the tail of PCIe extended capabilities: corrected-error status/mask, AER capability/control, AER header and TLP prefix logs, enhanced BAR capability/control for BAR1-BAR6, power budget, DPA, ACS, and ARI fields.
- EPF6 and EPF7 repeat a broader endpoint-function register layout: standard PCI config identity and command/status fields, revision/class/header/BIST fields, BARs, subsystem IDs, ROM/capability pointer, interrupt line/pin, vendor capability, power management, PCIe capability, device/link capabilities and controls, MSI/MSI-X, SATA capability and indexed data pair, vendor-specific extended capability, AER, enhanced BAR, power budget, DPA, ACS, and ARI.
- DEV1/EPF0 begins the same standard PCI and PCIe capability shape but this chunk reaches only through PCIe `DEVICE_CNTL2`; later capability fields are outside the line range.

Important field groups visible here include:

- Error reporting: command/status legacy PCI errors, PCIe device status/control enables, AER uncorrectable status/mask/severity, corrected status/mask, ECRC controls, header logs, and TLP prefix logs.
- Link training and link state: link speed/width, ASPM and power management controls, link disable/retrain/common clock/extended sync, negotiated speed/width, data-link active, bandwidth-management status, and Gen2 link control/status fields.
- Capability discovery: classic `CAP_ID`/`NEXT_PTR` lists and PCIe extended `CAP_ID`/`CAP_VER`/`NEXT_PTR` lists.
- Addressing and resource description: base address registers, ROM base address, enhanced BAR supported-size and BAR sizing/index fields.
- Interrupts: legacy interrupt line/pin plus MSI and MSI-X message-control, address/data, mask, pending, table, and PBA fields for EPF6 and EPF7.
- Power management: PMI status/control, power budget data and selectors, DPA capability/status/control, and per-substate power allocations.
- Isolation and function routing: ACS capability/control and ARI capability/control.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants consumed by driver code that reads, writes, or updates NBIO PCIe configuration registers.

The typical consuming flow is:

1. A source file includes the generated NBIO offset header and this matching shift/mask header.
2. Register-access macros identify a register by name and use the matching `__SHIFT` and `_MASK` constants to extract, compose, or update one bitfield.
3. MMIO or indirect config-space helpers perform the actual hardware read/write against the address supplied by the offset header.
4. Hardware state changes or status observations happen in the consuming code, not in this header.

Because the chunk is macro-only, branch behavior is entirely outside this range. However, incorrect masks or shifts here would alter later control-flow decisions that depend on decoded PCIe status, link status, AER status, power-management state, interrupt enablement, or capability bits.

## State And Data Effects

- This chunk has no mutable C state, no storage definitions, and no side effects.
- The constants define how consumers interpret or construct hardware register values for NBIO PCI/PCIe endpoint functions.
- Consumers can use these masks to affect hardware-visible state such as command enables, bus mastering, memory access, SERR/interrupt disable, FLR initiation, link retraining, completion timeout controls, LTR/OBFF/IDO enables, MSI/MSI-X enables and masks, AER masks/severities, BAR sizing state, DPA substates, ACS controls, and ARI controls.
- Status fields decoded with these masks report hardware state such as parity/abort/system errors, PCIe correctable and uncorrectable errors, link training and negotiated width/speed, data-link active, pending transactions, PME status, MSI pending bits, DPA substate status, and AER header/TLP-prefix logs.
- Register groups are duplicated across endpoint functions. The same bit semantics recur under different prefixes (`DEV0_EPF6_0`, `DEV0_EPF7_0`, `DEV1_EPF0_0`), so the prefix selects the hardware function while the suffix selects the field.

## Dependencies

- This file depends on matching generated NBIO register offset definitions, likely in `nbio_7_0_offset.h`, to provide register addresses for the field masks defined here.
- Consumers depend on AMDGPU/NBIO register helper macros that combine offsets, masks, and shifts for read-modify-write operations. Those helpers are outside this chunk.
- The field names and masks mirror PCI, PCI Express, PCIe Advanced Error Reporting, MSI, MSI-X, ACS, ARI, DPA, power budget, and SATA capability layouts. Correct use depends on the PCIe capability chain and endpoint-function mapping established by the surrounding generated register map.
- The chunk is part of a larger include guard and generated header. Declarations before line 9888 and after line 12361 provide neighboring endpoint functions, earlier fields in EPF5, later fields in DEV1/EPF0, and the final `#endif`.
- Absolute behavior depends on NBIO 7.0 hardware semantics. The header does not document reset values, access permissions, write-one-to-clear behavior, side effects, or whether a field is read-only versus writable.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit error in a mask or shift can silently corrupt register programming or status decoding.
- The naming convention is also an invariant. Token-pasting users expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms; renaming fields can break compilation even if numeric values are unchanged.
- The range is not a standalone logical unit. It starts after most of `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY` and ends before `BIF_CFG_DEV1_EPF0_0_DEVICE_STATUS2`, so chunk-local completeness checks would report false gaps.
- Many repeated fields are intentional copies across endpoint functions. Automated duplicate detection must include the register prefix before deciding that repeated masks are suspicious.
- Some fields have reserved or broad masks, such as full 32-bit header/TLP logs, full-width scratch fields, reserved status fields, and BAR/base-address masks. Simplifying or narrowing them without the hardware spec would be unsafe.
- Several fields control disruptive hardware behavior: `INITIATE_FLR`, `RETRAIN_LINK`, `LINK_DIS`, AER masks/severities, MSI/MSI-X enables, ACS controls, ARI controls, and atomic/IDO/LTR/OBFF controls. Misusing the macros in consumers can affect enumeration, error handling, isolation, interrupts, or link stability.
- Header generation order appears to follow PCI/PCIe capability layout. Reordering blocks is usually harmless for preprocessing but may make generated-diff review and cross-header alignment much harder.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY` is before this chunk; only its final two masks are visible here.
- The standard PCI config header and earlier PCIe capability fields for EPF5 are outside this range, so EPF5 cannot be described as complete from this chunk alone.
- `DEV1_EPF0_0` continues after line 12361 with `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, likely later status/capability and extended-capability groups; those are not covered here.
- The offset macros that locate these registers are outside this chunk, so absolute register addresses and base-index selection cannot be verified here.
- Consuming driver functions that read or write these fields are outside this chunk. Access type, locking, reset sequencing, and error-handling behavior must be researched in the NBIO/PCIe AMDGPU implementation files.
- The generator or hardware register database that produced this header is not visible, so there is no chunk-local way to verify whether omitted or reserved bits are intentional.


### chunk_20cc113c121f_0006 lines 12362-14818

# Chunk Research: chunk_20cc113c121f_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 12362-14818

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV1_EPF*_0_*` register names. The range starts at `BIF_CFG_DEV1_EPF0_0_DEVICE_STATUS2` after earlier EPF0 base PCIe capability fields, covers the rest of visible EPF0 capability and extended capability fields, covers the complete visible EPF1 function block, and covers EPF2 from `VENDOR_ID` through `PCIE_TLP_PREFIX_LOG0`.

The range is data-only generated header content. It has no structs, enums, functions, inline helpers, executable statements, include directives, or include-guard boundaries. Within the requested lines there are 2,132 `#define` lines, split evenly between 1,066 `__SHIFT` constants and 1,066 `_MASK` constants, plus 321 register/comment markers.

## APIs And Data Defined

- The public API surface is a set of macro pairs named like `BIF_CFG_DEV1_EPF1_0_COMMAND__BUS_MASTER_EN__SHIFT` and `BIF_CFG_DEV1_EPF1_0_COMMAND__BUS_MASTER_EN_MASK`.
- `__SHIFT` macros provide the bit position for a named field. `_MASK` macros provide the already-shifted field mask, usually with an `L` suffix.
- The macros are field definitions only. The matching register offsets are in `nbio_7_0_offset.h`, where this same register family uses `cfgBIF_CFG_DEV1_EPF*_0_*` names.
- EPF0 content in this range begins after its `DEVICE_CAP2` and `DEVICE_CNTL2` definitions and includes PCIe 2.0 status/control, MSI/MSI-X, SATA, vendor-specific, virtual-channel, advanced error reporting, BAR capability, power-budgeting, dynamic power allocation, secondary PCIe, ACS, LTR, and ARI fields.
- EPF1 content starts at `// addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp` and defines a full PCI function-style field set: vendor/device IDs, command/status, class/revision fields, BARs, adapter/ROM/capability pointers, interrupt/min/max latency fields, vendor and power-management capability fields, USB-related SBRN/FLADJ/DBESL fields, PCIe capability/device/link fields, MSI/MSI-X, SATA, vendor-specific fields, advanced error reporting, BAR capability, power-budgeting, DPA, ACS, and ARI.
- EPF2 content starts at `// addressBlock: nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` and repeats the same early PCI function and PCIe/AER pattern through `BIF_CFG_DEV1_EPF2_0_PCIE_TLP_PREFIX_LOG0`.
- Repeated field groups are intentionally regular across EPF0, EPF1, and EPF2. Examples include `COMMAND` access enables, `STATUS` error/signaling bits, `PMI_*` power-management fields, `DEVICE_CAP*` and `LINK_*` PCIe capability fields, MSI/MSI-X fields, AER uncorrectable/correctable status/mask/severity fields, header-log words, and TLP-prefix log words.

## Control Flow

There is no runtime control flow in this chunk. Consumers use the macros through token-pasting register helpers and MMIO/config-space access helpers.

The typical consuming flow is:

1. A NBIO 7.0 source file includes `nbio_7_0_offset.h` and this `nbio_7_0_sh_mask.h` header.
2. Code reads a register value through helpers such as `RREG32`, `RREG32_PCIE`, `RREG32_PCIE_EXT`, or SOC15 register-entry helpers, using an offset macro from the matching offset header.
3. Code extracts or updates a field through helper macros such as `REG_FIELD_MASK`, `REG_FIELD_SHIFT`, `REG_GET_FIELD`, `REG_SET_FIELD`, `SOC15_REG_FIELD`, or `SOC15_REG_FIELD_VAL`, which paste `reg##__##field##_MASK` and `reg##__##field##__SHIFT`.
4. The generated constants in this chunk determine which bits are preserved, cleared, set, interpreted as status, or interpreted as capability data.

This chunk therefore affects runtime behavior indirectly. Incorrect shift or mask data can change PCIe link negotiation handling, MSI/MSI-X programming, PCI power-management interpretation, AER reporting, BAR sizing/control, DPA allocation, ACS policy, ARI forwarding, and diagnostic error-log decoding.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants describe hardware register bit layout for PCIe endpoint functions on NBIO device 1, endpoint functions 0-2.
- Consumers may use the fields to read status state, such as link state, equalization phase status, MSI pending bits, AER uncorrectable/correctable status bits, power-budget data, DPA status, ACS capability, and ARI capability.
- Consumers may use the fields to write control state, such as command register enables, power-management control/status, PCIe device/link control, MSI/MSI-X enable and mask bits, AER masks/severity/ECRC controls, BAR control fields, DPA control and substate allocations, ACS control, and ARI control.
- Several registers expose full-width diagnostic words, for example AER header logs and TLP-prefix logs. Their mask/shift pairs intentionally cover all 32 bits.
- The EPF blocks are function-scoped state descriptions. A token or prefix mix-up between `EPF0`, `EPF1`, and `EPF2` would still compile in many cases but would describe or manipulate a different endpoint function's register layout.

## Dependencies

- Direct includers of this header visible in the AMD DRM tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; it supplies `cfgBIF_CFG_DEV1_EPF*_0_*` offsets for the register names whose fields are defined here.
- Field access depends on common AMDGPU macros in `amdgpu.h`, including `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- SOC15-style register table code can consume masks/shifts through `SOC15_REG_FIELD` and related macros in `soc15.h`.
- PCIe register access depends on AMDGPU accessors such as `amdgpu_reg_pcie_rd32`, `amdgpu_reg_pcie_wr32`, `amdgpu_reg_pciep_rd32`, `amdgpu_reg_pciep_wr32`, `amdgpu_reg_pcie_ext_rd32`, and `amdgpu_reg_pcie_ext_wr32`, selected by the wrapper macro used by the caller.
- Closely related generated NBIO headers such as `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h` define similar register families with ASIC-specific field differences; they are useful for comparison but are not interchangeable contracts.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Any manual change to a shift or mask can silently corrupt a bitfield extraction or update.
- Each field requires a consistent pair: `REG__FIELD__SHIFT` must match `REG__FIELD_MASK`. A mismatched pair will compile but extract, clear, or set the wrong bit range.
- Token-pasting consumers require exact spelling. Renaming fields, changing the double-underscore convention, or changing EPF prefixes breaks macro expansion or changes the target register family.
- The repeated EPF0/EPF1/EPF2 layouts are easy to copy incorrectly. A field that is valid for one EPF block may not be present at the same line-range boundary for another block, especially because this chunk starts in the middle of EPF0 and ends in the middle of EPF2.
- Some fields are reserved by design, for example `DEVICE_STATUS2__RESERVED` and NBIO 7.0 `LINK_CAP2__RESERVED`. Later ASIC headers split those reserved ranges into named PCIe features, so blindly porting definitions between NBIO versions is risky.
- AER status, mask, and severity registers use similarly named fields with different semantic suffixes. Confusing `*_STATUS`, `*_MASK`, and `*_SEVERITY` definitions could invert error reporting behavior or severity classification.
- Write-one-to-clear or hardware-owned status semantics are not encoded in this header. A field mask being present does not imply ordinary read/modify/write behavior is safe.
- The chunk is not a syntactically meaningful standalone header section. It lacks the file's opening guard and closing `#endif`, and it cuts through generated register blocks at both ends.

## Unresolved Cross-Chunk References

- The beginning of EPF0 is before this range. Earlier EPF0 definitions include `VENDOR_ID` through the start of `DEVICE_CAP2`/`DEVICE_CNTL2`, so this chunk cannot fully describe EPF0 by itself.
- EPF2 continues after line 14818 with `PCIE_TLP_PREFIX_LOG1`, `PCIE_TLP_PREFIX_LOG2`, `PCIE_TLP_PREFIX_LOG3`, BAR capability/control fields, power-budgeting, DPA, ACS, and ARI fields.
- Later endpoint functions or other NBIO address blocks may appear after this range; this chunk only proves visible EPF0-EPF2 content.
- The matching numeric register offsets and address-space selection are outside this chunk in `nbio_7_0_offset.h`.
- The actual runtime call sites that read or write these specific EPF fields are outside the requested range; this header only exposes the bit layout.
- The generator or authoritative register database for NBIO 7.0 is not visible here, so reserved-field intent, hardware access type, reset values, and side effects cannot be verified from this chunk alone.


### chunk_e4a789e6007e_0007 lines 14819-17240

# Chunk Research: chunk_e4a789e6007e_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 14819-17240

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header slice. It contains C preprocessor constants only; there are no functions, structs, variables, or executable statements. The visible API contract is the standard generated field naming scheme:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range starts inside the `BIF_CFG_DEV1_EPF2_0` PCIe configuration-space extended capability block, at `PCIE_TLP_PREFIX_LOG1`, after the first TLP prefix log register was defined in the previous chunk. It then covers BAR enhancement, power budget, dynamic power allocation, ACS, and ARI fields for endpoint function `DEV1_EPF2_0`.

The chunk then enters two PCIe bridge/root-port address blocks:

- `nbio_pcie0_bifplr0_cfgdecp`: a complete `BIFPLR0_0` PCIe bridge/root-port configuration and extended-capability mask set through `PCIE_ESM_CAP_7`.
- `nbio_pcie0_bifplr1_cfgdecp`: the beginning of the next repeated bridge/root-port instance, `BIFPLR1_0`, through the first nine `SLOT_CAP` shifts.

## APIs And Register Groups

The exported API is a collection of compile-time bitfield constants consumed with companion register address definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`.

Visible `BIF_CFG_DEV1_EPF2_0` groups:

- `PCIE_TLP_PREFIX_LOG1` through `LOG3`: 32-bit TLP prefix log fields. `LOG0` is a cross-chunk predecessor.
- BAR enhanced capability list and BAR1-BAR6 capability/control fields: capability ID/version/next-pointer, supported BAR sizes, BAR index, total BAR count, and selected BAR size.
- Power budget enhanced capability fields: data selector, base power, scale, PM state/substate, type, rail, and system allocation.
- Dynamic Power Allocation fields: DPA capability, latency indicator, status, control, and substate power allocation registers 0-7.
- Access Control Services fields: ACS enhanced capability list, ACS capability bits, and ACS control enable bits for source validation, translation blocking, peer-to-peer redirect, upstream forwarding, egress control, and direct translated peer-to-peer behavior.
- Alternative Routing-ID Interpretation fields: ARI enhanced capability list, ARI capability bits, next function number, and ARI control function group fields.

Visible `BIFPLR0_0` groups:

- PCI conventional and bridge configuration fields: vendor/device IDs, command/status, revision/class/prog-interface, cache line, latency, header/BIST, primary/secondary/subordinate bus numbers, I/O windows, memory windows, prefetchable memory windows, capability pointer, interrupt line/pin, bridge control, and extended bridge control.
- Power management and PCIe capability fields: PMI capability list/capability/status-control, PCIe capability list, device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, and PCIe capability version 2 registers.
- MSI and identity fields: MSI capability list/control/address/data, SSID capability, MSI map capability and map address registers.
- Vendor-specific and Virtual Channel fields: VSEC list/header/scratch registers, VC capability, port VC control/status, and VC0/VC1 resource capability/control/status fields.
- Device serial number and Advanced Error Reporting fields: device serial number low/high words, AER enhanced capability, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- PCIe secondary extended capability fields: link control 3, lane error status, lane 0-15 equalization controls, ACS, multicast, L1 PM substates, Downstream Port Containment, and Root Port PIO status/mask/severity/system-error/exception/logging fields.
- ESM fields: ESM enhanced capability list, headers, status/control, and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, which enumerate supported Equalization/Symbol-rate Mode bits from low speed entries through `ESM_28P0G`.

Visible `BIFPLR1_0` groups:

- The beginning of a repeated bridge/root-port instance with the same conventional PCI and PCIe capability structure as `BIFPLR0_0`.
- Complete visible groups include vendor/device IDs, command/status, class/revision/header/BIST, bus numbering, I/O and memory windows, interrupt/bridge controls, PMI capability/status, PCIe capability, device capability/control/status, link capability/control/status.
- The chunk ends inside `BIFPLR1_0_SLOT_CAP` after shifts through `SLOT_PWR_LIMIT_SCALE`; the remaining `SLOT_CAP` shifts and all corresponding masks are in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor exposes constants, and all behavior happens in downstream C code that includes this header.

The practical use flow is:

1. NBIO/amdgpu code includes `nbio/nbio_7_0_sh_mask.h`.
2. Code chooses a register address from `nbio_7_0_offset.h`, using names such as `cfgBIF_CFG_DEV1_EPF2_0_PCIE_BAR_ENH_CAP_LIST`, `cfgBIFPLR0_0_LINK_STATUS`, or `cfgBIFPLR1_0_LINK_STATUS`.
3. Register helper macros or explicit bit operations combine the visible `*_MASK` and `*_SHIFT` values to compose writes or decode reads.
4. Hardware state changes through PCI config/MMIO access outside this file.

Direct include sites visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.

## State And Semantics

This chunk defines immutable compile-time constants. It does not allocate storage, retain runtime state, or perform synchronization.

The modeled state is hardware register state:

- PCIe endpoint capability state for `BIF_CFG_DEV1_EPF2_0`: BAR sizing/selection, power budget reporting, dynamic power allocation substates, ACS policy, ARI capability, and error-log TLP prefix values.
- PCI bridge/root-port configuration state for `BIFPLR0_0` and the visible prefix of `BIFPLR1_0`: command enables, bridge decode windows, bus numbering, reset/bridge control, interrupt configuration, status/error flags, and capability-chain pointers.
- PCIe link and device state: payload/read-request sizes, relaxed ordering, extended tags, no-snoop, link speed/width, ASPM/PM controls, retraining, link bandwidth interrupts/status, and slot/root PME controls.
- Error handling and logging state: conventional PCI status bits, AER uncorrectable/correctable status/mask/severity, root error command/status, source IDs, header logs, TLP prefix logs, DPC status/control, and RP PIO status/masks/logs.
- Power-management state: PMI power state, PME enables/status, auxiliary power, L1 PM substate capability/control, DPA substates, power budget fields, and link clock power management controls.
- Routing/isolation state: ACS, ARI, multicast, virtual channel mappings, port arbitration controls, MSI/MSI-map address fields, and secondary bus/window decode controls.
- High-speed link training/ESM state: per-lane equalization controls and ESM capability bitmaps for many enumerated speeds.

Repeated groups are central to the semantics. `BIFPLR1_0` mirrors the visible `BIFPLR0_0` conventional and PCIe capability layout, and lane-equalization registers repeat for lanes 0-15. Consumer code must use the instance-specific macro names rather than assuming one root-port instance applies to another.

## Dependencies

This header depends only on the C preprocessor and its surrounding include guard, but its constants are useful only with other generated and driver-side components:

- `nbio_7_0_offset.h` supplies the matching `cfg*` register addresses for the `BIF_CFG_DEV1_EPF2_0`, `BIFPLR0_0`, and `BIFPLR1_0` names in this chunk.
- AMDGPU/NBIO register access helpers supply the read/write path that applies these masks and shifts to PCI config or MMIO values.
- `amdgpu/nbio_v7_0.c` and `amdgpu/soc15.c` include this header for NBIO 7.0 hardware programming paths.
- Power-management code under `pm/powerplay/hwmgr/smu10_inc.h` includes the same mask definitions when building SMU10/NBIO-related register tables.
- Correctness depends on generated ASIC register data matching the NBIO 7.0 hardware specification; the header itself has no validation logic.

## Risks And Edge Cases

- The chunk starts at `BIF_CFG_DEV1_EPF2_0_PCIE_TLP_PREFIX_LOG1`; `LOG0` and the preceding AER capability/header-log context are in the previous chunk. A merged per-file report should connect the four TLP prefix log registers and the preceding AER group.
- The chunk ends inside `BIFPLR1_0_SLOT_CAP`, before `ELECTROMECH_INTERLOCK_PRESENT`, `NO_COMMAND_COMPLETED_SUPPORTED`, `PHYSICAL_SLOT_NUM`, and all `SLOT_CAP` masks for `BIFPLR1_0`. This register contract is incomplete in this chunk alone.
- Several fields are full-width or high-bit masks, such as `0xFFFFFFFFL`, `0xFF000000L`, and `0x80000000L`. Consumers should treat register values as unsigned-width hardware values to avoid signedness surprises.
- The generated names include fields whose semantic polarity is easy to misuse, including mask registers named `*_MASK`, status fields named `*_STATUS`, severity fields, and write/control enables. The double use of the word `MASK` in names such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` is intentional generated naming.
- Registers in the PCI and PCIe capability space often contain mixed read-only status, writable control, and write-one-clear status bits. A broad read-modify-write using the wrong mask can accidentally clear error state or change link/power behavior.
- Bridge decode window fields split addresses across low/upper registers, especially I/O, memory, and prefetchable memory windows. Consumers must compose them with the companion offset/register width expectations, not from this chunk alone.
- Repeated bridge/root-port instances have almost identical fields. Copying a `BIFPLR0_0` macro into code intended for `BIFPLR1_0`, or using an endpoint `BIF_CFG_DEV1_EPF2_0` macro with a bridge-port address, would compile but target the wrong hardware field.
- ESM capability registers are dense bitmaps with many similarly named speed fields. Off-by-one errors in generated or consuming code would be hard to see in review because neighboring masks differ only by bit position or decimal speed suffix.
- Some capability list fields expose only `CAP_ID`, `CAP_VER`, and `NEXT_PTR`. The chunk does not define valid capability IDs, values, or sequencing rules; downstream code must rely on PCIe specifications or hardware programming guides.

## Unresolved Cross-Chunk References

- Previous chunk: completes the earlier `BIF_CFG_DEV1_EPF2_0` AER section, including `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0-3`, and `PCIE_TLP_PREFIX_LOG0`.
- Next chunk: completes `BIFPLR1_0_SLOT_CAP`, then likely continues `BIFPLR1_0` slot/root/device-capability-v2/MSI/vendor/VC/AER/secondary/DPC/ESM fields analogous to `BIFPLR0_0`.
- Address values are not in this chunk. They come from `nbio_7_0_offset.h`, which contains `cfgBIF_CFG_DEV1_EPF2_0_*`, `cfgBIFPLR0_0_*`, and `cfgBIFPLR1_0_*` register-address definitions.
- Register helper macros and call sites that interpret these constants are outside the requested range, mainly in AMDGPU/NBIO and SOC15 code.
- Hardware value enumerations, reset values, access types, and side effects are not encoded here. This chunk only provides bit positions and masks.


### chunk_4af8c43b4555_0008 lines 17241-19645

# Chunk Research: chunk_4af8c43b4555_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 17241-19645

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains C preprocessor constants for bitfield positions and masks in PCIe bridge/root-port configuration registers. The range is data-only: no functions, structs, enums, inline helpers, or executable statements appear here.

The chunk starts inside the `BIFPLR1_0_SLOT_CAP` register definition, continues through the rest of many `BIFPLR1_0` PCIe capability and extended capability field definitions, switches at line 18724 to the `nbio_pcie0_bifplr2_cfgdecp` address block, and then defines the early/middle `BIFPLR2_0` field map through the first line of `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0`.

Visible content is grouped by register comments such as `//BIFPLR1_0_SLOT_CNTL` and `//BIFPLR2_0_PCIE_UNCORR_ERR_STATUS`. The requested range contains 2,174 `#define` directives across 229 visible comment groups: 1,083 `__SHIFT` constants and 1,091 mask constants.

## APIs And Data Defined

- The public API surface is a large set of preprocessor macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros provide the least-significant bit position for a field, for example `BIFPLR1_0_SLOT_CNTL__HOTPLUG_INTR_EN__SHIFT 0x5` and `BIFPLR2_0_PCIE_ROOT_ERR_STATUS__ADV_ERR_INT_MSG_NUM__SHIFT 0x1b`.
- `_MASK` macros provide the bitmask for that field, for example `BIFPLR1_0_SLOT_CNTL__HOTPLUG_INTR_EN_MASK 0x0020L` and `BIFPLR2_0_PCIE_ROOT_ERR_STATUS__ADV_ERR_INT_MSG_NUM_MASK 0xF8000000L`.
- Unlike offset headers, this chunk does not define register addresses or base indexes. It must be paired with `nbio_7_0_offset.h` for register location and with MMIO/PCIe access helpers for reads and writes.

Major visible register families include:

- `BIFPLR1_0` PCIe slot/root/device/link capability registers: slot control/status, root control/status, second device/link/slot capability blocks, MSI capability and message data/address fields, SSID, MSI mapping, vendor-specific extended capability, virtual channel capability/control/status, VC0/VC1 resource controls, device serial number, advanced error reporting, secondary PCIe capability, lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM capability blocks.
- `BIFPLR1_0` error and diagnostic fields: uncorrectable/correctable error status, masks, severity, advanced error capability/control, TLP header logs, root error command/status, source IDs, TLP prefix logs, DPC state, RP PIO masks/severity/system-error/exception routing, RP PIO header/prefix logs, and ESM status/control/capability data.
- `BIFPLR2_0` conventional PCI/PCIe bridge configuration fields: vendor/device IDs, command/status, revision/class/prog-interface, cache-line/latency/header/BIST, bus number and latency, I/O and memory base/limit windows, secondary status, prefetchable windows, capability pointer, interrupt line/pin, bridge controls, power-management capability/status/control, PCIe capability, device/link/slot/root capability/control/status, MSI, SSID, MSI mapping, vendor-specific extended capability, virtual channel capability/resource controls, device serial number, and advanced error reporting through `PCIE_TLP_PREFIX_LOG0`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence compiled code through expansion in register helper macros.

The typical consuming flow is:

1. A NBIO 7.0 consumer includes `nbio_7_0_offset.h` and `nbio_7_0_sh_mask.h`.
2. Code reads a register using an address macro such as `mm...`, `cfg...`, or a SOC15/PCIe helper from the offset header.
3. A helper such as `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32_FIELD15`, or a hand-written mask/shift expression uses the field macros from this header.
4. The resulting value is written back to hardware or interpreted as PCIe/NBIO state.

The chunk therefore affects control flow indirectly. A wrong mask or shift can make a caller branch on the wrong PCIe status bit, program the wrong enable bit, clear the wrong error bit, or mis-route an interrupt/error handling path while still compiling cleanly.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to extract, set, clear, or test hardware register fields.
- Hardware state reached through consumers includes PCIe bridge command/status bits, link speed/width/training/equalization state, hotplug slot controls, PME/root status, MSI address/data controls, virtual channel arbitration and resource mapping, advanced error reporting masks/severities/status, DPC and RP PIO state, ACS policy bits, multicast controls, L1 power-management timing/control bits, and ESM capability/status/control fields.
- Many status fields are likely write-one-to-clear or hardware-owned in the PCIe configuration space, but this header only supplies field geometry. The access semantics must come from the PCIe/NBIO hardware specification and the caller.
- Several full-width log fields use `0xFFFFFFFFL` masks, including TLP header and prefix log registers. Consumers must treat those as data payload fields rather than individual control bits.

## Dependencies

- Direct local includes of this header appear in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching address/default dependencies are `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`.
- `nbio_v7_0.c` shows the common use pattern for this family of macros: read a NBIO/PCIe register, use `REG_SET_FIELD` or mask/shift constants from this header, then write the modified value back.
- `soc15.c` includes this header as part of broader SOC15 ASIC setup alongside other generated IP offset and mask headers.
- `smu10_inc.h` includes the same NBIO 7.0 generated headers for PowerPlay/SMU10 code that needs NBIO register definitions.
- Related generated comparison points exist in sibling NBIO revisions such as `nbio_7_2_0_sh_mask.h` and `nbio_7_7_0_sh_mask.h`, but this file is the NBIO 7.0 field contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a mask or shift can silently corrupt PCIe/NBIO register programming while preserving compilation.
- Field names are part of a token-pasting API. Callers and helper macros rely on exact register and field spelling, including instance prefixes such as `BIFPLR1_0` versus `BIFPLR2_0`.
- Shift and mask pairs must remain consistent. A field's mask should cover the same bit range implied by its shift; mismatched pairs can make `REG_SET_FIELD`-style helpers lose data or overwrite adjacent bits.
- The two visible root-port blocks are similar but not interchangeable. Copying a `BIFPLR1_0` field macro into a `BIFPLR2_0` access, or vice versa, can compile if field names line up elsewhere but would describe the wrong register instance.
- Reserved fields appear throughout the range, often with broad masks such as `0xFFFFL` or `0xFFFFFFFFL`. Consumers should not infer that reserved bits are safe to write merely because masks are defined.
- PCIe error-status, root-error, DPC, and RP PIO masks are especially sensitive because clearing, masking, or changing severity on the wrong bit can hide hardware faults or generate incorrect system-error behavior.
- This range is not a standalone header slice. It starts and ends in the middle of register groups, so chunk-local validators will see incomplete groups at both boundaries.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk contain the start of `BIFPLR1_0_SLOT_CAP`, including its comment header and early field definitions. This chunk starts at `BIFPLR1_0_SLOT_CAP__ELECTROMECH_INTERLOCK_PRESENT__SHIFT`.
- Lines immediately after this chunk contain `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0__TLP_PREFIX_MASK`, the remaining `BIFPLR2_0` TLP prefix logs, secondary PCIe capability, link control 3, lane error/equalization controls, and later capability groups.
- The include guard, license, and earlier NBIO 7.0 field definitions are outside this range; this chunk cannot be parsed as a complete standalone header.
- Register offsets for the visible field groups are outside this file's field data and must be resolved through `nbio_7_0_offset.h`, for example `cfgBIFPLR1_0_SLOT_CNTL` and `cfgBIFPLR2_0_PCIE_UNCORR_ERR_STATUS`.
- Runtime meaning of write semantics, reset values, side effects, and PCIe capability chaining requires neighboring generated headers, the NBIO hardware specification, and consumer code in the AMDGPU NBIO/SOC15/SMU paths.


### chunk_ec46b9bd7400_0009 lines 19646-22055

# Chunk Research: chunk_ec46b9bd7400_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 19646-22055

## Scope

This chunk is a generated AMD NBIO 7.0 register field shift/mask header segment. It contains C preprocessor constants only: no functions, structs, inline helpers, executable branches, or runtime data objects. The constants describe PCI/PCIe configuration-space bitfields for BIF port/root-port register blocks.

The range starts in the middle of `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0`, containing only its `TLP_PREFIX_MASK` at line 19646. It then completes the later portion of the `BIFPLR2_0_PCIE` enhanced capability/register field set and transitions at line 20568 into `addressBlock: nbio_pcie0_bifplr3_cfgdecp`. The range ends in the middle of `BIFPLR3_0_PCIE_ESM_CAP_1`, after masks through `ESM_10P3G_MASK`; the rest of that ESM capability register continues in the next chunk.

Major register families visible in this chunk:

- Tail of `BIFPLR2_0_PCIE_TLP_PREFIX_LOG*`, then `BIFPLR2_0_PCIE_SECONDARY_ENH_CAP_LIST`, Gen3 link control, lane error status, lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM fields.
- Start and most of the PCI/PCIe configuration register set for `BIFPLR3_0`, including standard PCI header fields, bridge bus/base/limit controls, interrupt and bridge controls, PCI PM capability, PCIe capability, device/link/slot/root capability-control-status registers, MSI/SSID/MSI map, vendor-specific capability, VC resources, device serial number, AER, secondary PCIe capability, lane equalization controls, ACS, multicast, L1 PM substates, DPC, RP PIO, and the beginning of ESM.

## APIs

The API surface is the macro namespace exported by this header. Each hardware field is represented by one or both of these generated constants:

- `REGISTER__FIELD__SHIFT` gives the starting bit position for packing or extracting a field.
- `REGISTER__FIELD_MASK` gives the bit mask for selecting the field in a register value.

The visible macro prefixes expose two PCIe logical port/register-block instances:

- `BIFPLR2_0_PCIE_*` macros cover the later enhanced PCIe capability fields for BIFPLR2 instance 0.
- `BIFPLR3_0_*` and `BIFPLR3_0_PCIE_*` macros cover standard PCI configuration and enhanced PCIe capability fields for BIFPLR3 instance 0.

Consumers normally pair these field macros with register offset macros from `nbio_7_0_offset.h` and with AMDGPU register access helpers that perform read/modify/write, masking, shifting, and MMIO or configuration-space access. This chunk does not define register addresses, field value enums, access methods, reset defaults, or programming sequences.

## Control Flow

There is no executable control flow. The logical flow is the generated register order:

1. Finish the BIFPLR2 PCIe AER/TLP prefix area and define later BIFPLR2 enhanced capability blocks.
2. Define repeated per-lane equalization controls for BIFPLR2 lanes 0-15.
3. Define BIFPLR2 access control, multicast, L1 PM substate, DPC, RP PIO, and ESM fields.
4. Begin the `nbio_pcie0_bifplr3_cfgdecp` address block and define BIFPLR3 standard PCI header, bridge, power-management, PCIe capability, MSI, VC, AER, secondary PCIe, lane, DPC, RP PIO, and early ESM fields.

Within each register comment, macros generally list all `__SHIFT` constants first and the matching `_MASK` constants second. The repeated lane and error-reporting groups are mechanically parallel; driver code depends on macro names matching the generated hardware database, not on any local procedural relationship in this header.

## State

The state represented here is hardware register state, exposed as bit positions and masks:

- PCIe error logging and AER state: TLP prefix logs, uncorrectable/correctable error status, masks, severity controls, header logs, root error command/status, and source IDs.
- Link training and lane state: link control 2/3, link status, lane error status, and per-lane equalization presets and hints for lanes 0-15.
- PCI configuration and bridge state for BIFPLR3: vendor/device IDs, command/status, class/revision, cache/latency/header/BIST, secondary/subordinate bus numbers, I/O and memory windows, prefetchable base/limit, interrupt line/pin, and bridge controls.
- Power and capability state: PCI PM capability/status-control, PCIe device/link/slot/root capability and control/status registers, L1 PM substate capability/control, and MSI/MSI-map/SSID fields.
- Isolation and routing state: ACS source validation, translation blocking, peer-to-peer redirect/completion redirect, upstream forwarding, egress control, direct translation, and multicast address/receive/block/overlay BAR fields.
- Fault containment and root-port PIO state: DPC capability/control/status/source ID fields and RP PIO status, mask, severity, system-error, exception, header log, implementation-specific log, and prefix log fields.
- ESM state: capability list/header/status/control fields and bitmaps for supported equalization/speed margining data-rate points. BIFPLR2 contains ESM capability bitmaps through `ESM_CAP_7`; BIFPLR3 begins ESM and only partially covers `ESM_CAP_1` in this chunk.

State transitions such as enabling command bits, clearing error status, masking interrupts, initiating DPC, acknowledging events, or changing link/power settings are not implemented here. The header only exposes the bit layout used by external driver code and hardware-specific sequencing.

## Dependencies

The visible dependencies are generated-name and hardware-contract dependencies:

- Register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` or related generated NBIO headers.
- AMDGPU NBIO/PCIe code must use the same `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention to compose values for register access helpers.
- PCI/PCIe architectural definitions provide semantic meaning for standard fields such as `COMMAND`, `STATUS`, bridge windows, MSI, PCI PM, device/link/slot/root capabilities, AER, ACS, DPC, L1 PM substates, VC, and ESM.
- Hardware-generated register databases define the exact bit positions and masks for AMD-specific/vendor-specific fields and for BIFPLR2/BIFPLR3 instance mapping.
- Adjacent chunks are required for complete first and last register definitions, plus the earlier BIFPLR2 standard/PCIe fields and later BIFPLR3 ESM capability fields.

## Risks And Edge Cases

- The chunk begins with only `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0__TLP_PREFIX_MASK`; the corresponding register comment and shift macro are outside this line range.
- The chunk ends before `BIFPLR3_0_PCIE_ESM_CAP_1` is complete. Any report or generated map limited to this chunk would miss later masks in the same register and the following `ESM_CAP_2+` registers.
- `BIFPLR2_0` and `BIFPLR3_0` groups are similar but instance-specific. Accidentally combining a BIFPLR2 field mask with a BIFPLR3 offset, or the reverse, would compile but target the wrong logical PCIe port/register block.
- Many masks are narrow 16-bit PCI configuration fields while others are full 32-bit fields. Call sites must preserve the intended access width and avoid assuming every mask is a 32-bit MMIO register mask.
- Several fields are status, clear, mask, severity, system-error, or exception bits for AER/DPC/RP PIO. The header does not identify read-only versus write-one-to-clear behavior; misuse can lose error state or leave errors unacknowledged.
- Multi-bit fields such as link speed/width, device type, completion timeout, VC arbitration tables, L1 timing/scale fields, and ESM data-rate controls accept only hardware-defined encoded values. The masks alone cannot validate those values.
- Repeated per-lane equalization definitions make off-by-one lane mistakes easy. The lane number is encoded only in the macro name.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0` and earlier BIFPLR2 PCI/PCIe configuration and AER definitions.
- The following chunk contains the rest of `BIFPLR3_0_PCIE_ESM_CAP_1` and later BIFPLR3 ESM capability bitmaps/control fields.
- The complete address-block context for BIFPLR2 is established before this chunk; this range only shows the BIFPLR3 address-block transition.
- Register offset macros, register access helper code, and any field value enumerations are outside this `*_sh_mask.h` chunk.
- Higher-level AMDGPU code that sequences PCIe link training, power management, ACS/multicast setup, AER/DPC handling, RP PIO error reporting, and ESM programming is not visible here.


### chunk_af867b624169_0010 lines 22056-24444

# Chunk Research: chunk_af867b624169_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 22056-24444

## Scope

This chunk is a generated AMD NBIO 7.0 shift/mask header segment. It contains only C preprocessor constants and register/address-block comments: 2,181 visible `#define` entries, split into 1,088 `__SHIFT` constants and 1,093 `_MASK` constants. There are no functions, structs, enums, conditionals, loops, includes, or executable statements in the requested range.

The range starts inside the tail of `BIFPLR3_0_PCIE_ESM_CAP_1`, showing only the final `ESM_10P4G` through `ESM_10P9G` masks. It then completes `BIFPLR3_0_PCIE_ESM_CAP_2` through `BIFPLR3_0_PCIE_ESM_CAP_7`, crosses into `addressBlock: nbio_pcie0_bifplr4_cfgdecp`, covers the full visible `BIFPLR4_0` PCI/PCIe root-port configuration and extended capability mask surface, then crosses into `addressBlock: nbio_pcie0_bifplr5_cfgdecp`. The chunk ends at the first shift definition in `BIFPLR5_0_PMI_CAP`, before the rest of that register's fields and masks.

## APIs And Exported Surface

The exported API is a macro namespace for hardware register bitfield encoding and extraction. The local convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the packed register mask, usually with an `L` integer suffix.

The visible `BIFPLR3_0` portion is limited to PCIe ESM capability bitmaps. It finishes `PCIE_ESM_CAP_1` masks and defines `PCIE_ESM_CAP_2` through `PCIE_ESM_CAP_7`, mapping one-bit ESM speed/point fields such as `ESM_11P0G` through `ESM_28P0G` onto consecutive bit positions.

The `BIFPLR4_0` section is the main API surface in this chunk. It defines standard PCI bridge configuration fields and PCIe capability fields for a root-port-like block, including:

- Standard PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class code fields, cache/latency/header/BIST fields, bus numbering, I/O and memory window base/limit registers, secondary status, interrupt line/pin, bridge control, and extended bridge control.
- Power management and PCIe base capabilities: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root capability/control/status fields, and capability version/next-pointer metadata.
- PCIe capability 2 fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI and identification capabilities: MSI message control/address/data registers, subsystem ID capability fields, and MSI mapping capability/address fields.
- PCIe extended capability families: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substate, DPC, root-port PIO error reporting, and ESM capability/control/status bitmaps.

The `BIFPLR5_0` portion begins the next root-port configuration namespace. In this chunk it covers the standard bridge/configuration fields from `VENDOR_ID` through `PMI_CAP_LIST`, and only the opening `BIFPLR5_0_PMI_CAP__VERSION__SHIFT` before the line range ends.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and follows the generated hardware register layout:

1. Finish a prior `BIFPLR3_0` ESM capability register and continue the BIFPLR3 ESM bitmap sequence.
2. Enter the `nbio_pcie0_bifplr4_cfgdecp` address block and enumerate standard PCI bridge configuration registers.
3. Enumerate PCIe capability, MSI, PCIe extended capability, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, DPC, root-port PIO, and ESM registers for `BIFPLR4_0`.
4. Enter the `nbio_pcie0_bifplr5_cfgdecp` address block and begin another similar PCI bridge configuration namespace.

Runtime behavior is supplied entirely by consumers elsewhere in the AMDGPU driver. Those consumers include this generated header, combine these masks and shifts with matching register address definitions, and perform MMIO or PCI config-space read/modify/write operations.

## State And Data Model

This chunk does not allocate or mutate software state. It describes packed hardware state in PCI/PCIe root-port configuration and extended capability registers.

Visible state domains include:

- PCI bridge decode and transaction state: I/O enable, memory enable, bus mastering, parity/SERR controls, interrupt disable, bus numbering, I/O windows, memory windows, prefetchable windows, bridge resets, VGA/ISA decode, and port-80 enable.
- PCI and PCIe status state: interrupt status, capability-list presence, parity and abort status, master data parity, link training, negotiated speed/width, slot presence/attention/power indicators, root error status, and DPC status.
- Power management state: PME support, D-state support, power-state selection, PME enable/status, data select/scale, bus power enable, and auxiliary current metadata.
- PCIe device/link control state: payload size, read request size, relaxed ordering, no-snoop, auxiliary power PM, corrected/non-fatal/fatal error reporting enables, FLR initiation, ASPM controls, common clock, retrain link, link disable, bandwidth interrupt enables, target link speed, compliance controls, equalization controls, and selectable de-emphasis.
- Error reporting state: AER uncorrectable/correctable status, masks, severity, first-error pointer, ECRC/multiple-header/TLP-prefix support and enables, root error command/status/source ID, and root-port PIO status/mask/severity/sys-error/exception fields.
- PCIe topology/feature state: virtual channel arbitration/resource controls, ACS capability/control bits, multicast addressing/blocking/overlay fields, L1 PM substate timing and enable fields, DPC trigger/interrupt/error-source fields, lane equalization controls for lanes 0-15, and ESM capability bitmaps.

By naming convention, fields containing `STATUS`, `CAP`, `ERR`, `LINK_STATUS`, `LANE_ERROR`, `HDR_LOG`, `PREFIX_LOG`, or source IDs are likely status/reporting or capability metadata. Fields containing `CNTL`, `CTRL`, `MASK`, `SEVERITY`, `CMD`, `EN`, `INITIATE_FLR`, `RETRAIN_LINK`, or reset/decode terms are likely control or policy fields. The header itself does not encode access permissions, reset values, write-one-to-clear behavior, timing requirements, or firmware ownership.

## Dependencies

- The include guard, generator banner, and surrounding file context are outside this chunk.
- Matching NBIO register offset/address macros are not present in this sh/mask slice. Consumers need the companion generated offset headers or register tables for actual register addresses.
- The constants are intended for Linux AMDGPU/NBIO code using common register access helpers that apply masks and shifts to packed hardware values.
- Semantic interpretation depends on PCI, PCI Express, AMD NBIO, AER, ACS, DPC, L1 PM substate, multicast, virtual channel, and ESM hardware specifications.
- No local function, type, or variable symbols are referenced from this chunk; dependencies are macro-name compatibility and numeric fidelity.

## Risks And Review Notes

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently program the wrong PCIe control bit or misread status/capability data while still compiling cleanly.
- This is generated hardware metadata. Manual edits are high risk unless synchronized with the source register database and companion address headers.
- `BIFPLR3_0`, `BIFPLR4_0`, and `BIFPLR5_0` have very similar register naming patterns. Prefix mix-ups can compile if the wrong namespace has a same-shaped field, but would target a different root-port block.
- ESM capability registers are dense one-bit speed/point bitmaps. The pattern is easy to audit mechanically, but copy/generator drift in a single `ESM_*` suffix, shift, or mask would be hard to catch by type checking.
- Operationally sensitive control fields are visible, including `INITIATE_FLR`, `RETRAIN_LINK`, `LINK_DISABLE`, bridge reset, error masks/severity, DPC control, ACS control, L1 PM substate control, and ESM control. Incorrect consumers can alter live PCIe link behavior, error handling, isolation, or power management.
- Several status/error registers may have hardware-specific write semantics, especially AER, DPC, PIO, and PCI status fields. This header does not distinguish read-only, write-one-to-clear, sticky, or firmware-owned bits.
- The line range begins and ends mid-register, so local shift/mask pairing checks will report false incompleteness for `BIFPLR3_0_PCIE_ESM_CAP_1` and `BIFPLR5_0_PMI_CAP` unless adjacent chunks are included.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `BIFPLR3_0_PCIE_ESM_CAP_1`, including its register comment, all shifts, and earlier masks through `ESM_10P3G`.
- Earlier chunks: likely define previous `BIFPLR3_0` PCI/PCIe configuration and ESM capability context, plus file-level include guard and generation metadata.
- Next chunk: completes `BIFPLR5_0_PMI_CAP` with remaining shifts and all masks, then continues the `BIFPLR5_0` PCIe capability map.
- Companion generated headers: needed for register offsets, base addresses, and any index/instance mapping corresponding to these `BIFPLR*_0` field macros.
- Driver source users: required to determine which visible fields are actually read, written, preserved in read/modify/write sequences, or owned by firmware/hardware rather than software.


### chunk_2300a71c2022_0011 lines 24445-26849

# Chunk Research: chunk_2300a71c2022_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 24445-26849

## Scope

This chunk is part of a generated AMD NBIO 7.0 register field mask header. It contains C preprocessor constants only; there are no functions, structs, inline helpers, branches, or runtime side effects in this line range.

The API surface is the generated macro convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

These macros are normally paired with register address macros from `nbio_7_0_offset.h`, where matching names are prefixed with `cfg`, and then consumed by AMDGPU/NBIO code through existing register read/write and field packing helpers.

## Major Register Groups

### BIFPLR5 PCI/PCIe configuration space, lines 24445-26099

This section continues the `nbio_pcie0_bifplr5_cfgdecp` address block that starts before this chunk. The first visible register, `BIFPLR5_0_PMI_CAP`, is split by the chunk boundary: `VERSION__SHIFT` and the register comment are immediately before line 24445, while the remaining power-management capability fields and all masks are visible here.

Covered `BIFPLR5_0` groups include:

- PCI power-management capability and status/control fields: PME clock/init/current/support bits, power state, PME enable/status, data select/scale, B2/B3 support, bus power enable, and PMI data.
- PCIe capability, device, link, slot, root, and PCIe 2.0 extended fields: payload/read request sizes, error reporting enables, relaxed ordering/no-snoop, function-level reset, link speed/width/status, ASPM and L1 exit latency, slot hotplug/power/interlock indicators, root PME/error controls, atomic operation capability/control bits, target link speed, equalization, and de-emphasis controls.
- MSI, SSID, and MSI-map capabilities: MSI enable, multiple-message capability/enable, 64-bit addressing, per-vector masking capability, MSI message address/data fields, subsystem vendor/device IDs, and MSI remap address fields.
- Vendor-specific, virtual-channel, and device-serial-number extended capabilities: enhanced capability list IDs/versions/next pointers, vendor-specific scratch fields, VC arbitration/resource capability/control/status, and 64-bit serial number halves.
- Advanced Error Reporting fields: uncorrectable/correctable error status and masks, uncorrectable severity, AER capability/control, header logs, root error command/status, source IDs, and TLP prefix logs.
- PCIe secondary, lane equalization, ACS, multicast, L1 PM substate, Downstream Port Containment, RP PIO, and ESM capability fields: lane error status, per-lane downstream/upstream preset controls, ACS capability/control bits, multicast base/limit/receive/block/overlay BAR fields, L1.1/L1.2 and common-mode restore timing controls, DPC trigger/status/error source fields, RP PIO status/mask/severity/sys-error/exception/log fields, and Electrical Service Module capability vectors.

The `BIFPLR5_0_PCIE_ESM_CAP_1` through `BIFPLR5_0_PCIE_ESM_CAP_7` registers are especially dense. They define lane-oriented advertised capability bits for link speeds, widths, presets, voltage boost, retimer presence, ESM reachability, and timing fields. The sequence completes in this chunk just before the next address block begins.

### Start of BIFPLR6 PCI/PCIe configuration space, lines 26100-26849

Line 26100 starts a new generated address block, `nbio_pcie0_bifplr6_cfgdecp`. The visible `BIFPLR6_0` macros mirror the same PCI/PCIe configuration-space layout used for `BIFPLR5_0`, beginning with conventional PCI header fields and continuing into early PCIe extended capabilities.

Covered `BIFPLR6_0` groups include:

- Standard PCI configuration header fields: vendor/device IDs, command/status, revision/interface/class fields, cache line, latency, header type, BIST, bridge bus numbers, I/O and memory base/limit windows, prefetchable windows, capability pointer, interrupt line/pin, IRQ bridge control, and extended bridge control.
- Power-management and PCIe core capability fields: PMI capability/status, PCIe capability list/header, device capabilities/control/status, link capabilities/control/status, slot capabilities/control/status, root controls/status, and PCIe 2.0 device/link/slot extensions.
- MSI, SSID, MSI-map, vendor-specific, virtual-channel, and device-serial-number capabilities using the same field vocabulary as the `BIFPLR5_0` block.
- The beginning of AER uncorrectable error status for `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS`, including shifts for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic egress blocked, TLP prefix blocked, and poisoned-TLP egress blocked status bits.

`BIFPLR6_0_PCIE_UNCORR_ERR_STATUS` is incomplete at the end of this chunk. Lines 26841-26849 provide masks only through `MAL_TLP_STATUS_MASK`; the remaining masks continue after line 26849.

## Control Flow and State

There is no executable control flow in this chunk. The effective flow is external: C source files include this header, combine these masks and shifts with NBIO register addresses, and then read, write, or test PCI/PCIe configuration fields through AMDGPU register access paths.

The represented state is hardware configuration and status state, not software-owned memory:

- Configuration/control state: PCI command bits, bridge windows, device/link/slot/root controls, MSI enable/address/data, ACS controls, multicast windows, L1 PM substate controls, DPC controls, RP PIO masks, and ESM controls.
- Capability/advertisement state: PCIe device/link/slot capabilities, secondary capabilities, atomic operation capabilities, VC resources, ACS/MC/L1PM/DPC/ESM capability registers, lane equalization presets, and serial number fields.
- Status/error state: PCI status, PME status, link training/data-link-active indicators, slot event status, root PME/error status, AER correctable and uncorrectable errors, DPC status, RP PIO status/exception logs, and ESM status.
- Log/address state: MSI map address registers, AER header/TLP prefix logs, RP PIO header/prefix/implementation logs, multicast BAR and block registers, and bridge base/limit registers.

## Dependencies

- The outer include guard, copyright, and earlier generated address blocks are outside this chunk.
- Register address definitions are in the matching `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` file, where these fields correspond to `cfgBIFPLR5_0_*` and `cfgBIFPLR6_0_*` addresses.
- Direct local include users visible in the tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- Runtime meaning depends on PCI/PCIe capability semantics, AMD NBIO hardware documentation, and surrounding AMDGPU register access helpers. The macros themselves do not encode read-only, write-one-to-clear, sticky, reset-default, sequencing, or privilege semantics.

## Risks

- This is generated hardware contract data. Manual edits can silently corrupt PCIe/NBIO register programming while still compiling cleanly.
- The chunk mixes control, status, capability, and log fields under the same macro style. Callers must know the register access semantics from the hardware block and PCIe specification; the masks alone do not indicate whether a field is safe to write.
- Many AER, DPC, RP PIO, ESM, ACS, multicast, lane equalization, and L1 PM substate fields affect link training, error handling, power management, or containment behavior. Incorrect writes can break PCIe enumeration, link stability, interrupt delivery, error recovery, or power-state transitions.
- Several masks use high bits, including `0x80000000L` and full-width `0xFFFFFFFFL` values. Consumers should keep using unsigned register-sized values and existing kernel bitfield idioms to avoid signedness or truncation surprises.
- `BIFPLR5_0` and `BIFPLR6_0` define nearly mirrored register layouts. Copy/paste or generated-name mistakes can target the wrong port/function while using otherwise plausible field names.
- Chunk boundaries split register definitions. A parser or reviewer using only this chunk must not assume the first and last visible registers are complete.

## Unresolved Cross-Chunk References

- `BIFPLR5_0_PMI_CAP` starts before line 24445 with the register comment and `VERSION__SHIFT`; this chunk starts at `PME_CLOCK__SHIFT`.
- The `nbio_pcie0_bifplr5_cfgdecp` address-block comment appears before this chunk, at line 24256.
- `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS` continues after line 26849 with the remaining status masks beginning at `ECRC_ERR_STATUS_MASK`, followed by the related uncorrectable error mask/severity registers.
- Later `BIFPLR6_0` PCIe extended capability groups after AER are outside this chunk.
- Runtime consumers and exact register access sequencing are outside this generated mask header.


### chunk_69e67dfdd249_0012 lines 26850-29289

# Chunk Research: chunk_69e67dfdd249_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 26850-29289

## Scope

This chunk is a generated-style C preprocessor register-field definition segment for AMD NBIO 7.0 hardware. It contains only comment register markers and `#define` macros for bit shifts and masks. There are no functions, structs, enums, executable statements, or runtime branches in this range.

The slice starts inside the existing `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS` register group, after several shift definitions from the prior chunk, and ends inside `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0`, before that register's mask definitions and before the rest of the IOMMU L2 MMIO register block.

## APIs And Macro Surface

The exposed API is the preprocessor naming contract:

`<REGISTER_NAME>__<FIELD_NAME>__SHIFT`

`<REGISTER_NAME>__<FIELD_NAME>_MASK`

Consumers combine these constants with register address/offset definitions from companion NBIO headers and AMDGPU register access helpers. This chunk defines field layouts across several address blocks and register families:

- `BIFPLR6_0_PCIE_*`: PCIe capability, AER, lane equalization, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM fields.
- `port_[a-d]_*`: debug decoder port address/data fields in `nbio_dbgu0_dbgudec`.
- `GDC0_*`: GDC/NGDC controls for SDP disconnection hysteresis, SHUB register request behavior, doorbell ranges, ATDMA arbitration, doorbell fencing, 64-bit doorbell support disables, and power-gating reset selection.
- `SYSHUB_MMREG_DIRECT_*`: SYSHUB direct MMREG fields for SOCCLK/SHUBCLK deep sleep, BGEN bypass/immediate controls, QoS controls, reset-on-FLR/link-reset behavior, WRR read/write weights, clock gating, idle status, timers, scratch/mask state, and NIC400 issuing override controls.
- `SION_*`: SION client bandwidth/credit configuration registers for CL0 through CL3, plus SION clock-gating override and livelock/hysteresis controls.
- `SHUB_*_RST` and reset controls: PF/VF FLR reset bits, link resets, hard/soft reset enables, SDP port reset, and RSMU reset timing controls.
- `GDC_RAS_LEAF[0-5]_CTRL`: replicated RAS leaf controls for poison/parity detection, error-event generation, stall behavior, local reporting, received/sent event status, and egress stall state.
- `IOMMU_L2MMIO0_IOMMU_MMIO_*`: beginning of IOMMU L2 MMIO device table, command buffer, event log, and control register fields.

## Control Flow Encoded By Fields

There is no C control flow in this chunk, but many fields encode hardware control flows:

- PCIe AER control follows status/mask/severity/reporting patterns: uncorrectable/correctable error status bits, corresponding masks, severity selectors, root error command bits, root error status bits, source IDs, and header/prefix log registers.
- PCIe extended capabilities are linked by `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields for Secondary PCIe, ACS, DPC, and ESM capability headers.
- DPC control/status fields describe containment flow: trigger enable, software trigger, interrupt enable/status, trigger reason, RP busy state, first-error pointer, and source ID.
- RP PIO fields repeat the same CFG/IO/MEM unsupported-request, completer-abort, and completion-timeout categories across status, mask, severity, system-error, exception, header-log, implementation-specific-log, and prefix-log registers.
- ESM capability fields enumerate supported equalization/speed modes from 8.0G through 28.0G, plus ESM enable and Gen3/Gen4 data-rate selection.
- SYSHUB clock and QoS fields encode power-management and arbitration policy: deep-sleep allow bits per HST/DMA client, deep-sleep timers, MGCG enable/mode/hysteresis/disables, QoS min/max/static overrides, and read/write WRR weights.
- Reset fields encode hardware reset sequencing at multiple scopes: device/PF FLR, PF0 VF FLR, link reset, hard reset, soft reset, SDP port reset, and RSMU soft-reset cycle timing.
- RAS leaf controls encode error handling flow for poison and parity events: detect enable, error-event enable, stall enable, local report enable, received/sent status, and egress stall.
- IOMMU fields at the chunk tail encode setup of device table base/size, command ring base/length, event log base/length, and the beginning of global enable/interrupt/logging controls.

## State Represented

This chunk models hardware-visible state rather than software-owned data structures:

- PCIe AER/DPC state: error status, masks, severity policy, root error reporting enables, root status, error source IDs, TLP header/prefix logs, ACS capability/control, multicast addressing/blocking/overlay state, L1 PM substate capability/control, and DPC containment status.
- PCIe link/equalization state: Link Control 3 equalization request, lane error status, and per-lane downstream/upstream equalization control values for lanes 0 through 15.
- ESM state: vendor/capability headers, minimum time in electrical idle, enable state, Gen3/Gen4 selected rates, and dense per-rate capability bits.
- Debug/GDC state: four debug read ports with index/read-enable/data halves; NGDC SDP, SHUB request behavior, doorbell ranges, ATDMA arbitration weights, doorbell fence enable, doorbell format support disables, and GDC power-gating reset selection.
- SYSHUB state: client deep-sleep eligibility, timers, BGEN behavior, DMA/HST client QoS and reset behavior, transaction-idle status, HP timer, MGCG settings, scratch/mask registers, and NIC400 read/write issuing overrides.
- SION state: 64-bit burst-target, time-slot, and pool-credit allocation fields for read response, write response, request, data, and credit pools across CL0 through CL3, plus SION clock override and livelock watchdog thresholds.
- SHUB reset/RAS state: PF and VF FLR request bits, link reset request bits, hard/soft reset enables, reset timing controls, and six replicated RAS leaf control/status registers.
- IOMMU setup state: low/high base address pieces and size/length selectors for device table, command buffer, and event log, plus the first global control shifts.

## Dependencies

Visible direct dependencies are only the C preprocessor and inclusion by other C/C header files. The macros rely on external context:

- Register address/offset macros for the same register names, likely in paired NBIO 7.0 offset/header files.
- AMDGPU register access helpers that apply masks and shifts for read/modify/write operations.
- Hardware sequencing rules for PCIe AER, ACS, L1 PM substates, DPC, ESM, doorbells, SYSHUB QoS/clock gating, SION credit programming, reset controls, RAS, and IOMMU enablement.
- PCIe architectural definitions for AER, ACS, L1 PM substates, DPC, and capability-list fields.
- AMD hardware documentation or generated register databases for reserved-field behavior and reset defaults.

## Risks And Sharp Edges

- The chunk starts and ends mid-register group. `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS` is incomplete at the beginning, and `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0` is incomplete at the end.
- These are untyped preprocessor constants. A misspelled but existing macro from another replicated lane/client/register block can compile while targeting the wrong bit.
- Many fields expose hardware status, clear, trigger, enable, mask, severity, and reset semantics in the same generated style. Generic read/modify/write code must avoid writing one-shot trigger/reset bits or reserved bits accidentally.
- Reserved fields are mechanically defined with shifts and masks. Their presence does not imply they are safe software controls.
- DPC, AER, RP PIO, RAS, and IOMMU registers are sensitive error-handling paths. Incorrect mask/severity/enable programming can hide faults, change fatal/nonfatal classification, trigger containment, or disrupt DMA translation.
- SYSHUB clock-gating, QoS, WRR, and NIC400 issuing override fields can affect fabric progress and performance. Bad settings may cause starvation, livelock-like symptoms, or failures during FLR/link-reset flows.
- SION burst/time-slot/credit fields are full 64-bit logical values split into two 32-bit registers. Consumers must preserve low/high ordering and update sequencing.
- Reset fields are broad in scope. PF/VF FLR, link reset, hard reset, soft reset, and SDP port reset bits must be coordinated with active clients and hardware idle state.

## Unresolved Cross-Chunk References

- Lines before 26850 are needed to complete `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS`, including its register marker and earlier status shift/mask fields.
- Lines after 29289 are needed to complete `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0`, including masks for the visible control shifts and the remainder of the IOMMU L2 MMIO register block.
- Register offset/address definitions are outside this chunk, so this report cannot confirm concrete MMIO addresses.
- Active Linux AMDGPU call sites are outside this chunk, so this report cannot determine which of these generated macros are actually used by the driver.
- Reset defaults, write-one-to-clear behavior, read-only/write-only restrictions, and reserved-bit requirements are not encoded by these names alone and require hardware documentation or surrounding driver usage.


### chunk_a434ecd8622f_0013 lines 29290-31730

# Chunk Research: chunk_a434ecd8622f_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 29290-31730

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, storage objects, inline helpers, or executable statements. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) for hardware register fields.

The visible range starts inside `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0`, covers the remainder of a large `IOMMU_L2MMIO0` MMIO/IOMMU block, covers IOAPIC MMIO/indexed redirection-table registers, and then begins the `BIF_CFG_DEV0_RC1` PCIe root-complex configuration block. It ends inside `BIF_CFG_DEV0_RC1_SLOT_STATUS`, before all masks for that register are visible.

There are 2,108 visible `#define` lines in this chunk.

## APIs And Constants

The exported API surface is a set of preprocessor macros named:

`<REGISTER>__<FIELD>__SHIFT`
`<REGISTER>__<FIELD>_MASK`

Consumers pair these macros with register address macros from the matching NBIO offset/SMN headers and token-pasting field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, or SOC15 register-table helpers. This header provides field layout only; it does not provide register access code.

Major register groups visible in this chunk:

- `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0` and `CNTRL_1`: IOMMU enable and behavior flags including event logging/interrupts, command-buffer enablement, PPR and GA controls, guest translation, SMIF/GAM features, timeout and queue fields, DTE segmentation, MARC, stop-mark, DVM error, EPH, hardware prefetch, and reserved fields.
- `IOMMU_L2MMIO0_IOMMU_MMIO_EXCL_*`: low/high base and limit fields for IOMMU MMIO exclusion ranges, including enable/allow flags and 4 KiB-aligned low address fields.
- `IOMMU_L2MMIO0_IOMMU_MMIO_EFR_0` and `EFR_1`: extended feature reporting fields for prefetch/PPR/XT/NX/GT/IA/GA/HE/PC, host and guest address translation sizes, GLX/SMIF/GAM capabilities, PPR/GA/event overflow features, DVM error support, PAS maximum, user/snoop/HA/EPH/HD support, V2 HD disable support, and invalidation IOTLB type support.
- IOMMU queue/base/status registers: PPR base, PPR_B base, event_B base, GA log base/tail pointer, command/event/PPR/GA/PPR_B/event_B head and tail pointers, PPR auto-response, early overflow controls, and `IOMMU_MMIO_STATUS_0/1`.
- IOMMU hardware error and SMI filter registers: hardware error upper/lower/status fields, four SMI filter base-limit pairs, and DSFX/DSCX/DSSX data registers.
- Device table and MARC ranges: `DEVTBL_1_BASE` through `DEVTBL_7_BASE` low/high pairs and four `IOMMU_MARC_*` base/relocation/length low/high register sets.
- IOMMU MMIO MSI and misc capability registers: `CAP_MISC`, `CAP_MISC_1`, `MSI_CAP`, `MSI_ADDR_LO/HI`, `MSI_DATA`, `MSI_MAPPING_CAP`, and `CONTROL_W`.
- IOMMU performance counters: global counter config, PASID/domain/device ID bank locks, bank 0 and bank 1 counters 0-3, counter source selectors, PASID/domain/device match fields, and counter report fields.
- IOAPIC MMIO/index block: `IOAPICMIO_INDEX`, `IOAPICMIO_DATA`, `IRQ_PIN_ASSERTION_REGISTER`, `EOI_REGISTER`, `IOAPIC_ID_REGISTER`, `IOAPIC_VERSION_REGISTER`, `IOAPIC_ARBITRATION_REGISTER`, and redirection table entries.
- IOAPIC redirection table entries 0-31: each low word exposes vector, delivery mode, destination mode, delivery status, pin polarity, remote IRR, trigger mode, and mask fields; each high word exposes the destination field.
- `BIF_CFG_DEV0_RC1` PCI/PCIe root-port configuration registers: vendor/device IDs, command/status, revision/class/header/BIST, bridge bus and range windows, bridge controls, PM capability/status-control, PCIe capability, device capability/control/status, link capability/control/status, slot capability/control/status, and interrupt line/pin fields.

The IOMMU and IOAPIC blocks use a mix of full 32-bit masks, 20-bit upper address fragments, 4 KiB-aligned low address fields, single-bit status/control flags, and packed multi-bit fields. The `BIF_CFG_DEV0_RC1` block mirrors standard PCI and PCI Express capability layouts, with 8-bit, 16-bit, and 32-bit register fields represented as C integer constants.

## Control Flow

There is no direct control flow in this header slice. Its ordering is declarative and generated:

- A comment names a register or address block.
- The register's `__SHIFT` constants are emitted first.
- The matching `_MASK` constants follow.
- Repeated hardware instances use the same field layout with indexed names, for example `REDIRECTION_TABLE_ENTRY_LOW_0` through `LOW_31` and `IOMMU_MMIO_COUNTER_BANK_<bank>_CNT_<counter>`.

Runtime control flow is only indirect. Driver code includes this header, reads a hardware register, uses these masks and shifts to extract or update fields, then writes the result back. The chunk itself does not encode ordering requirements for programming IOMMU queues, IOAPIC redirection entries, or PCIe capability registers.

## State Model

The macros do not store software state. They describe the layout of hardware state in NBIO 7.0 registers.

Visible state domains include:

- IOMMU enable/configuration state, including translation enablement, logging, interrupts, command/PPR/GA queue behavior, exclusion windows, extended capabilities, and status bits.
- IOMMU queue pointer state for command, event, PPR, guest-address, PPR_B, and event_B queues.
- IOMMU address and table state for device-table bases, exclusion ranges, PPR/event/GA log bases, MARC base/relocation/length windows, MSI address/data, and performance-counter match filters.
- IOMMU fault/error state through hardware error address/status fields, event/PPR overflow controls, and status bits.
- IOAPIC state for interrupt assertion, end-of-interrupt, APIC ID/version/arbitration, and per-redirection-entry routing/masking/polarity/trigger settings.
- PCIe root-complex configuration state for bridge command/status, bus numbering, memory/IO/prefetchable windows, PM capability, PCIe capability, link state, device controls, and hotplug/slot status.

Some fields are read-only status or capability bits, some are writeable control bits, and some are address/counter data fields. The header does not distinguish access permissions beyond field names.

## Dependencies

- Direct local include sites visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching generated default header, `nbio_7_0_default.h`, provides reset/default values for many registers in this chunk, including the IOMMU MMIO, IOAPIC, redirection-table, and `BIF_CFG_DEV0_RC1` families.
- The matching offset header, `nbio_7_0_offset.h`, provides actual register addresses and base indices for the same hardware blocks. For example, the IOMMU L2MMIO registers appear under the `nbio_iohub_iommu_l2mmio_l2mmiocfg` address block, with offset names that omit the `IOMMU_L2MMIO0_` field-prefix component.
- AMDGPU SOC15 register helpers provide the mechanics for reading and writing these registers. This chunk assumes those helpers' token-pasting conventions remain compatible with the exact generated macro names.
- Semantic dependencies include AMD NBIO 7.0 register definitions, AMD IOMMU behavior, IOAPIC redirection-table semantics, and PCI/PCI Express bridge/capability specifications.

## Risks And Invariants

- Boundary risk: line 29290 starts after the first six `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0` shift definitions. Complete analysis of `CNTRL_0` needs the previous chunk for `IOMMU_EN`, `HT_TUN_EN`, `EVENT_LOG_EN`, `EVENT_INT_EN`, `COM_WAIT_INTEN`, and `INV_TIMEOUT` shifts.
- Boundary risk: line 31730 ends after only three `BIF_CFG_DEV0_RC1_SLOT_STATUS` masks. The remaining slot-status masks and the following root-control/root-capability/root-status definitions are in the next chunk.
- Exact macro spelling is part of the source-level ABI for token-pasting helper macros. Renaming a register, field, `__SHIFT`, or `_MASK` macro can break consumers even if the numeric value is unchanged.
- Shift/mask pairs must stay aligned. A wrong mask in this header can silently corrupt adjacent hardware bits during field updates, especially in packed control registers such as IOMMU control, PPR overflow, IOAPIC redirection lows, PCI command/status, PCIe device control, link control, and slot control.
- Access width matters. The chunk mixes 8-bit, 16-bit, and 32-bit PCI config fields with 32-bit MMIO-style fields; consumers must use the proper register access path and width from the companion offset/register-access layer.
- Address fields are split across low/high registers and often reserve low alignment bits. Consumers must combine low and high portions according to the hardware spec rather than treating each macro as an independent full address.
- Redirection-table low entries are repeated 32 times and should remain structurally identical except for the numeric suffix. Generation drift in one entry could misroute or mask a single interrupt pin.
- IOAPIC fields such as mask, trigger mode, polarity, remote IRR, and delivery status have hardware-defined read/write or read-only behavior not represented here. Write code must preserve reserved and status bits correctly.
- PCIe write-sensitive fields are present, including command enables, bridge controls, link disable/retrain, error reporting enables, hotplug interrupts, and slot power/indicator controls. Incorrect use can affect link behavior, interrupt delivery, bridge decoding, or device visibility.
- High-bit masks use `L`-suffixed hexadecimal constants such as `0xC0000000L` and full-width `0xFFFFFFFFL`. Kernel consumers generally handle these as register bitfields, but validation or code generation should avoid signedness assumptions.
- This is generated hardware ABI content. Manual changes should be treated as high risk unless synchronized with the authoritative register database and companion default/offset headers.

## Unresolved Cross-Chunk References

- Previous chunk: required for the beginning of `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0` and for preceding IOMMU MMIO base registers such as device-table, command, and event base definitions.
- Next chunk: required for the rest of `BIF_CFG_DEV0_RC1_SLOT_STATUS`, the following PCIe root-control/root-capability/root-status and later PCIe capability registers, and any `BIF_CFG_DEV0_RC1` definitions after slot status.
- Companion address/default headers: required to map these field macros to register offsets, SMN/MMIO base indices, and reset values.
- Runtime consumers: only include sites are visible in this chunk-level scan; the exact runtime paths that program IOMMU queues, IOAPIC redirection entries, and the `BIF_CFG_DEV0_RC1` PCIe root-port registers are outside this slice.
- Field value enumerations are not defined here. Meanings for multi-bit encodings such as IOMMU queue lengths, event/PPR feature values, IOAPIC delivery modes, PCIe payload sizes, link speeds, link widths, PM states, and slot power scales must come from hardware or PCI/PCIe specifications.


### chunk_35c3fb5b95f2_0014 lines 31731-34201

# Chunk Research: chunk_35c3fb5b95f2_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 31731-34201

## Scope

This chunk is part of the generated AMD NBIO 7.0 register field mask header. It defines C preprocessor constants for register bit positions and masks using the generated pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, structs, runtime branches, or algorithms in this range; the exported surface is the macro namespace consumed by AMDGPU/NBIO code and generic register write/read helpers.

The requested range contains 2,135 `#define` entries: 1,068 `_SHIFT` constants, 1,067 `_MASK` constants, covering 313 visible register names. It begins in the middle of the `BIF_CFG_DEV0_RC1_SLOT_STATUS` register definition, with only the trailing mask constants visible, and ends in the middle of `BIF_BX_PF0_INTERRUPT_CNTL`, with its mask constants and following PF0 BIF controls outside this chunk.

## Address Blocks And Register Families

Visible address block markers inside this range:

- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` at line 32475.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` at line 33634.
- `nbio_nbif0_bif_bx_pf_SYSDEC` at line 33648.
- `nbio_nbif0_rcc_strap_BIFDEC1` at line 33816.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1` at line 33836.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` at line 34045.
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` at line 34079.
- `nbio_nbif0_bif_bx_pf_BIFDEC1` at line 34116.

Before the first visible address-block marker, the chunk continues the `BIF_CFG_DEV0_RC1` root-complex PCI configuration register family from an earlier portion of the same file. The chunk then provides a nearly full mirrored `BIF_CFG_DEV1_RC1` PCI configuration capability set, followed by PF0 MMIO index/data windows, BIOS scratch registers, interrupt controls for RLC/VCE/UVD, graphics MMIO remap CAM registers, RCC strap/control registers, endpoint/downstream PCIe controls, and the beginning of PF0 BIF decode controls.

## API Surface

The macros are compile-time constants for packing and extracting fields from 16-bit and 32-bit PCI/NBIO hardware registers. Typical consumers pair these masks and shifts with register offset macros from `nbio_7_0_offset.h`, construct values as `field_value << REGISTER__FIELD__SHIFT`, mask them with `REGISTER__FIELD_MASK`, and read or write MMIO/PCI config state through AMDGPU register helpers.

Major macro groups visible in this chunk:

- `BIF_CFG_DEV0_RC1_*` PCIe capability, MSI, vendor-specific, VC, AER, link equalization, and ACS fields. This includes root control/status, device/link/slot capability v2 fields, MSI message address/data fields, subsystem ID, MSI map, vendor-specific enhanced capability headers, virtual-channel resource controls, advanced error reporting status/mask/severity, root error command/status, TLP prefix logs, secondary PCIe link controls, per-lane equalization controls for lanes 0-15, and ACS capability/control bits.
- `BIF_CFG_DEV1_RC1_*` root-complex PCI configuration fields. This family starts at vendor/device ID and covers command/status, class code, base address, bridge bus numbers and apertures, capability pointer, interrupt/bridge controls, power management capability/status, PCIe device/link/slot/root capability sets, MSI/SSID/MSI-map, vendor-specific capability data, virtual channel capability/resource controls, AER, link equalization, lane equalization, and ACS.
- `BIF_BX_PF0_MM_INDEX`, `BIF_BX_PF0_MM_DATA`, and `BIF_BX_PF0_MM_INDEX_HI`, which describe the PF0 MM indirect access aperture: low offset, high offset, aperture selection, and data payload.
- `BIF_BX_PF0_SYSHUB_INDEX_OVLP`, `BIF_BX_PF0_SYSHUB_DATA_OVLP`, `BIF_BX_PF0_PCIE_INDEX`, `BIF_BX_PF0_PCIE_DATA`, `BIF_BX_PF0_PCIE_INDEX2`, and `BIF_BX_PF0_PCIE_DATA2`, which expose overlapping system hub and PCIe indirect index/data windows.
- `BIF_BX_PF0_SBIOS_SCRATCH_*` and `BIF_BX_PF0_BIOS_SCRATCH_*`, full-width scratch registers used for firmware/driver handoff or diagnostic state.
- `BIF_BX_PF0_BIF_RLC_INTR_CNTL`, `BIF_BX_PF0_BIF_VCE_INTR_CNTL`, and `BIF_BX_PF0_BIF_UVD_INTR_CNTL`, which expose interrupt enable, status, clear, and force bits for RLC, VCE, and UVD BIF interrupt paths.
- `BIF_BX_PF0_GFX_MMIOREG_CAM_ADDR*`, `BIF_BX_PF0_GFX_MMIOREG_CAM_REMAP_ADDR*`, and CAM completion/control registers, which define graphics MMIO remap CAM address/mask/remap address fields and completion behavior.
- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0`, with reset, interrupt message number, MSI multi-message, ARI, atomics, OBFF, TPH, PASID, ATS, PRI, BAR aperture, DPA, PME, and LTR strap bits.
- `RCC_EP_DEV0_0_*` endpoint PCIe control/status fields for scratch, reset/control, interrupt control/status, RX control, bus/config control, LTR transmit behavior, DPA power allocation, PME, TX requester ID, error control, RX error-ignore controls, and link-speed strap bits.
- `RCC_DWN_DEV0_0_*` downstream PCIe controls for reserved/scratch registers, HWINIT write locking, UR reporting, LTR unsupported-request handling, extended tag override, FLR extension mode, PMI/CPL timeout behavior, and hidden config decode enables.
- `RCC_DWNP_DEV0_0_*` downstream-port PCIe controls for AER error reporting, RX error-ignore behavior, completion timeout disable, FLR timeout disable, link-speed straps, bandwidth-notification disable, multi-function strap, and LTR message information from endpoint.
- `BIF_BX_PF0_BIF_MM_INDACCESS_CNTL`, `BIF_BX_PF0_BUS_CNTL`, scratch registers, reset enable/control, MM config register control, and the first part of `BIF_BX_PF0_INTERRUPT_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor behavior is limited to defining constants as the header is included; the enclosing include guard and include order live outside this line range.

The implied use flow is:

1. A driver source includes `nbio_7_0_sh_mask.h` and the paired NBIO offset header.
2. Driver code selects a register offset/base index from the offset header.
3. Driver code uses the macros from this chunk to mask, set, clear, or decode named hardware register fields.
4. Hardware state changes occur only when external consumer code performs register reads or writes.

The chunk itself has no sequencing rules, no validation of legal field values, and no knowledge of reset defaults. Legal programming order for PCIe, AER, MSI, DPA, FLR, reset, interrupt, and indirect-access fields must come from hardware documentation and driver code outside this generated mask header.

## State Modeled

The state represented here is NBIO/PCIe hardware register state, not C program state. Important state categories visible in the macro names include:

- PCI root-complex configuration state for devices 0 and 1: command/status bits, class/revision identity, bridge aperture/bus-number configuration, interrupt pins/lines, bridge controls, power-management capability/status, PCIe device/link/slot/root capabilities and controls, MSI routing, subsystem IDs, and vendor-specific capability payloads.
- PCIe error-management state: AER uncorrectable and correctable error status/mask/severity fields, root error command/status, error source IDs, header logs, TLP prefix logs, error reporting disable controls, header-log timeout controls, poisoned TLP handling, and immediate error-message behavior.
- PCIe link and feature state: supported/target link speed, autonomous speed disable, compliance modes, de-emphasis and equalization state, link bandwidth notification controls, ACS controls, ARI/atomics/LTR/OBFF/TPH/PASID/ATS/PRI capability bits, and per-lane equalization settings.
- Indirect register access state: PF0 MM index/data, high-index, PCIe index/data windows, and system hub overlapping index/data windows.
- Firmware/diagnostic state: SBIOS and BIOS scratch registers.
- Interrupt state: BIF interrupt enable/status/clear/force bits for RLC/VCE/UVD blocks and the beginning of PF0 interrupt control fields for IH dummy reads, non-snoop requests, delay counter, generated IH interrupt enable, and MSI dummy-read bypass.
- Graphics MMIO remap state: CAM address, mask, remap address, CAM control, and completion response fields.
- Reset/FLR and virtualization-related state: reset enables, link training enable, multi-function strap, FLR extension/timeout controls, function requester IDs, BAR aperture straps, SR-IOV-oriented PF/VF decode windows, and BIF bus controls affecting endpoint/downstream/software-upstream behavior.
- Power-management and latency state: PMI/PME bits, LTR transmit/private message controls, DPA capability/latency/control fields, DPA substate power allocations, and D-state controls.

Because this is a generated mask file, none of these state values are stored here. The macros only define how external code should address individual bitfields.

## Dependencies

Primary local dependency is the paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`, which should provide `reg*` register offsets and `_BASE_IDX` constants corresponding to the register names in this mask header. The offset file is needed because this chunk names fields but not register addresses.

Related NBIO generation products include `nbio_7_0_default.h` for default values and `nbio_7_0_smn.h` for SMN-addressed registers. The exact reset defaults, access width, and indirect-vs-direct access path are not represented in this chunk.

Observed same-family and neighboring generated headers in the tree include NBIO 2.3, 4.3.0, 6.1, 7.2.0, 7.4, 7.7.0, 7.9.0, and 7.11.0 variants. Similar macro names appear across those versions, but offsets and valid fields may differ by ASIC generation.

Repository search shows direct runtime consumers for related NBIO/RCC macros in AMDGPU NBIF code, for example `nbif_v6_3_1.c` uses `RCC_EP_DEV0_0_EP_PCIE_TX_LTR_CNTL__LTR_PRIV_MSG_DIS_IN_PM_NON_D0_MASK` and `RCC_EP_DEV0_0_EP_PCIE_TX_LTR_CNTL__LTR_PRIV_RST_LTR_IN_DL_DOWN_MASK` from the same register family. That is not a direct proof that this exact NBIO 7.0 chunk is used by the same file; it demonstrates the expected consumption pattern for these generated register masks.

## Risks

- These constants are part of a hardware ABI. A wrong bit shift or mask can silently program the wrong PCIe/NBIO field, causing link-training problems, interrupt loss, firmware handoff issues, broken reset/FLR behavior, incorrect AER reporting, bad MSI routing, or invalid bridge aperture programming.
- The range starts and ends on partial register definitions. `BIF_CFG_DEV0_RC1_SLOT_STATUS` is missing its `_SHIFT` definitions in this chunk, while `BIF_BX_PF0_INTERRUPT_CNTL` is missing its masks and any subsequent interrupt-control registers after line 34201.
- Device 0 and device 1 root-complex macro families are highly repetitive. Copying field names across `BIF_CFG_DEV0_RC1_*` and `BIF_CFG_DEV1_RC1_*` risks using the right bit layout with the wrong register address family.
- Many fields have similar PCIe names but different scopes: endpoint (`EP`), downstream (`DWN`), downstream port (`DWNP`), root complex (`RC1`), PF0, PF/VF decode, and SYS decode. Consumer code must match the access path and virtualization scope.
- Full-width masks such as `0xFFFFFFFFL` are common. Consumers should use unsigned-width-safe operations when composing shifted fields, especially around high bits such as bit 31.
- Some fields disable checks or reporting, including error reporting disable, ignore-error controls, completion timeout disable, LTR unsupported-request ignore, FLR timeout disable, and reset controls. Misuse can hide real hardware faults or break recovery sequencing.
- Register names include generated spellings such as `PRECEEDINGWR_*`; downstream code must use the generated identifiers exactly even when spelling differs from normal prose.
- Strap fields describe latched hardware configuration. Treating them like ordinary mutable controls may be incorrect unless the paired hardware documentation and driver sequencing explicitly allow writes.

## Unresolved Cross-Chunk References

- Lines before 31731 contain the beginning of `BIF_CFG_DEV0_RC1_SLOT_STATUS`, including its `_SHIFT` macros and earlier masks. They are needed to validate the full slot-status definition.
- The preceding chunk likely contains the address block marker for the `BIF_CFG_DEV0_RC1` root-complex decode region and earlier device 0 PCI config registers, including vendor/device ID, command/status, base/bridge aperture, power-management, and first-generation PCIe capability fields.
- Lines after 34201 contain the remainder of `BIF_BX_PF0_INTERRUPT_CNTL`, beginning with mask definitions for fields whose shifts are visible at the end of this chunk. They also contain the following PF0 BIF controls such as `BIF_BX_PF0_INTERRUPT_CNTL2`, clock-request pad control, and feature-control registers.
- The paired offset/default headers are required to know addresses, base indices, and reset values. This chunk alone cannot determine whether a field is direct MMIO, indirect MMIO, PCI config space, strap-only, read-only, write-one-to-clear, or otherwise access restricted.
- Runtime semantics for legal values, programming order, write side effects, and virtualization constraints are external to this generated mask header and must be resolved from AMDGPU NBIO driver code, generated register metadata, and hardware documentation.


### chunk_1edac8b4fe61_0015 lines 34202-36648

# Chunk Research: chunk_1edac8b4fe61_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 34202-36648

## Scope

This chunk is a generated-style AMD NBIO 7.0 register field header section. It contains only C preprocessor constants for register field shifts and masks; it defines no functions, structs, enums, inline helpers, or executable statements. The constants are intended to be paired with register address definitions elsewhere and used by driver code or register helper macros to compose, extract, and test MMIO/SMN register fields.

The slice starts in the middle of `BIF_BX_PF0_INTERRUPT_CNTL`: the field shifts and masks immediately before line 34202 are outside this chunk, while this chunk includes the tail of that register's masks and then continues through multiple NBIF/BIF/RCC register blocks. The slice ends in the middle of `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE`: it includes only the two shift definitions for `PME_RESTORE_PME_EN` and `PME_RESTORE_PME_STATUS`; the matching masks are in the next chunk.

## APIs and Constants

The exposed API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families in this chunk:

- `BIF_BX_PF0_*`: PF0 BIF controls for interrupts, CLKREQB pad behavior, feature gating, doorbells, framebuffer access, transaction-pending state, BACO power control and exit timers, VDDGFX compare/stall windows, HDP coherency flush requests/done bits, mailbox transport/receive words, mailbox interrupts, VMHV mailbox status/control, and GPUIOV config sizes.
- `SHADOW_*`, `SUC_*`, and `SUM_*`: shadow configuration-space style bridge fields and index/data register pairs.
- `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, `RCC_DWNP_DEV0_1_*`, `RCC_EP_DEV1_*`, `RCC_DWN_DEV1_*`, and `RCC_DWNP_DEV1_*`: RCC endpoint/downstream PCIe port fields for scratch registers, control, interrupt control/status, config/bus controls, requester ID, LTR, DPA capability/control/allocation, error control, RX/TX behavior, and link-speed controls.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP0`: strap bits for device/function enablement and BAR-related policy visible for RCC device 0 EPF0.
- `MISC_SCRATCH`, `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, `OUTSTANDING_VC_ALLOC`: miscellaneous BIF block controls for scratch state, interrupt line behavior, and VC allocation accounting.
- `BIFC_*`: BIF controller controls and status, including misc controls, BME error logs, DMA attribute overrides for device/function pairs, throttle/host arbitration/GSI controls, PCIe function controls, SDP controls, performance counter selectors/counts, and error/protocol-gating controls.
- `NBIF_*`, `SMN_MST_*`: NBIF virtual-wire controls, SMN virtual-wire change disable/reset/trigger registers, MGCG/deep-sleep LCLK controls, SMN master endpoint control groups, and power-gating controls.
- `BIF_SELFRING_*` and `BIF_GMI_*`: self-ring vector/buffer controls and GMI WRR/completion-buffer reservation fields.
- `RCC_PFC_AMDGFX_*`, `RCC_PFC_AMDGFXAZ_*`, `RCC_PFC_PSP_*`, and start of `RCC_PFC_USB3_0_*`: PFC blocks exposing LTR latency/requirement fields, PME restore fields, sticky PCIe error restore status/TLP header captures, TLP prefix capture, and auxiliary power override fields.

Notable repeated field patterns:

- HDP flush registers expose per-client bits for `CP0` through `CP9`, `SDMA0`, and `SDMA1` in both request and done registers.
- VDDGFX lower registers expose a 16-byte-aligned-looking lower-address field starting at bit 2 plus compare-enable and stall-enable bits at bits 30 and 31; upper registers contain the matching upper-address field.
- PFC LTR controls use the same snoop/non-snoop latency value, latency scale, and requirement layout across AMDGFX, AMDGFXAZ, PSP, and USB3_0 instances.
- PFC sticky restore groups store individual PCIe error status bits in `_STICKY_RESTORE_0` and raw captured TLP header/prefix dwords in `_STICKY_RESTORE_1` through `_5`.

## Control Flow

There is no runtime control flow in this chunk. Any behavioral sequencing is implied by register semantics only:

- Doorbell monitor/status/clear fields imply an external flow where hardware sets status bits, software reads them, and software writes clear bits.
- HDP coherency flush request/done fields imply software or firmware requests flushes per client and then polls or observes matching done bits.
- BACO control and exit timer fields imply a power-state transition sequence coordinated with BIF LCLK switching, dummy cycles, sideband timers, hardware auto-flush, RSMU interrupt clearing, and auto-exit policy.
- Transaction-pending and BME status fields imply polling or checking before reset, FLR, power transition, or error handling.
- PFC PME restore and sticky restore fields imply restore-after-power-management handling for PCIe PME and error status/header capture.

Those flows are not implemented here; they must be validated against driver code using these macros and the corresponding register address definitions.

## State and Data Model

The data modeled by this chunk is hardware register state:

- Single-bit enable/status/clear fields, such as doorbell interrupt status/clear, framebuffer read/write enable, BACO enable/power-off/auto-exit, VDDGFX compare/stall enable, HDP flush request/done bits, interrupt-line polarity/enable, and PME restore bits.
- Packed counters/timers, such as interrupt delay counters, BIF busy delay, BACO exit timers, LTR latency values/scales, BME dummy counts, performance counters, and virtual-wire change controls.
- Address/window fields, such as VDDGFX lower/upper compare windows, doorbell global aperture bases, ring buffer base/write-pointer addresses, requester IDs, shadow base/limit fields, and self-ring aperture controls.
- Diagnostic captures and error/status state, including atomic error logs, BME error logs, PCIe error controls/status, TLP header/prefix restore dwords, and NBIF register-interface error controls.
- Per-function or per-device duplicated policy fields, especially DMA attribute override registers for device 0 and device 1 function pairs.

The macros do not encode volatility, access type, reset values, write-one-to-clear behavior, or read/modify/write ordering requirements. Those properties must come from the register specification or driver usage sites.

## Dependencies

This chunk depends on the larger ASIC register header ecosystem:

- Register address macros are not defined here. Consumers need matching address/header definitions, likely in companion NBIO 7.0 offset/header files or earlier/later sections of this same generated register set.
- Field helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or driver-specific MMIO/SMN accessors are expected consumers of the `__SHIFT` and `_MASK` convention, but they are not present in this chunk.
- The `addressBlock:` comments name hardware decode blocks such as `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, `nbio_nbif0_rcc_shadow_reg_shadowdec`, `nbio_nbif0_rcc_ep_dev*_RCCPORTDEC`, `nbio_nbif0_bif_misc_bif_misc_regblk`, and `nbio_nbif0_rcc_pfc_*_RCCPFCDEC`; actual base addresses and decode routing are outside this line range.
- PF0-specific `BIF_BX_PF0_*` definitions have parallel PF1 or unprefixed versions elsewhere in the file. Cross-function code must select the correct namespace rather than assuming these PF0 masks apply globally.

## Risks

- Boundary truncation risk: the chunk begins inside `BIF_BX_PF0_INTERRUPT_CNTL` and ends inside `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE`, so merged documentation must reconcile neighboring chunks for complete register entries.
- Generated-header duplication risk: many register layouts are repeated across device/function/PFC instances with near-identical fields. Manual edits or manual documentation can easily copy the wrong prefix while preserving plausible masks.
- Mask/shift correctness is critical: a one-bit error in these constants would change hardware programming behavior, especially for reset, FLR pending checks, BACO power control, doorbell translation, HDP flushing, DMA attributes, and PCIe error handling.
- Access-semantics ambiguity: status and clear fields are listed as masks only; this chunk does not indicate whether fields are read-only, write-one-to-clear, sticky, destructive-on-read, or reserved-on-write.
- Reserved and spare fields appear throughout (`RSV`, `SPARE`, `RESERVED`). Consumers must avoid inferring safe write values from masks alone.
- Power-management fields cross subsystem boundaries: BACO, VDDGFX, LCLK MGCG/deep sleep, LTR, PME, and AUX power override fields may interact with SMU/RSMU/PSP firmware flows not represented in this header.
- Error logging and restore fields expose raw diagnostic state. Consumers need external interpretation for PCIe error classes, TLP header dwords, and prefix values.

## Unresolved Cross-Chunk References

- Lines before 34202 contain the start of `BIF_BX_PF0_INTERRUPT_CNTL`, including its comment and earlier shift definitions. This chunk only includes the tail of that register group plus `BIF_BX_PF0_INTERRUPT_CNTL2`.
- Lines after 36648 contain the masks for `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE` and likely the remaining USB3_0 PFC sticky restore/auxiliary power entries.
- Register address definitions and base addresses for every register named in this chunk are outside this slice.
- Driver call sites that program or read these masks are outside this header chunk; control-flow conclusions here are therefore inferred from field names only.
- Access-type metadata, reset values, hardware errata, and firmware ownership rules are not visible in this chunk.


### chunk_23b03d65ea77_0016 lines 36649-39075

# Chunk Research: chunk_23b03d65ea77_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 36649-39075

## Scope

This chunk is a generated-style AMD NBIO 7.0 register field header slice. It contains preprocessor constants only: 2,150 `#define` entries, split evenly between 1,075 `__SHIFT` macros and 1,075 `_MASK` macros. There are no functions, structs, enums, inline helpers, runtime branches, include directives, or include-guard boundaries in this range.

The API surface is the exported macro naming convention used by AMDGPU register helpers: `REGISTER__FIELD__SHIFT` gives a field low-bit position and `REGISTER__FIELD_MASK` gives the bit mask. Consumers combine these field layouts with matching register addresses from the NBIO 7.0 offset/default/SMN headers and with helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and direct mask/shift operations.

## APIs And Register Macro Surface

The chunk begins in the middle of the `nbio_nbif0_rcc_pfc_usb3_0_RCCPFCDEC` block, exposing only the final two masks for `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE`, then completes the remaining USB3_0 PFC restore fields:

- `RCC_PFC_USB3_0_RCC_PFC_STICKY_RESTORE_0` status bits for poison, completion timeout/abort, unexpected completion, malformed TLP, ECRC, unsupported request, and advisory non-fatal errors.
- `RCC_PFC_USB3_0_RCC_PFC_STICKY_RESTORE_1` through `5`, full-width captured TLP header and TLP prefix restore fields.
- `RCC_PFC_USB3_0_RCC_PFC_AUXPWR_CNTL`, auxiliary current and auxiliary power-detected override fields.

It then defines repeated RCC PFC endpoint register sets for these address blocks:

- `nbio_nbif0_rcc_pfc_usb3_1_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_acp_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_az_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_mp2_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_sata_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_gbe0_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_gbe1_RCCPFCDEC`

For each complete PFC endpoint instance, the visible API pattern is:

- `*_RCC_PFC_LTR_CNTL`: snoop and non-snoop latency value/scale/requirement fields.
- `*_RCC_PFC_PME_RESTORE`: PME enable and PME status restore fields.
- `*_RCC_PFC_STICKY_RESTORE_0`: restored PCIe error status bits.
- `*_RCC_PFC_STICKY_RESTORE_1` through `5`: full-width TLP header dwords and TLP prefix restore fields.
- `*_RCC_PFC_AUXPWR_CNTL`: auxiliary current and power-detected override fields.

The chunk next covers `nbio_nbif0_bif_rst_bif_rst_regblk`, exporting reset and interrupt-control fields:

- Global reset controls: `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `BIF_GFX_DRV_VPU_RST`, and `BIF_RST_MISC_CTRL` through `3`.
- Function-level reset controls for device 0 and device 1 physical functions: `DEV0_PF0_FLR_RST_CTRL` through `DEV0_PF7_FLR_RST_CTRL`, matching `DEV1_PF0_FLR_RST_CTRL` through `DEV1_PF7_FLR_RST_CTRL`, plus per-PF D3hot-to-D0 reset controls.
- Reset and power interrupt status/mask families: `BIF_INST_RESET_INTR_STS`, `BIF_PF_FLR_INTR_STS`, `BIF_D3HOTD0_INTR_STS`, `BIF_POWER_INTR_STS`, `BIF_PF_DSTATE_INTR_STS`, and their corresponding `*_MASK` registers.
- Power-state latch/control fields: `BIF_PF_FLR_RST`, `BIF_DEV0_PF*_DSTATE_VALUE`, `BIF_DEV1_PF*_DSTATE_VALUE`, and `BIF_PORT0_DSTATE_VALUE`/`BIF_PORT1_DSTATE_VALUE`.

The RAS block `nbio_nbif0_bif_ras_bif_ras_regblk` defines:

- `BIF_RAS_LEAF0_CTRL`, `BIF_RAS_LEAF1_CTRL`, and `BIF_RAS_LEAF2_CTRL`, with poison/parity detection enable, error-event enable, and stall enable bits.
- `BIF_RAS_MISC_CTRL`, with fields for NBIF fatal/non-fatal error reporting enables, parity handling, and interrupt-vector selection.
- `BIF_IOHUB_RAS_IH_CNTL`, with interrupt ring/vector controls and timeout fields.
- `BIF_RAS_VWR_FROM_IOHUB`, a virtual wire indication field.

The final large section starts the PCI configuration endpoint-function block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, using the macro prefix `BIF_CFG_DEV0_EPF0_2_*`. Visible field definitions include:

- Standard PCI config identity and command/status fields: vendor ID, device ID, command, status, revision, programming interface, class/subclass/base class, cache line, latency, header type, BIST, BAR1-BAR6 base address registers, adapter ID, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- Vendor, power-management, PCIe, MSI, MSI-X, virtual-channel, and device-serial-number capability headers and payload fields.
- PCIe device/link capability, control, and status families: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and the corresponding `*2` registers.
- MSI/MSI-X message control, address/data, mask, pending, table, and PBA fields.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, TLP prefix logs.
- BAR enhanced capability fields through the beginning of `BIF_CFG_DEV0_EPF0_2_PCIE_BAR4_CNTL`.

## Control Flow

There is no executable control flow in this chunk. The effective compile-time usage flow is:

1. NBIO 7.0 implementation files include this header with the corresponding offset/default/SMN headers.
2. Driver code reads or prepares a 16-bit or 32-bit register value.
3. It uses the exported field shift/mask macros, often through AMDGPU helper macros, to extract fields, set fields, preserve reserved bits, or construct register writes.
4. Hardware access occurs elsewhere through AMDGPU MMIO, PCI config, or SMN access paths.

The field names imply several hardware workflows, but this chunk does not implement them:

- RCC PFC endpoint restore logic preserves PME, LTR, sticky PCIe error, TLP header, and auxiliary-power state across power/reset events.
- BIF reset control logic covers hard reset, RSMU soft reset, self reset, graphics-driver/VPU reset, function-level reset, D3hot-to-D0 reset, interrupt status/masking, and D-state value reporting.
- BIF RAS controls enable or gate poison/parity detection, error-event forwarding, and interrupt routing.
- PCIe endpoint config fields encode normal PCI/PCIe capability discovery, command/status state, BAR sizing/control, MSI/MSI-X state, virtual-channel state, and AER status/mask/severity/logging state.

## State And Data Effects

The header itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware and config-space state:

- PFC LTR fields represent snoop and non-snoop latency requirements. Incorrect masks or shifts can make a caller advertise the wrong latency tolerance.
- PFC PME restore fields represent wake-event enable/status restoration.
- PFC sticky restore fields preserve error status and captured TLP data. The `RESTORE_TLP_HDR_*` and `RESTORE_TLP_PREFIX` masks are full-width `0xFFFFFFFFL` fields.
- Reset-control fields represent destructive state transitions for hard, soft, self, function-level, D3hot-to-D0, and link-related reset flows.
- Interrupt status/mask fields represent edge/state reporting for instance reset, FLR, D3hot-to-D0, power, and PF D-state events.
- RAS fields represent poison/parity detection, error-event forwarding, stall behavior, RAS interrupt routing, and virtual-wire indication.
- PCI config fields represent standard device identity, memory BARs, command/status bits, capabilities, power-management state, PCIe link/device control, MSI/MSI-X routing, virtual channels, AER error state, header logs, and enhanced BAR controls.

The key invariant is numeric fidelity. These generated constants are hardware contract data; a one-bit error can compile cleanly while causing register writes, status decoding, interrupt masking, or config-space emulation to affect the wrong hardware bit.

## Dependencies

- Direct include sites visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` is the matching offset header for NBIO 7.0 register/config address constants. This chunk supplies field layouts only; absolute addresses are outside this file.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h` and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_smn.h` are sibling generated headers that provide reset/default and SMN-related NBIO data used with this mask header by NBIO 7.0 code.
- Common AMDGPU register helpers depend on the generated token spelling. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` macros is an API break even if the numeric value is unchanged.
- Similar field families exist in other NBIO/NBIF generation headers, but bit positions and visible instances may differ. Cross-generation consumers should not assume that the NBIO 7.0 values here match `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, or older `nbif_*_sh_mask.h` files.

## Risks And Invariants

- This file is generated hardware metadata. Manual edits risk divergence from the authoritative register database and from the matching offset/default headers.
- Many fields are reset, FLR, D-state, power, or interrupt controls. A wrong mask can produce destructive reset behavior, lose interrupt reporting, or leave a function in the wrong power state.
- `BIF_RST_MISC_CTRL__DRV_RST_CFG_MASK_MASK` and many PCIe error mask fields contain repeated `MASK` text because the hardware field is itself named `*_MASK`. Parsers must not treat `_MASK_MASK` as malformed.
- High-bit masks such as `0x80000000L` appear in LTR and reset/status fields. Consumers should follow the existing unsigned register-helper conventions rather than relying on signed `long` behavior.
- Full-width TLP header/prefix fields should be treated as complete 32-bit payloads, not narrow bit flags.
- The repeated per-instance and per-PF families must stay aligned by instance number. Examples include USB3_1/ACP/AZ/MP2/SATA/GBE0/GBE1 PFC blocks, `DEV0_PF0` through `PF7`, `DEV1_PF0` through `PF7`, and BAR1 through BAR4 control/capability fields.
- PCI config and PCIe AER fields mirror externally defined PCIe layouts. Generated names that look redundant or verbose may map to standard config-space semantics and should be preserved for compatibility.

## Unresolved Cross-Chunk References

- Lines before 36649 contain the start of `nbio_nbif0_rcc_pfc_usb3_0_RCCPFCDEC`, including `RCC_PFC_USB3_0_RCC_PFC_LTR_CNTL` and the `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE` shift definitions. This chunk begins with only the two PME restore masks.
- Lines before this chunk also contain the preceding PFC endpoint families, including PSP PFC restore fields immediately before the USB3_0 block.
- Lines after 39075 complete `BIF_CFG_DEV0_EPF0_2_PCIE_BAR4_CNTL` with `BAR_SIZE__SHIFT` and the BAR4 masks, then continue BAR5/BAR6, power-budget, DPA, secondary PCIe, lane equalization, ACS, ATS, SR-IOV, PASID, and later endpoint config fields.
- The complete PCI config endpoint function cannot be understood from this chunk alone because this range starts after earlier NBIO config/address blocks and stops partway through the endpoint-function PCIe enhanced BAR capability sequence.
- Runtime programming policy for these fields is outside this chunk. This report infers intended usage from generated register names and local AMDGPU register-header conventions, not from executable code in the range.


### chunk_c4ffa3e9320a_0017 lines 39076-41527

# Chunk Research: chunk_c4ffa3e9320a_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 39076-41527

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header segment. It contains C preprocessor constants for PCI configuration-space bitfields, not executable C logic. The visible range has 2,097 `#define` lines: 1,063 `__SHIFT` macros and 1,066 `_MASK` macros, plus a small number of macros whose names contain `_MASK` as part of the field spelling.

The chunk begins inside `BIF_CFG_DEV0_EPF0_2_PCIE_BAR4_CNTL`, continues through the end of the `BIF_CFG_DEV0_EPF0_2` GPU I/O virtualization block, then starts a new generated address block named `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`. The `BIF_CFG_DEV0_EPF1_1` section covers standard PCI config header fields, PCIe capabilities, error reporting, BAR sizing, power management, SR-IOV, and the beginning of the vendor-specific GPUIOV mailbox fields. The chunk ends inside `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1`.

## APIs And Data Defined

The API surface is a generated macro namespace consumed by AMDGPU code:

- `BIF_CFG_DEV0_EPF0_2_*__FIELD__SHIFT` and `BIF_CFG_DEV0_EPF0_2_*__FIELD_MASK` constants for endpoint/function `EPF0_2`.
- `BIF_CFG_DEV0_EPF1_1_*__FIELD__SHIFT` and `BIF_CFG_DEV0_EPF1_1_*__FIELD_MASK` constants for endpoint/function `EPF1_1`.
- Comment markers of the form `//REGISTER_NAME` group each register's fields; one marker, `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, starts the `EPF1_1` block.

Major visible register families include:

- PCIe BAR capability/control fields: BAR size support, BAR index, BAR total count, and BAR size for BAR4 continuation plus BAR5/BAR6 in `EPF0_2`, and BAR1 through BAR6 in `EPF1_1`.
- PCIe power and dynamic power allocation fields: power budget enhanced capability list/data/capability, DPA capability, DPA latency/status/control, and per-substate power allocation registers.
- PCIe link training/equalization fields: secondary enhanced capability list, `LINK_CNTL3`, lane error status, and lane 0-15 equalization control fields.
- Access control and address translation capabilities: ACS, ATS, page request interface, PASID, TPH requester, multicast, LTR, and ARI fields.
- SR-IOV fields: enhanced capability list, capability/control/status, VF counts and stride, VF device ID, supported/system page size, VF BAR base addresses, and migration state array offset.
- Vendor-specific GPUIOV fields: VSEC list/header, SR-IOV shadow, interrupt enable/status, reset control, hypervisor/virtual-function mailbox DWords, context, total framebuffer, per-VF framebuffer allocation fields, and UVD/VCE/GFX scheduler DWords.
- Standard `EPF1_1` PCI config header fields: vendor/device ID, command/status, class/revision, cache/latency/header/BIST, base address registers, adapter ID, ROM base, capability pointer, interrupt line/pin, and grant/latency fields.
- PCI/PCIe capability fields: power management capability/status-control, PCIe capability/device/link capability-control-status generations, MSI/MSI-X, virtual channel resources, device serial number, and advanced error reporting status/mask/severity/control/logging.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by register access code that reads, writes, or updates PCIe/NBIO configuration fields.

The typical consuming flow is:

1. An AMDGPU source file includes `nbio_7_0_sh_mask.h` together with matching offset/address headers.
2. Register helper macros token-paste or directly reference a register field's `__SHIFT` and `_MASK` constants.
3. The helper reads a register value, masks and shifts the selected field, then returns or updates the field value.
4. Higher-level NBIO, SOC15, or power-management logic uses those field operations to configure PCIe capabilities, virtualization, interrupts, and error handling.

Because the chunk contains only constants, it changes control flow only indirectly. Incorrect shifts or masks can cause consuming code to test the wrong status bit, enable the wrong control bit, or write a malformed multi-bit field.

## State And Data Effects

- The chunk itself has no mutable state, storage, functions, or side effects.
- Its constants describe layout within hardware configuration registers. State mutations occur in consumers that combine these masks/shifts with MMIO or config-space accesses.
- The visible fields can affect PCI command/status state, PCIe link status and equalization, MSI/MSI-X state, virtual channel resource state, power management and DPA state, ACS/ATS/PASID/page request controls, SR-IOV VF layout, AER error masks/severity/logs, GPUIOV interrupt state, reset control, VF mailbox handshakes, and per-VF framebuffer/scheduler metadata.
- `_MASK` values include 8-bit, 16-bit, 32-bit, and sparse bitfield masks. Several registers have all-ones `0xFFFFFFFFL` masks for whole-DWord fields such as BAR base addresses, scheduler DWords, and error log words.
- Naming is stateful from the consumer's perspective: `EPF0_2` and `EPF1_1` identify different generated configuration blocks even when field shapes are repeated.

## Dependencies

- Direct include users visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching register offset header for this ASIC family is expected to provide register addresses; this `*_sh_mask.h` file provides only bit positions and masks.
- AMDGPU register helpers depend on the conventional generated naming scheme: `REGISTER__FIELD__SHIFT` paired with `REGISTER__FIELD_MASK`.
- PCIe capability semantics come from the hardware register database and PCIe/SR-IOV/AER/ACS/ATS/PASID capability layouts; this chunk does not define symbolic enum values for field contents.
- Neighbor chunks in the same file define earlier `EPF0_2` fields before BAR4 and later `EPF1_1` fields after the mailbox DWord visible here.

## Risks And Invariants

- The main invariant is exact generated bitfield fidelity. A one-bit shift or mask error can silently corrupt hardware configuration, because most consumers compile successfully as long as the macro name exists.
- `__SHIFT` and `_MASK` macros must remain paired by register and field name. Local chunk validation is incomplete because the range starts and ends in the middle of register definitions.
- Repeated register shapes are intentional. For example lane equalization registers repeat across lanes 0-15, DPA substate power registers repeat across substates 0-7, SR-IOV VF BARs repeat across BAR indices, and GPUIOV VF framebuffer fields repeat across VF0-VF15.
- Widths are part of the ABI. Fields such as `SRIOV_TOTAL_VFS`, `VF_DEVICE_ID`, and `VENDOR_ID` are 16-bit; mailbox and scheduler DWord fields can cover an entire 32-bit register.
- Some fields represent write-sensitive controls or status bits, including reset, interrupt enable/status, error mask/severity, page request response failure, and SR-IOV enable bits. Consumers must apply the generated masks without broad writes that disturb adjacent fields.
- The `L` suffix on mask constants is consistent with generated kernel headers and should not be normalized away without checking all macro consumers and compiler-width assumptions.
- The file is generated-style data. Manual reformatting, renaming, sorting, or deduplicating repeated blocks risks breaking token-pasting consumers even if the visible numeric values look equivalent.

## Unresolved Cross-Chunk References

- Lines before 39076 contain the start of `BIF_CFG_DEV0_EPF0_2_PCIE_BAR4_CNTL`, including the `BAR_INDEX` and `BAR_TOTAL_NUM` shift macros. This chunk only sees `BAR_SIZE__SHIFT` and the masks for that register.
- Lines before this range also contain the earlier standard/capability fields for `BIF_CFG_DEV0_EPF0_2`; only its later PCIe extended capabilities and GPUIOV fields are visible here.
- Lines after 41527 contain the missing `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1__VF15_RCV_VALID__SHIFT` and all masks for `HVVM_MBOX_DW1`, followed by the rest of the `EPF1_1` GPUIOV vendor-specific block.
- Absolute register addresses, base indices, and address-block placement are outside this `sh_mask` chunk and must be resolved from matching NBIO offset/address headers.
- Runtime use sites that determine which `EPF0_2` or `EPF1_1` fields are actually programmed are outside the chunk, primarily in NBIO v7.0, SOC15, SR-IOV/GPUIOV, interrupt, power, and PCIe setup code.


### chunk_11ea70c04f59_0018 lines 41528-43998

# Chunk Research: chunk_11ea70c04f59_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 41528-43998

## Scope

This chunk is part of a generated AMD NBIO 7.0 register shift/mask header. It contains C preprocessor constants only: register field `__SHIFT` values and field `_MASK` values. There are no functions, structs, inline helpers, or executable control flow in this range.

The chunk starts in the middle of `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1` and ends in the middle of `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST`. Within the range, it defines 2,118 macros: 1,044 shift macros and 1,074 mask macros.

## APIs And Macro Surface

The public API surface is the macro naming convention used by AMDGPU register access code:

- `REGISTER__FIELD__SHIFT` gives the low bit index of a field.
- `REGISTER__FIELD_MASK` gives the bit mask for the field in the register value.
- Register groups are introduced by comments such as `//BIF_CFG_DEV0_EPF2_1_COMMAND`.
- Address block comments mark PCI function-style blocks, including `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, and `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`.

Major macro families covered:

- Tail of EPF1 GPU IOV vendor-specific metadata:
  - `HVVM_MBOX_DW1` tail masks for per-VF transmit acknowledgements and receive-valid bits.
  - `HVVM_MBOX_DW2` PF transmit acknowledgement and receive-valid bits.
  - `CONTEXT`, `TOTAL_FB`, `OFFSETS`, and per-VF `VF0_FB` through `VF15_FB` framebuffer size/offset fields.
  - Scheduler payload DWORD registers for `UVDSCH_DW0..8`, `VCESCH_DW0..8`, and `GFXSCH_DW0..8`, each exposed as full-width `DWn` fields.
- Complete `BIF_CFG_DEV0_EPF2_1_*` PCI configuration and extended capability masks.
- Complete `BIF_CFG_DEV0_EPF3_1_*` PCI configuration and extended capability masks.
- Partial `BIF_CFG_DEV0_EPF4_1_*` PCI configuration masks from `VENDOR_ID` through the first field of `MSI_CAP_LIST`.

## Register Areas

EPF1 GPUIOV portion:

- `HVVM_MBOX_DW1` encodes 16 virtual-function status pairs. Each VF has `TRN_ACK` and `RCV_VALID` bits. The chunk includes the tail shift for `VF15_RCV_VALID` and all masks for VF0 through VF15.
- `HVVM_MBOX_DW2` exposes PF-level `PF_TRN_ACK` and `PF_RCV_VALID`.
- `CONTEXT` exposes `CONTEXT_SIZE`, `LOC`, and `CONTEXT_OFFSET`.
- `TOTAL_FB` splits total frame buffer accounting into available and consumed 16-bit halves.
- `OFFSETS` stores 8-bit offsets for `UVDSCH`, `VCESCH`, and `GFXSCH`.
- `VF0_FB` through `VF15_FB` repeat the same two-field layout: a low 16-bit size and high 16-bit offset.
- `UVDSCH`, `VCESCH`, and `GFXSCH` scheduler entries are full 32-bit payload DWORDs.

EPF2 and EPF3 PCI config decode blocks:

- Standard PCI header fields: vendor/device IDs, command/status, revision/class/prog-interface, cache-line/latency/header/BIST, BARs, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management fields: vendor capability list, PMI capability list, `PMI_CAP`, `PMI_STATUS_CNTL`, `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCI Express capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2, and slot cap/control/status 2.
- MSI/MSI-X fields: capability list, message control, message address/data, masks, pending bits, MSI-X table, and MSI-X PBA.
- SATA capability/index/data fields.
- Vendor-specific enhanced capability fields.
- Advanced Error Reporting fields: enhanced cap list, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability control, header logs, and TLP prefix logs.
- BAR enhanced capability fields: BAR1 through BAR6 capability/control pairs.
- Power budget, DPA, ACS, and ARI enhanced capability fields.

EPF4 partial block:

- Starts a third repeated PCI config decode block for `BIF_CFG_DEV0_EPF4_1_*`.
- This chunk covers fields through PCIe link status 2 and slot cap/control/status 2.
- It ends after `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST__CAP_ID__SHIFT`; the corresponding `NEXT_PTR` shift and masks are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order:

1. Finish a GPUIOV mailbox/status definition started before this range.
2. Define remaining GPUIOV context, framebuffer allocation, and scheduler DWORD masks.
3. Define full EPF2 PCI config decode field masks.
4. Define full EPF3 PCI config decode field masks.
5. Begin EPF4 PCI config decode field masks.

Any effective control flow is in consumer code that reads or writes these registers, usually by combining a mask with a shift to extract or compose bitfields.

## State Modeled

The macros model hardware-visible register state, not software-owned state:

- SR-IOV/GPUIOV mailbox state between PF/HVVM and VFs.
- Per-VF framebuffer allocation size and offset state for VFs 0-15.
- Scheduler data for UVD, VCE, and GFX scheduling tables.
- PCI configuration-space state for endpoint functions EPF2, EPF3, and part of EPF4.
- PCIe capability, link, power management, interrupt, AER, ACS, ARI, DPA, BAR, and power-budget state.

Several registers are write-sensitive in normal PCIe terms, especially command/control fields, error status fields, interrupt enable/mask fields, BAR control fields, and AER status/mask/severity fields. This header does not encode access policy; it only provides bit layouts.

## Dependencies

Direct dependencies:

- C preprocessor use by AMDGPU/NBIO source files that include this generated header.
- Register-address definitions from neighboring generated headers, typically `nbio_7_0_offset.h` or related NBIO headers, are required to pair these masks with actual MMIO/config-space addresses.
- Consumer code must supply register access primitives and field manipulation helpers.

Semantic dependencies:

- PCI/PCIe configuration-space definitions for standard header, PM capability, PCIe capability, MSI/MSI-X, AER, ACS, ARI, DPA, and related extended capabilities.
- AMD-specific GPUIOV and vendor-specific capability layout definitions.
- Adjacent repeated blocks for EPF0/EPF1/EPF4+ are needed to understand symmetry and any function-specific deviations.

## Risks

- The chunk begins inside `HVVM_MBOX_DW1`; consumers auditing only this chunk would miss most `__SHIFT` definitions for the same register.
- The chunk ends inside `EPF4_1_MSI_CAP_LIST`; the mask pair for `CAP_ID` and the `NEXT_PTR` field live in the next chunk.
- EPF2 and EPF3 are near-identical repeated register blocks. Manual edits or hand-maintained translations risk copy/paste mistakes where a prefix changes but a field layout should remain identical.
- Many fields are status/control bits whose write behavior depends on hardware semantics. Using only masks without the hardware access rules can accidentally clear W1C status bits, enable/disable PCIe features, or corrupt BAR/capability settings.
- Full-width `0xFFFFFFFFL` masks and high-bit masks use `L` suffixes. Consumer code should avoid signedness surprises on platforms or helper macros that treat these constants as signed long.
- Partial and repeated block boundaries matter for generated parsers: comment headings are the only visible register grouping metadata in this header slice.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1`, including earlier per-VF `__SHIFT` definitions before line 41528.
- Previous chunk: likely contains EPF1 GPUIOV interrupt/reset and `HVVM_MBOX_DW0` fields that explain the mailbox protocol paired with `HVVM_MBOX_DW1/DW2`.
- Next chunk: continues `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST` with `NEXT_PTR` and mask definitions, then likely the rest of EPF4 MSI/MSI-X and extended capability definitions.
- Other chunks: contain register address offsets matching these shift/mask macros; this chunk alone cannot identify numeric register addresses.
- Consumer-code chunks are needed to determine which of EPF2/EPF3/EPF4 are actively used by AMDGPU paths and whether all exposed fields are read-only hardware descriptions or actively programmed by driver code.


### chunk_03c1d78e1119_0019 lines 43999-46479

# Chunk Research: chunk_03c1d78e1119_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 43999-46479

## Scope

This chunk is a slice of the generated NBIO 7.0 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, runtime statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,125 `#define` entries for PCI configuration-space bit positions and masks. The visible naming convention is the AMD generated register-header pattern: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed field mask. Consumers combine these constants with matching register address/offset symbols from the NBIO 7.0 offset header and with AMDGPU register field helper macros.

## APIs And Data Defined

The chunk exports compile-time field metadata for NBIO/NBIF PCIe configuration blocks under `BIF_CFG_DEV0_*`. The visible register families are centered on endpoint functions EPF4, EPF5, EPF6, and the beginning of EPF7:

- EPF4 continuation: the chunk starts inside `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST`, then completes EPF4 MSI, MSI-X, SATA, vendor-specific extended capability, Advanced Error Reporting, BAR extended capability, power budget, Dynamic Power Allocation, ACS, and ARI field macros.
- EPF5 full address block: line 44496 introduces `addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`. The block includes standard PCI config header fields, vendor/device identity, command/status, revision/class fields, cache/latency/header/BIST fields, BAR1-BAR6, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min/max latency, vendor capability, power-management capability/status, PCIe capability, device/link capability and control/status registers, MSI/MSI-X, SATA, vendor-specific extended capability, AER, BAR extension, power budget, DPA, ACS, and ARI.
- EPF6 full address block: line 45412 introduces `addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`. It mirrors the EPF5 layout with the same standard PCI, PCIe, MSI/MSI-X, SATA, AER, BAR, power, DPA, ACS, and ARI macro families, but all symbols are prefixed `BIF_CFG_DEV0_EPF6_1_`.
- EPF7 beginning: line 46328 introduces `addressBlock: nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`. This chunk covers the standard PCI header through the first mask of `BIF_CFG_DEV0_EPF7_1_PMI_CAP`.

Important field groups visible in this chunk include:

- PCI command/status controls: I/O access, memory access, bus mastering, special cycles, memory-write-invalidate, parity response, SERR, interrupt disable, interrupt status, capability-list support, DEVSEL timing, target/master aborts, system error, and parity-detected fields.
- Standard identity and header fields: vendor ID, device ID, revision, programming interface, subclass, base class, cache line, latency timer, header type, device type, BIST, BAR payloads, subsystem vendor/device IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management fields: PM capability list, PM version, PME clock, device-specific init, auxiliary current, D1/D2 support, PME support, power state, no-soft-reset, PME enable/status, data select/scale, and bridge extension fields where visible.
- PCIe capability fields: PCIe capability list, port type, slot implementation, interrupt message number, function-level reset, device capabilities, device control/status, link capabilities/control/status, second-generation capability/control/status fields, and slot capability/control/status placeholders.
- Interrupt capability fields: MSI capability list/control, 64-bit message address/data, per-vector mask and pending bits, MSI-X capability list/control, MSI-X table BIR/offset, and MSI-X PBA BIR/offset.
- Extended capability fields: vendor-specific extended capability header and scratch registers, AER capability/status/mask/severity/control/header logs/TLP prefix logs, resizable BAR capability/control for BAR1-BAR6, power budget, DPA, ACS, and ARI.

The EPF5 and EPF6 regions are highly repetitive by design. They expose parallel macro APIs for separate endpoint functions, and consumers may depend on the exact EPF instance suffix embedded in each macro name.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor definitions influence control flow only indirectly when included by C files that assemble or decode register values.

Typical consuming flow:

1. An AMDGPU or power-management source includes `nbio_7_0_sh_mask.h` with a matching NBIO offset header.
2. Code uses field helpers such as token-pasted `REG_SET_FIELD`/`REG_GET_FIELD` style macros, or direct mask/shift expressions, to build values for NBIO/PCIe configuration registers.
3. The resulting values are written to, or read from, hardware configuration registers through AMDGPU MMIO/config access paths.

Within this range, the visible constants describe PCIe endpoint configuration state rather than executable policy. Any behavioral sequencing, error handling, or hardware programming order is outside the chunk.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for mutable hardware state in NBIO/NBIF PCIe configuration space:

- PCI command and status fields can enable or report memory, I/O, bus-mastering, error, and interrupt behavior.
- BAR and ROM fields describe address window payloads used by PCI resource enumeration and mapping.
- PM, DPA, and power budget fields describe power-management capabilities, status, and allocation data.
- MSI/MSI-X fields describe interrupt capability, enablement, target addresses/data, masks, pending bits, table location, and PBA location.
- AER fields describe correctable/uncorrectable error status, masks, severities, header logs, ECRC controls, and TLP prefix logging.
- ACS and ARI fields describe peer-to-peer redirection, translation blocking, upstream forwarding, function grouping, and next-function metadata.

Because this file is pure macro data, local memory safety is not an issue. The relevant failure mode is hardware misconfiguration in consumers if a field shift or mask is wrong, missing, duplicated under the wrong EPF prefix, or paired with a register offset for a different function.

## Dependencies

- Direct include sites found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching register-address definitions are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; this chunk supplies only field shifts and masks.
- Consumers depend on AMDGPU register access and bitfield helper macros that expect exact generated names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The macro values encode an ASIC contract for NBIO 7.0. Similar symbols may exist in other NBIO generation headers, but the numeric layouts here should be treated as hardware-specific data.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit error in a shift or mask can silently set, clear, or read a different hardware field.
- Macro spelling is part of the API. Token-pasting helpers and generated tables can fail to compile if a register or field macro is renamed even when the numeric value is unchanged.
- EPF instance prefixes must not be mixed. EPF5, EPF6, and EPF7 symbols have similar field layouts, so copy/paste or generation errors can compile while targeting the wrong endpoint function.
- Repeated extended-capability structures must stay aligned with PCIe capability formats. MSI/MSI-X, AER, ACS, ARI, BAR extension, DPA, and power-budget fields are interpreted by standard PCIe logic and by hardware-specific code.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must not assume every macro represents a narrow bitfield.
- Reserved fields appear in standard PCIe capability placeholders. Consumers should preserve reserved bits according to the hardware programming model rather than inventing values from this header alone.
- The range starts and ends mid-register-group. Chunk-local completeness checks must account for definitions immediately outside the requested range.
- This is generated-style data. Manual edits risk divergence from the authoritative register database and the matching offset header.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk contain the `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST` heading and its `CAP_ID__SHIFT` entry. This chunk starts at `NEXT_PTR__SHIFT` and then the two masks, so EPF4 MSI capability-list coverage is incomplete locally.
- Lines before 43999 also contain the earlier EPF4 standard PCI, PCIe capability, device/link, and slot capability macros. This chunk only sees EPF4 from the end of MSI capability-list onward.
- Lines after 46479 complete `BIF_CFG_DEV0_EPF7_1_PMI_CAP` with the remaining masks, then continue into EPF7 PM status/control and later PCIe capability blocks. EPF7 coverage in this chunk is only the standard header plus a partial PM capability.
- Absolute MMIO/config offsets, register address macros, and any base-index metadata are outside this chunk in the matching NBIO offset header and surrounding source files.
- The actual programming paths that read or write EPF4/EPF5/EPF6/EPF7 configuration fields are outside this chunk. This report identifies include-level consumers, but the chunk itself does not reveal which individual macros are exercised at runtime.


### chunk_8d9f7b3ccb74_0020 lines 46480-48935

# Chunk Research: chunk_8d9f7b3ccb74_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 46480-48935

## Scope

This chunk is part of a generated AMDGPU NBIO 7.0 register shift/mask header. It contains preprocessor-only register field definitions for PCI/PCIe configuration-space blocks under `BIF_CFG_*`; there are no C functions, structs, variables, or executable statements in this range.

The chunk covers the tail of `BIF_CFG_DEV0_EPF7_1`, all visible definitions for `BIF_CFG_DEV1_EPF0_1`, and the start of `BIF_CFG_DEV1_EPF1_1`. It defines 2,138 macros in the requested range: 1,067 `__SHIFT` macros and 1,071 `_MASK` macros.

## API Surface

The exported API is a large set of C preprocessor constants. The naming scheme is:

- `BIF_CFG_<device>_<function>_1_<register>__<field>__SHIFT`
- `BIF_CFG_<device>_<function>_1_<register>__<field>_MASK`

These macros let driver code extract, set, or compose bitfields in NBIO BIF configuration registers. Typical consumers use the `_MASK` constant to isolate or clear a field and the `__SHIFT` constant to align field values.

Major register families visible in this chunk include:

- Power-management capability/status fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- Standard PCI configuration header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision registers, BARs, ROM BAR, interrupt line/pin, latency/min/max grant, and capability pointers.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe capability version 2 registers.
- MSI/MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data, mask/pending registers, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- SATA capability and indirect data port fields: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, `SATA_IDP_DATA`.
- PCIe extended capabilities: vendor-specific capability, virtual channel registers, advanced error reporting registers, BAR enhanced capability, power budget, dynamic power allocation, secondary PCIe capability, lane equalization controls, ACS, LTR, and ARI.

## Control Flow

There is no local control flow. The header contributes constants that become compile-time inputs to control flow elsewhere in the AMDGPU driver. Any branching, polling, read-modify-write sequencing, capability traversal, interrupt setup, or error handling based on these fields is outside this chunk.

The visible organization follows hardware register layout order:

1. Lines 46480-47242 finish `BIF_CFG_DEV0_EPF7_1`, starting mid-`PMI_CAP` mask list and continuing through standard PCIe, MSI/MSI-X, SATA, AER, BAR, power budget, DPA, ACS, and ARI definitions.
2. Lines 47244-48440 define `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, a complete visible register-field block for `BIF_CFG_DEV1_EPF0_1`.
3. Lines 48443-48935 define the start of `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, ending in the middle of `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1`.

## State and Data Model

The chunk has no mutable software state. Its data model is the hardware register bit layout:

- Single-bit feature and status flags use one-bit masks, such as command enables, interrupt disables, PME status, error flags, link-training state, MSI enable, and MSI-X enable.
- Multi-bit fields use contiguous masks paired with shifts, such as payload sizes, link speeds, negotiated widths, completion timeout values, BAR offsets, power allocation values, AER status fields, and lane equalization presets.
- Full-register fields use broad masks such as `0xFFFFFFFFL` for log, address, mask, pending, and reserved registers.
- Reserved fields are explicitly represented in some registers, which preserves hardware layout but should not imply that consumers may safely write arbitrary values.

The repeated device/function prefixes model separate PCI endpoint/function register windows. In this chunk the prefixes are:

- `BIF_CFG_DEV0_EPF7_1`
- `BIF_CFG_DEV1_EPF0_1`
- `BIF_CFG_DEV1_EPF1_1`

## Dependencies

This header depends only on the C preprocessor and the file-level include guard defined earlier in `nbio_7_0_sh_mask.h`. It does not include other files in this chunk.

Runtime dependencies are indirect: consumers must pair these shift/mask definitions with the corresponding register offset/address definitions, usually from sibling AMDGPU ASIC register headers. Correctness depends on those offset headers and these mask headers being generated from the same NBIO 7.0 register database.

The constants are Linux-kernel-style integer literals with an `L` suffix for masks. Consumer code should handle width/sign promotion carefully when combining these constants with 32-bit register values.

## Risks

- The file is generated-style and highly repetitive. Manual edits risk silent hardware programming bugs because a one-bit shift or mask error may still compile cleanly.
- The chunk starts and ends in the middle of logical register blocks. Any standalone review of this chunk lacks the first `PMI_CAP` shift definitions for `BIF_CFG_DEV0_EPF7_1` and the remaining `SATA_CAP_1` masks plus following `BIF_CFG_DEV1_EPF1_1` definitions.
- Reserved fields are exposed as masks. Consumers should preserve reserved bits according to hardware requirements rather than treating these macros as permission to overwrite them.
- Several capability families have nearly identical definitions across endpoint/function blocks. Copy/paste or generator drift between `DEV0_EPF7`, `DEV1_EPF0`, and `DEV1_EPF1` would be difficult to spot without automated comparison against the source register spec.
- Since this header contains only compile-time constants, there are no local tests in this chunk. Validation requires build coverage plus hardware/register-spec consistency checks in consumers.

## Unresolved Cross-Chunk References

- Lines before 46480 contain the start of `BIF_CFG_DEV0_EPF7_1_PMI_CAP`, including its comment header and `__SHIFT` definitions; this chunk only contains the tail masks for that register.
- Lines after 48935 contain the rest of `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1`, including at least `SATA_CAP_RESERVED2__SHIFT` and the mask definitions visible immediately after the requested range, followed by additional `DEV1_EPF1` registers.
- File-level context outside this chunk defines the include guard, preceding NBIO address blocks, and later address blocks. Those are needed to determine whether all device/function register windows are complete and consistently ordered.
- Consumer references are not visible here. Any actual API use of these macros must be resolved in AMDGPU driver source files and sibling ASIC register offset headers.


### chunk_bbb7b99b1ac8_0021 lines 48936-51580

# Chunk Research: chunk_bbb7b99b1ac8_0021

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 48936-51580

## Scope

This chunk is generated-style register field metadata for AMD NBIO 7.0. It contains C preprocessor `#define` constants only: each register field is represented by a `__SHIFT` value and a matching `_MASK` value. There are no functions, structs, inline helpers, enums, or executable statements in this slice.

The line range starts inside the `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1` register field list, continues through the tail of the `BIF_CFG_DEV1_EPF1_1` PCIe extended capability definitions, covers the full `nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` field-mask block, and then covers MSI-X table decode masks for AMDGFX, PSP, USB3_0, and the first part of USB3_1.

## APIs And Definitions

The public API surface of this chunk is a large set of preprocessor symbols consumed by AMDGPU/NBIO register access code elsewhere. The naming pattern is:

`<REGISTER>__<FIELD>__SHIFT` for the bit offset, and `<REGISTER>__<FIELD>_MASK` for the bit mask.

Major definition groups:

- `BIF_CFG_DEV1_EPF1_1_*`: tail end of endpoint function 1 configuration-space metadata, including SATA IDP index/data, PCIe vendor-specific extended capability, AER status/mask/severity, AER header/TLP prefix logs, resizable BAR capability/control registers for BAR1-BAR6, power budgeting, Dynamic Power Allocation, ACS, and ARI.
- `BIF_CFG_DEV1_EPF2_1_*`: endpoint function 2 PCI configuration-space metadata beginning at the `nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` address block. It includes standard PCI header fields, BARs, subsystem IDs, capability list pointers, power management, USB-related SBRN/FLADJ/DBESL fields, PCIe capability/status/control/link fields, MSI/MSI-X capability fields, SATA capability fields, AER, resizable BAR, power budget, DPA, ACS, and ARI.
- `PCIEMSIX_AMDGFX_PCIEMSIX_VECT0..31_*`: AMDGFX MSI-X table decoder fields. Each vector has address-low, address-high, message-data, and control definitions.
- `PCIEMSIX_PSP_PCIEMSIX_VECT0..31_*`: PSP MSI-X table decoder fields, following the same vector layout.
- `PCIEMSIX_USB3_0_PCIEMSIX_VECT0..31_*`: USB3_0 MSI-X table decoder fields, following the same vector layout.
- `PCIEMSIX_USB3_1_PCIEMSIX_VECT0..11_*`: first part of the USB3_1 MSI-X table decoder fields visible in this chunk.

Common field shapes:

- Capability-list registers use `CAP_ID`, `CAP_VER` or `NEXT_PTR` fields.
- AER uncorrectable/correctable registers expose status, mask, severity, and logging fields for PCIe error handling.
- MSI/MSI-X fields expose message control, message address/data, table/PBA BAR indicators, and table offsets.
- MSI-X table entries expose `MSG_ADDR_LO` at shift 2 with mask `0xFFFFFFFCL`, full-width `MSG_ADDR_HI` and `MSG_DATA`, and a one-bit `MASK_BIT`.

## Control Flow

There is no runtime control flow in this chunk. Include-time behavior is simple textual macro expansion by the C preprocessor. Runtime behavior depends entirely on call sites that include this header and use these masks with register read/modify/write helpers.

The apparent ordering still matters as register-map documentation:

- The first block continues the EPF1 capability chain.
- The EPF2 block is a sequential PCI config-space field map.
- The MSI-X table decoder blocks are repeated fixed-layout vector tables for separate clients.

## State

This file does not allocate or mutate software state. The constants describe hardware-visible register fields. When used by driver code, the fields correspond to hardware state such as:

- PCI command/status bits and class/header/BAR fields.
- Power management state, PME enable/status, and data-scale/data-select fields.
- PCIe link capability, negotiated link status, link control, link capability 2/control 2/status 2.
- MSI and MSI-X enable, mask, pending, table, PBA, address, and data fields.
- PCIe AER status/mask/severity bits and captured header/TLP prefix logs.
- ACS/ARI/DPA/resizable BAR capability and control state.

The MSI-X table decoder state is per vector. Each vector's message address, message data, and mask bit are independent, while full interpretation depends on matching address definitions from nearby address headers or earlier/later chunks.

## Dependencies

Direct dependencies are minimal because this chunk is macro-only. Practical dependencies are external:

- C translation units must include this header, directly or through AMDGPU/NBIO register headers.
- Register access helpers elsewhere must combine these masks with matching register offsets, which are not defined in this `_sh_mask.h` chunk.
- Matching address/register-index definitions are likely in companion generated headers such as `nbio_7_0_offset.h` or adjacent sections of this same source file.
- The hardware contract is AMD NBIO 7.0 PCIe/NBIO register layout. These masks are meaningful only for ASICs matching that register map.

## Risks

- The chunk begins mid-register at line 48936. `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1__SATA_CAP_BAR_LOC__SHIFT` and `__SATA_CAP_BAR_OFFSET__SHIFT` are immediately before the requested range, so a consumer looking only at this chunk sees an incomplete `SATA_CAP_1` definition.
- The chunk ends mid-USB3_1 MSI-X table after `PCIEMSIX_USB3_1_PCIEMSIX_VECT11_CONTROL`. Vectors 12-31 are outside this chunk, so any per-table completeness check must continue into the next chunk.
- Generated macro names are long and mechanically repetitive. A typo in a consumer can silently select a wrong endpoint/function/client if a similarly named macro exists.
- Some masks are narrower than 32 bits and use different literal widths (`0xFFL`, `0x00FFL`, `0xFFFFFFFFL`). Consumers should use unsigned register-width types to avoid sign/width surprises in expressions.
- AER, ACS, ARI, power, and MSI-X masks affect security/isolation, interrupt delivery, and error reporting when used in writes. Incorrect read/modify/write masks could enable peer-to-peer behavior, mask interrupts, or hide PCIe errors.
- This header does not encode access permissions, reset values, side effects, or write-one-to-clear semantics. Call sites must get those semantics from hardware documentation or higher-level driver policy.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1` is outside this range. The full SATA capability context and earlier EPF1 config-space fields must be resolved there.
- Previous chunk: EPF1 capability-list ordering before `SATA_CAP_1` is not visible here, so the complete PCI capability chain for EPF1 requires earlier lines.
- Next chunk: `PCIEMSIX_USB3_1_PCIEMSIX_VECT12` through `VECT31` are expected to continue after line 51580.
- Later companion blocks: MSI-X pending-bit or PBA decoder address blocks for AMDGFX/PSP/USB3 clients appear outside this range and are needed to understand complete MSI-X behavior.
- Offset definitions: this chunk provides masks/shifts but not register addresses. Any merged research should connect these symbols to the corresponding offset/header definitions.


### chunk_716419b61288_0022 lines 51581-54253

# Chunk Research: chunk_716419b61288_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 51581-54253

## Scope

This chunk is a generated-style AMD NBIO 7.0 register bitfield mask header slice. It contains C preprocessor constants only: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, global variables, branches, loops, or inline helpers in this range.

The range covers 2,031 `#define` lines: 1,016 shift definitions and 1,015 mask definitions. The extra shift comes from the ending boundary, which includes only `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2__T_POWER_ON_SCALE__SHIFT`; its matching value shift and masks are in the next chunk.

Major visible areas:

- Tail of the `PCIEMSIX_USB3_1` MSI-X table, covering vectors 12-31.
- Complete `PCIEMSIX_MP2`, `PCIEMSIX_GBE0`, and `PCIEMSIX_GBE1` MSI-X table definitions for vectors 0-31.
- MSI-X pending-bit-array (`PBA`) definitions for AMDGFX, PSP, USB3_0, USB3_1, MP2, GBE0, and GBE1.
- Beginning and large body of `nbio_pcie0_bifplr0_cfgdecp`, exposed as `BIFPLR0_1_*`, covering PCI/PCIe bridge configuration space, PM capability, PCIe capability, MSI, SSID, MSI mapping, vendor-specific capability, virtual channel capability, serial number, AER, secondary PCIe capability, ACS, multicast, and the start of L1 PM Substates control.

## APIs And Macro Surface

The public API surface is macro-only. Consumers combine these macros with matching NBIO 7.0 register address/offset macros from companion generated headers and AMDGPU register helpers such as `REG_SET_FIELD()`, `REG_GET_FIELD()`, `REG_SET()`, `REG_UPDATE()`, or equivalent bit operations.

Visible macro families include:

- `PCIEMSIX_USB3_1_PCIEMSIX_VECT12` through `VECT31`: MSI-X vector table fields for low message address, high message address, message data, and vector mask bit.
- `PCIEMSIX_MP2_PCIEMSIX_VECT0` through `VECT31`, `PCIEMSIX_GBE0_PCIEMSIX_VECT0` through `VECT31`, and `PCIEMSIX_GBE1_PCIEMSIX_VECT0` through `VECT31`: complete MSI-X vector-table layouts using `MSG_ADDR_LO` at bits 31:2, full-width `MSG_ADDR_HI`, full-width `MSG_DATA`, and one-bit `MASK_BIT`.
- `PCIEMSIX_*_PCIEMSIX_PBA`: full-width `MSIX_PENDING_BITS` fields for device-specific MSI-X pending-bit arrays.
- `BIFPLR0_1_VENDOR_ID` through bridge base/limit/interrupt controls: conventional PCI bridge config fields, including command enables, status/error bits, class code, header type, BIST, bus numbering, I/O and memory windows, prefetchable windows, capability pointer, interrupt line/pin, and bridge control.
- `BIFPLR0_1_PMI_*`: power-management capability list, capability flags, PME support/status/control, data select/scale, and power-state selection.
- `BIFPLR0_1_PCIE_*`: PCIe capability registers for device/link/slot/root capabilities, controls, and status, plus second-generation device/link/slot registers.
- `BIFPLR0_1_MSI_*`, `BIFPLR0_1_SSID_*`, and `BIFPLR0_1_MSI_MAP_*`: MSI capability fields, subsystem/vendor identifiers, and MSI mapping capability/address fields.
- `BIFPLR0_1_PCIE_VENDOR_SPECIFIC*`, `PCIE_VC*`, `PCIE_DEV_SERIAL_NUM*`, `PCIE_ADV_ERR*`, `PCIE_SECONDARY*`, `PCIE_ACS*`, `PCIE_MC*`, and `PCIE_L1_PM_SUB*`: enhanced capability headers and fields for vendor-specific data, virtual channels, serial number, Advanced Error Reporting, secondary PCIe equalization, Access Control Services, multicast, and L1 PM substates.

## Control Flow

There is no executable control flow in this chunk. Its runtime effect is indirect:

1. Driver code includes this shift/mask header along with matching NBIO register address headers.
2. The driver reads a PCIe/NBIO MMIO or config-space register value, or constructs a new value for a write.
3. Shared register helpers use the `__SHIFT` and `_MASK` constants to insert or extract fields.
4. Hardware behavior changes through the external read/write path, not through this header itself.

The implied hardware programming flows are visible from the register groupings:

- MSI-X setup writes per-vector message address/data and may set or clear the per-vector mask bit; PBA registers expose pending interrupt bits.
- PCI bridge setup controls I/O, memory, bus-master, SERR/parity, bus numbering, and bridge memory/I/O decode windows.
- PCIe capability programming reads capability headers and negotiates device, link, slot, and root features, including payload size, read request size, ASPM, link speed/width, slot interrupts, and root error reporting.
- MSI and MSI mapping fields define interrupt delivery configuration outside the MSI-X tables.
- AER fields expose uncorrectable/correctable error status, mask, severity, header logs, TLP prefix logs, root error command/status, and source ID data.
- Secondary PCIe lane equalization fields provide per-lane downstream/upstream TX preset and RX preset hint encodings for lanes 0-15.
- ACS, multicast, and L1 PM Substates fields expose later enhanced-capability controls that influence isolation, multicast behavior, and low-power link state entry/exit.

## State Represented

This chunk defines no mutable C state. It encodes hardware register state as bit positions and masks:

- Interrupt routing state: MSI-X vector address/data/mask entries, MSI message controls/address/data, MSI-map capability state, and MSI-X pending bits.
- PCI bridge state: command enables, status/error indications, bus topology numbers, I/O and memory apertures, prefetchable window upper halves, interrupt routing, and bridge reset/control bits.
- Power-management state: PM capability metadata, PME support/enables/status, auxiliary current, D-state selection, data scaling/select, and L1 PM Substates timing/threshold controls.
- PCIe link and device state: capability versions, device/port type, payload/read request sizes, error enables, link speed/width capability and negotiated status, ASPM/link-disable/retrain controls, slot power/attention indicators, root control/status, and second-generation device/link capability bits.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, first-error pointer, ECRC controls, header logs, root error command/status, and error source identifiers.
- Virtual-channel and traffic-class state: VC capability/control/status and VC0/VC1 resource capability/control/status fields.
- Security/isolation and multicast state: ACS capability/control bits for validation, translation blocking, P2P redirect, upstream forwarding, egress control, and multicast group/address/receive/block/overlay fields.
- Lane equalization state: per-lane equalization preset and hint fields for lanes 0-15.

## Dependencies

- The matching NBIO 7.0 address/register definition headers are required to bind these field macros to MMIO or config-space offsets.
- AMDGPU/NBIO/PCIe driver code supplies all runtime behavior through register read/write helpers; this chunk only provides compile-time constants.
- The correctness of every constant depends on the AMD register database or generator that produced `nbio_7_0_sh_mask.h` and its companion headers.
- Adjacent chunks are required for the complete `PCIEMSIX_USB3_1` MSI-X table and the complete `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2` register.
- PCI and PCIe specification knowledge is needed to interpret many field encodings, access permissions, reset values, write-one-to-clear behavior, and valid enumerated values; this header only exposes bit placement.

## Risks

- Manual edits are high risk because this is hardware ABI data. A wrong shift or mask will compile but can silently misroute interrupts, misconfigure bridge apertures, corrupt PCIe capability reporting, or break error/power-management handling.
- The chunk starts after `PCIEMSIX_USB3_1` vectors 0-11, so the USB3_1 MSI-X table is incomplete without the previous chunk.
- The chunk ends after only one shift definition for `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2`; consumers need the next chunk for `T_POWER_ON_VALUE` and both masks.
- Several register names contain fields whose hardware name is `MASK`, producing generated names such as `*_ERR_MASK` registers and `*_MASK` field suffixes. Tools must preserve these names rather than normalizing them.
- Field semantics are not encoded. Status, mask, enable, clear, pending, and error bits may be read-only, write-one-to-clear, latched, self-clearing, or reserved depending on the hardware spec.
- Full-width fields such as message data/address high words, PBA pending bits, header logs, TLP prefix logs, serial-number words, and multicast masks must still be accessed with the correct register width and ordering.
- PCIe enhanced capability lists use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields. Incorrect constants would affect capability walking or reporting even though this header has no validation logic.
- Repeated MSI-X vector blocks and lane equalization blocks are mechanically parallel; copy/generator drift between vector numbers, devices, or lanes would be hard to detect by compilation alone.

## Unresolved Cross-Chunk References

- Previous chunk: needed for `PCIEMSIX_USB3_1_PCIEMSIX_VECT0` through `VECT11` and the address-block comment that introduces the USB3_1 MSI-X table.
- Previous chunks: needed for AMDGFX, PSP, USB3_0, and early USB3_1 MSI-X table definitions that correspond to the PBA definitions visible here.
- Next chunk: needed to complete `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2` and continue the following PCIe enhanced capabilities, beginning with DPC registers visible immediately after this range.
- External address headers: needed to map each `PCIEMSIX_*` and `BIFPLR0_1_*` field to actual offsets and access paths.
- External driver users: needed to determine which fields are actively programmed by Linux, which are exposed only for generated completeness, and which require write-one-to-clear, read-only, or preservation of reserved bits.


### chunk_6cb91383d924_0023 lines 54254-56634

# Chunk Research: chunk_6cb91383d924_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 54254-56634

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header segment. It contains 2,179 preprocessor definitions: 1,096 `...__SHIFT` constants and 1,083 `..._MASK` constants. There are no functions, structs, enums, includes, executable statements, storage definitions, or compile-time conditionals visible in this range.

The range starts in the middle of `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2`, continues through the remaining `BIFPLR0_1` PCIe DPC, Root Port PIO, and ESM capability field definitions, then introduces `addressBlock: nbio_pcie0_bifplr1_cfgdecp`. The remainder covers a large `BIFPLR1_1` PCI/PCIe root-port configuration-space field namespace from standard PCI config header fields through DPC, Root Port PIO, and ESM capability fields. The chunk ends in the middle of `BIFPLR1_1_PCIE_ESM_CAP_6`.

## API Surface

The exported API is a flat C preprocessor namespace. Each register field is represented as one or both of:

- `REGISTER__FIELD__SHIFT`: the bit offset for the field.
- `REGISTER__FIELD_MASK`: the mask for the field in the containing register.

No register addresses are defined here. Consumers must pair these field macros with address/offset macros from companion NBIO register headers and with AMDGPU register read/write helpers elsewhere.

Major visible macro groups:

- `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2`: the visible tail of the L1 PM substate control-2 field layout, covering `T_POWER_ON_VALUE` shift and the scale/value masks.
- `BIFPLR0_1_PCIE_DPC_*`: Downstream Port Containment enhanced capability header, capability, control, status, and error-source fields. These expose trigger enable/status/reason, interrupt enable/status, software trigger, poisoned TLP egress blocking, DL active error correction, root-port busy state, PIO log size, and first-error pointer fields.
- `BIFPLR0_1_PCIE_RP_PIO_*`: root-port PIO error status, mask, severity, system error, exception, header logs, implementation-specific log, and prefix logs. The repeated error fields cover config, I/O, and memory unsupported-request, completer-abort, and completion-timeout categories.
- `BIFPLR0_1_PCIE_ESM_*`: ESM capability list/header/status/control fields plus `ESM_CAP_1` through `ESM_CAP_7`. These enumerate supported equalization or data-rate steps from `8P0G` through `28P0G` in tenth-step increments, with one bit per supported rate point.
- `BIFPLR1_1_*` standard PCI/PCI-to-PCI bridge config fields: vendor/device ID, command/status, revision/class codes, cache/latency/header/BIST, bus numbering, I/O and memory base/limit windows, prefetchable windows, capability pointer, interrupt line/pin, and bridge/extended bridge controls.
- `BIFPLR1_1_PMI_*`: power-management capability and status/control fields, including PME support/status, D-state selection, NoSoftRst, and data-scale/data-select fields.
- `BIFPLR1_1_PCIE_*` base PCIe capability fields: PCIe capability header, device/link/slot/root capability, control, and status registers, including payload size, read request size, relaxed ordering, error reporting enables, link speed/width, ASPM, RCB, retrain/disable, slot power/indicator/control, PME interrupt, CRS visibility, and related status bits.
- `BIFPLR1_1_DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`: PCIe capability 2 and link 2 fields for completion timeout, LTR, OBFF, atomic ops, TPH, EETLP prefix support, target link speed, compliance/de-emphasis, equalization controls, selected de-emphasis, and equalization phase status.
- `BIFPLR1_1_MSI_*`, `SSID_*`, and `MSI_MAP_*`: MSI capability list/control/address/data fields, subsystem vendor/device IDs, and MSI mapping capability/address fields.
- `BIFPLR1_1_PCIE_VENDOR_SPECIFIC*` and `PCIE_VC*`: vendor-specific extended capability fields and virtual-channel capability/control/status/resource fields for VC0 and VC1.
- `BIFPLR1_1_PCIE_DEV_SERIAL_NUM_*`: device serial-number extended capability header and two 32-bit serial-number words.
- `BIFPLR1_1_PCIE_ADV_ERR_RPT_*` and AER fields: uncorrectable/correctable error status, masks, severity, advanced error capability/control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- `BIFPLR1_1_PCIE_SECONDARY_*`: secondary PCIe extended capability fields, link control 3, lane error status, and per-lane equalization controls for lanes 0 through 15.
- `BIFPLR1_1_PCIE_ACS_*`: Access Control Services capability and control bits such as source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, and egress-vector size.
- `BIFPLR1_1_PCIE_MC_*`: multicast capability/control, address, receive, block-all, block-untranslated, and overlay BAR fields.
- `BIFPLR1_1_PCIE_L1_PM_SUB_*`: L1 PM substate capability list, capability, control, and control-2 fields for L1.1/L1.2 support/enables, common-mode restore time, LTR threshold, and power-on timing.
- `BIFPLR1_1_PCIE_DPC_*`, `BIFPLR1_1_PCIE_RP_PIO_*`, and `BIFPLR1_1_PCIE_ESM_*`: `BIFPLR1_1` mirrors the DPC, Root Port PIO, and ESM field families described for `BIFPLR0_1`. In this chunk, `BIFPLR1_1_PCIE_ESM_CAP_6` is only partially visible.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows generated hardware register order:

1. Complete the visible tail of `BIFPLR0_1` L1 PM substate control-2 fields.
2. Emit `BIFPLR0_1` DPC, Root Port PIO, and ESM capability fields.
3. Start the `nbio_pcie0_bifplr1_cfgdecp` address block at line 54870.
4. Emit `BIFPLR1_1` standard PCI bridge config-space fields.
5. Emit `BIFPLR1_1` PCI PM, PCIe base capability, MSI, SSID, MSI map, vendor-specific, virtual-channel, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, Root Port PIO, and ESM field groups.
6. Stop partway through `BIFPLR1_1_PCIE_ESM_CAP_6`.

Runtime behavior is supplied by code outside this header. Typical consumers read a 16-bit or 32-bit register value, mask with `..._MASK`, shift by `...__SHIFT`, and interpret or update the field according to hardware rules.

## State Model

This chunk does not own software state. It models hardware register state by naming bit positions and masks for PCI, PCIe, NBIO port-layer, error-reporting, power-management, containment, and equalization-related fields.

Important state categories represented here:

- PCI bridge configuration state: command enables, status/error bits, bus numbering, resource windows, interrupt routing, and bridge controls.
- PCIe link/device state: maximum/current payload/read-request sizes, link speed/width, training state, ASPM, common clock, retrain/disable controls, slot/root status, completion timeout, LTR, OBFF, equalization, de-emphasis, and link autonomous bandwidth bits.
- Error state and error policy: AER uncorrectable/correctable status bits, masks, severity controls, root error commands/status, DPC trigger state, Root Port PIO exception classes, and PIO header/prefix logs.
- Interrupt and capability state: MSI control/address/data, PM capability/status/control, SSID fields, MSI mapping fields, device serial number words, vendor-specific headers, and PCIe extended capability list links.
- Isolation and traffic policy state: virtual-channel arbitration/resource controls, ACS capability/control bits, multicast controls, and PIO request class handling.
- Power-management state: L1 PM substate support/enables, common-mode restore time, LTR L1.2 threshold, and T_POWER_ON scale/value fields.
- ESM rate bitmap state: `ESM_CAP_*` fields expose one-bit support flags for named rate points such as `8P0G`, `16P5G`, `23P5G`, and similar values.

Several field families intentionally repeat across `BIFPLR0_1` and `BIFPLR1_1`. These are separate hardware/register namespaces, not duplicate software definitions.

## Dependencies

- The rest of `nbio_7_0_sh_mask.h` provides the include guard, earlier field definitions, and later field definitions outside this range.
- Companion generated NBIO 7.0 headers are required for register addresses and offsets. This chunk only describes bit positions and masks.
- AMDGPU NBIO/PCIe code, PCI config accessors, DPC/AER handlers, power-management code, and link-training/equalization code are likely runtime users, but no call sites are visible in this header segment.
- Semantic interpretation depends on PCI/PCIe specifications and AMD NBIO 7.0 register documentation. The macros do not encode access width, read/write permissions, write-one-to-clear behavior, reset domain, firmware ownership, valid programming sequence, or reserved-bit handling.
- Numeric masks use `L`-suffixed C integer literals. Callers should use types wide enough for the 32-bit masks such as `0xFFFFFFFFL`, `0xE0000000L`, and `0xFFF00000L`.

## Risks

- This is generated hardware ABI data. Manual edits can silently break register extraction or update logic while still compiling cleanly.
- The chunk starts and ends mid-register-family. A consumer or generated-report merger must not treat this line range as a complete definition of `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2` or `BIFPLR1_1_PCIE_ESM_CAP_6`.
- Many macros differ only by instance prefix (`BIFPLR0_1` vs `BIFPLR1_1`), lane number, VC number, or capability block. Copying a mask from the wrong instance or field family would compile but target the wrong register layout.
- Status/error fields may be hardware-updated or write-one-to-clear in real registers. This header does not distinguish read-only status, write-clear status, sticky error bits, or side-effecting control bits.
- Read-modify-write users must preserve reserved and unrelated fields. Masks here identify visible fields but do not say which reserved bits are safe to write as zero.
- PCIe capability-list and extended-capability headers include `CAP_ID`, `CAP_VER`, `NEXT_PTR`, and related fields. Mismatch between these masks and address/default headers can corrupt software enumeration of PCIe capabilities.
- DPC, AER, Root Port PIO, ACS, multicast, L1 PM substate, and ESM fields are operationally sensitive. Incorrect programming can affect error containment, interrupt routing, peer-to-peer isolation, link power state entry/exit, link equalization behavior, or logged error diagnosis.

## Unresolved Cross-Chunk References

- Previous chunk: required for the start of `BIFPLR0_1_PCIE_L1_PM_SUB_CNTL2`, including at least the preceding control-2 shift definitions and surrounding L1 PM substate context.
- Next chunk: required for the remainder of `BIFPLR1_1_PCIE_ESM_CAP_6` masks after `ESM_23P5G_MASK` and the following `BIFPLR1_1_PCIE_ESM_CAP_7` fields.
- Earlier `BIFPLR0_1` context: this chunk only contains the tail of the `BIFPLR0_1` port-layer capability set. Standard PCI/PCIe, MSI, AER, secondary PCIe, ACS, multicast, and L1 PM substate fields for that instance are outside this range.
- File-level context: the include guard and any file comments/license are outside this chunk.
- Register-address and default-value headers: needed to associate these masks/shifts with physical register offsets and reset/default values.
- Runtime users: not visible here. Inspecting AMDGPU NBIO, PCIe, AER/DPC, power-management, and link-training code is needed to determine which fields are read for diagnostics, programmed during initialization, or left as hardware documentation only.


### chunk_c20c28d43403_0024 lines 56635-59036

# Chunk Research: chunk_c20c28d43403_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 56635-59036

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header slice. It contains 2,182 `#define`s: 1,088 `REGISTER__FIELD__SHIFT` constants and 1,094 `REGISTER__FIELD_MASK` constants, plus 216 `//` grouping comments. There are no functions, types, executable statements, includes, or conditionals in the requested range.

The range starts in the middle of `BIFPLR1_1_PCIE_ESM_CAP_6`, showing only later mask definitions for ESM rates `23P6G` through `24P9G`, then includes the full visible `BIFPLR1_1_PCIE_ESM_CAP_7` group. It then switches to address block `nbio_pcie0_bifplr2_cfgdecp`, where it defines the full `BIFPLR2_1` PCI/PCIe bridge configuration field map from base PCI header registers through advanced PCIe extended capabilities and ESM capability bitmaps. The final part starts address block `nbio_pcie0_bifplr3_cfgdecp` and covers the beginning of the analogous `BIFPLR3_1` field map through `BIFPLR3_1_DEVICE_CNTL2__LTR_EN__SHIFT`; that final register continues after the chunk.

## APIs And Data Contract

The API surface is the set of preprocessor constants consumed by AMD GPU register helper macros. For each visible field, the header exposes:

- `REGISTER__FIELD__SHIFT`: low-bit position of the field within the register.
- `REGISTER__FIELD_MASK`: already-positioned mask for the field.

The naming contract is textual as well as numeric. Consumers normally pass register and field tokens to token-pasting helpers; those helpers expect exactly this `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling. Representative groups include:

- `BIFPLR2_1_COMMAND__MEM_ACCESS_EN__SHIFT` and `_MASK`, defining classic PCI command bits.
- `BIFPLR2_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `_MASK`, defining PCIe device-control payload sizing.
- `BIFPLR2_1_LINK_CNTL2__TARGET_LINK_SPEED__SHIFT` and `_MASK`, defining Gen-speed target selection metadata.
- `BIFPLR2_1_PCIE_UNCORR_ERR_STATUS__*` and sibling mask/severity groups, defining Advanced Error Reporting field positions.
- `BIFPLR2_1_PCIE_LANE_0_EQUALIZATION_CNTL` through `BIFPLR2_1_PCIE_LANE_15_EQUALIZATION_CNTL`, defining per-lane equalization fields.
- `BIFPLR3_1_DEVICE_CAP2__LTR_SUPPORTED__SHIFT` and `_MASK`, defining a PCIe capability bit for the next BIFPLR instance.

This chunk does not define register addresses. It only defines field layout. Address or index constants must come from paired NBIO register offset/address headers.

## Register Families Covered

The opening lines complete part of the previous `BIFPLR1_1` ESM capability bitmap:

- Tail masks for `BIFPLR1_1_PCIE_ESM_CAP_6`, covering supported ESM speeds from `23P6G` to `24P9G`.
- Full `BIFPLR1_1_PCIE_ESM_CAP_7`, covering `25P0G` through `28P0G` speed bits with paired shifts and masks.

The `BIFPLR2_1` address block is the primary content of the chunk. It includes:

- PCI bridge header fields: vendor/device ID, command/status, revision/class code, cache-line/latency/header/BIST, bus numbering, I/O and memory base/limit registers, interrupt line/pin, bridge controls, and secondary status.
- Power management capability fields: PM capability list pointer, capability attributes, PME support/status, data scale/select, bridge extension, and B2/B3 behavior.
- PCIe capability fields: device, link, slot, root, and PCIe 2.0 capability/control/status registers, including payload size, read request size, ASPM, retrain/link status, hotplug/slot controls, PME root status, completion timeout, ARI, atomic ops, IDO, LTR, OBFF, link speed, equalization, and slot status fields.
- MSI and subsystem ID capability fields, plus MSI mapping address and capability metadata.
- Vendor-specific and virtual-channel extended capability fields, including VC0/VC1 resource capability, control, status, TC-to-VC mapping, VC enable, and arbitration fields.
- Device serial number extended capability fields.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- PCIe secondary capability fields: link control 3, lane error status, and lane 0 through lane 15 equalization controls.
- ACS and multicast capability fields, including source validation, translation blocking, redirect controls, direct translated P2P, Egress Control Vector, multicast address/receive/block/overlay BAR fields.
- L1 PM substate fields for ASPM L1.1/L1.2, common-mode restore time, T-power-on, enable bits, threshold, and scale/value controls.
- Downstream Port Containment and RP PIO fields, including DPC capabilities, enable/control/status, trigger reason, interrupt status, error source, PIO status/mask/severity/sys-error/exception, header logs, implementation-specific log, and prefix logs.
- ESM capability list/header/status/control plus ESM capability bitmaps 1 through 7, covering speed support fields from low ESM ranges through `28P0G`.

The `BIFPLR3_1` address block begins near the end and repeats the same structural PCI/PCIe bridge register layout for another PLR instance:

- Base PCI bridge header fields through bridge controls.
- PM and PCIe capability fields through device/link/slot/root capabilities and status.
- `BIFPLR3_1_DEVICE_CAP2` in full, followed by the first shift definitions of `BIFPLR3_1_DEVICE_CNTL2`.

## Control Flow

There is no local control flow. Runtime behavior is created elsewhere when driver code includes this header and uses these constants in register reads, writes, or read-modify-write operations.

Typical external flow is:

1. Driver code selects an NBIO/BIF/PCIe register address for a specific PLR instance.
2. A register helper expands a register/field token into this header's shift and mask constants.
3. The helper packs, extracts, sets, clears, or tests the relevant bitfield.
4. Hardware state changes in the NBIO PCIe bridge, link, slot, AER, DPC, VC, ACS, multicast, L1 PM, or ESM block.

The chunk does not express ordering, locks, polling loops, reset timing, write-one-to-clear behavior, or hardware ownership. Those rules must be implemented by callers or defined in hardware documentation.

## State And Semantics

The state represented here is hardware register layout, not software storage. Each macro describes a bit position or mask in a PCI/PCIe configuration or extended capability register.

Several visible field families imply distinct hardware semantics:

- Command and bridge-control bits gate I/O, memory, bus mastering, SERR, interrupt disable, VGA/ISA routing, parity handling, and bridge retry behavior.
- Status and error fields expose interrupt state, target/master aborts, parity/system errors, correctable and uncorrectable PCIe errors, DPC trigger state, RP PIO exceptions, and PME state.
- Device and link control fields affect PCIe payload size, read request size, relaxed ordering, no-snoop, common clock, retraining, link disable, ASPM/power management, speed targeting, compliance mode, de-emphasis, LTR, OBFF, ARI, atomic operations, and IDO behavior.
- Slot and root fields model hotplug, power controller/indicator, attention button, presence detect, electromechanical interlock, DL state change, PME requestor/status, and root error signaling.
- VC, ACS, and multicast fields model traffic-class mapping, virtual-channel enable/negotiation, P2P redirect and completion redirect policy, translated/untranslated multicast handling, and overlay BAR address composition.
- AER, DPC, and RP PIO fields are diagnostic and containment-related; some are likely sticky or write-one-to-clear in hardware, but that access policy is not encoded by mask macros.
- ESM capability fields are dense capability bitmaps where each named speed bit maps one-to-one to a single mask bit.

Field widths vary from single-bit flags to full 32-bit logs such as `PCIE_HDR_LOG*`, `PCIE_TLP_PREFIX_LOG*`, and RP PIO log registers. Multi-bit masks rely on callers supplying values that fit the field width before shifting and masking.

## Dependencies

This chunk depends on the rest of `nbio_7_0_sh_mask.h` for file-level include guards, licensing, earlier register groups, and later continuation of `BIFPLR3_1` definitions. It also implicitly depends on generated NBIO address/offset headers that provide the actual register locations corresponding to these shift/mask names.

Expected consumers are AMD GPU register-access helpers that use token-pasting conventions, such as `REG_GET`, `REG_SET`, `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, `RREG32`, or related AMDGPU/NBIO helper layers. The exact caller set is outside this chunk, but the macro naming pattern is designed for those helper APIs.

The visible register names mirror standard PCI and PCIe capability structures, so callers also depend on PCIe architectural semantics for fields such as command/status, PM capability, MSI, AER, ACS, DPC, L1 PM substates, link control/status, root status, and virtual channels.

## Risks And Edge Cases

- The chunk begins mid-register in `BIFPLR1_1_PCIE_ESM_CAP_6`; earlier shifts and masks for that register are outside the requested range.
- The chunk ends mid-register in `BIFPLR3_1_DEVICE_CNTL2`; remaining shift definitions and all masks for that register are outside the requested range.
- These are generated constants with no local validation. A wrong mask, shift, or token name can compile cleanly while corrupting adjacent hardware bits at runtime.
- The `L` suffix is used on mask constants. Consumers should use integer types wide enough for 32-bit masks such as `0x80000000L` and `0xFFFFFFFFL`, especially on environments where `long` width assumptions matter.
- Reserved fields are explicitly represented in some capability/status registers. Callers should preserve reserved bits unless the hardware specification says otherwise.
- Many error/status fields may be sticky or write-one-to-clear, but this header does not distinguish read-only, write-only, self-clearing, sticky, or W1C behavior.
- Link control, DPC, AER, VC, ACS, multicast, L1 PM, and ESM fields can have sequencing or enablement dependencies not expressed here. Treating fields as independent toggles can cause link instability, incorrect containment behavior, or broken PCIe capability negotiation.
- Per-lane equalization macros are replicated for lanes 0 through 15. Off-by-one lane selection in consumer code would still expand to valid macros but affect the wrong lane.
- `BIFPLR2_1` and `BIFPLR3_1` groups are structurally similar. Copy/paste or token-generation errors can silently select the wrong PLR instance.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `BIFPLR1_1_PCIE_ESM_CAP_6` group header and its earlier field definitions, including lower ESM speed bits from `22P0G` through `23P5G`.
- The next chunk is needed for the rest of `BIFPLR3_1_DEVICE_CNTL2`, including `OBFF_EN`, `END_END_TLP_PREFIX_BLOCKING`, and all corresponding masks, plus subsequent `BIFPLR3_1` PCIe capability groups.
- Address definitions are not present in this chunk. The paired NBIO 7.0 offset/address headers are needed to map these fields to actual register addresses.
- Runtime users are outside this range. The chunk alone cannot prove which fields are read-only, write-one-to-clear, protected by locks, shadowed, or sequenced during NBIO/PCIe initialization.
- The hardware register generator and authoritative NBIO/PCIe specification are not visible here, so detailed semantics beyond field names, shifts, masks, and standard PCIe meanings remain externally defined.


### chunk_7050ec943f75_0025 lines 59037-61447

# Chunk Research: chunk_7050ec943f75_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 59037-61447

## Scope Summary

This chunk is a generated AMD NBIO 7.0 register bitfield-mask header segment. It contains only C preprocessor definitions and register-block comments; there are no functions, types, variables, includes, inline helpers, or executable branches in this line range.

The visible definitions cover the tail of the `BIFPLR3_1` PCIe configuration/register mask set and the beginning/middle of the `BIFPLR4_1` set. Each field normally appears as a pair of compile-time constants:

- `REGISTER__FIELD__SHIFT`, giving the bit offset.
- `REGISTER__FIELD_MASK`, giving the already-positioned mask.

These macros are part of the driver-facing register API used by AMDGPU code when extracting or updating hardware register fields through helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`.

## APIs and Macro Surface

The chunk exports preprocessor constants for PCI/PCIe configuration-space and enhanced-capability registers. Major visible groups are:

- `BIFPLR3_1_DEVICE_CNTL2` tail at the chunk start, including completion timeout, ARI, AtomicOp, IDO, LTR, OBFF, and end-to-end TLP prefix blocking fields. The first lines are a continuation from the previous chunk.
- `BIFPLR3_1_LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`, exposing supported link speeds, compliance controls, autonomous speed disable, de-emphasis, and equalization status bits.
- `BIFPLR3_1_MSI_*`, `SSID_*`, and `MSI_MAP_*`, exposing MSI capability list, message address/data, subsystem IDs, and MSI mapping fields.
- `BIFPLR3_1_PCIE_VENDOR_SPECIFIC*`, `PCIE_VC*`, and `PCIE_PORT_VC*`, covering vendor-specific enhanced capabilities and virtual-channel resource capability/control/status fields for VC0 and VC1.
- `BIFPLR3_1_PCIE_ADV_ERR_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_HDR_LOG*`, `PCIE_ROOT_ERR_*`, `PCIE_ERR_SRC_ID`, and `PCIE_TLP_PREFIX_LOG*`, covering Advanced Error Reporting status, masks, severity, header logs, root error command/status, source IDs, and TLP prefix logs.
- `BIFPLR3_1_PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and per-lane `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`, exposing PCIe link equalization and preset/hint fields.
- `BIFPLR3_1_PCIE_ACS_*`, exposing Access Control Services capability/control fields such as source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, and completion redirect validation.
- `BIFPLR3_1_PCIE_MC_*`, exposing multicast capability/control/address/receive/block/overlay BAR fields.
- `BIFPLR3_1_PCIE_L1_PM_SUB_*`, exposing L1 PM substates capability and controls, including ASPM L1.1/L1.2, PCI-PM L1.1/L1.2, common-mode restore time, T_POWER_ON scale/value, and enable thresholds.
- `BIFPLR3_1_PCIE_DPC_*` and `BIFPLR3_1_PCIE_RP_PIO_*`, exposing Downstream Port Containment capability/control/status/error-source fields and Root Port PIO status/mask/severity/system-error/exception/header-log/prefix-log fields.
- `BIFPLR3_1_PCIE_ESM_*`, exposing an ESM vendor capability list/header/status/control plus large capability bitmaps (`PCIE_ESM_CAP_1` through `CAP_7`) for many data-rate support points from `ESM_8P0G` through `ESM_28P0G`.
- New address block marker at line 60402: `nbio_pcie0_bifplr4_cfgdecp`.
- `BIFPLR4_1_*` PCI bridge configuration-space masks from vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bus numbering, I/O and memory window registers, interrupt/bridge control, PM capability, PCIe capability/device/link/slot/root capability and control/status registers, device/link second-generation capability/control/status, MSI/SSID/MSI-map, vendor-specific and virtual-channel capabilities, device serial number, and AER fields.
- `BIFPLR4_1_PCIE_LANE_0_EQUALIZATION_CNTL` through the beginning of `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`; the chunk ends before the lane 10 block is complete.

The macro naming is the contract. Consumers construct field helper arguments from the register and field names; changing names, masks, or shifts would break compile-time field manipulation even though this header has no callable API.

## Control Flow

There is no runtime control flow in this chunk. The only processing is compile-time C preprocessing:

- The preprocessor publishes numeric constants to C compilation units that include this register header, directly or through aggregate AMDGPU ASIC headers.
- Runtime behavior emerges only in external driver code that reads or writes registers and uses these constants to extract, set, clear, or test fields.
- The sequence of definitions is structurally ordered by PCI/PCIe configuration layout and generated address blocks, not by callable execution order.

The visible "flow" across the data is register-layout progression: `BIFPLR3_1` capability and enhanced-capability masks are completed first, then the file switches to the `BIFPLR4_1` address block and repeats a similar PCI/PCIe register map for another logical port/function.

## State Represented

The chunk does not allocate or mutate software state. It represents hardware state schemas:

- PCI command/status state, bridge windows, bus numbers, class/revision IDs, interrupt pins/lines, and bridge controls for `BIFPLR4_1`.
- PCIe device/link/slot/root capability and control/status state, including link speed/width, ASPM/L1 PM, hot-plug and root error signaling.
- MSI and subsystem identity state.
- AER state: uncorrectable/correctable error status bits, masks, severity bits, ECRC controls, header logs, TLP prefix logs, root error reporting command/status, and error source IDs.
- DPC and root-port PIO diagnostic state for `BIFPLR3_1`.
- Link equalization state and per-lane preset/hint fields for both `BIFPLR3_1` and the visible portion of `BIFPLR4_1`.
- ESM capability bitmaps for many link data-rate increments in `BIFPLR3_1`.

The constants encode register layout only. The actual values live in device MMIO/configuration registers and are accessed elsewhere.

## Dependencies and Integration Points

This header depends on the wider generated AMD register-header convention:

- Offset/address definitions for the same register names are expected in sibling generated headers; this file only supplies field shifts and masks.
- AMDGPU field helpers such as `REG_GET_FIELD` and `REG_SET_FIELD` depend on the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming pattern.
- Consumers in AMDGPU, RAS, PCIe configuration, reset, error handling, and power-management code may include this header indirectly through ASIC-specific aggregate headers.
- The bit definitions mirror PCI/PCIe architectural concepts, including PCI bridge configuration space, PCI Express capability structures, Advanced Error Reporting, ACS, VC, DPC, L1 PM substates, and lane equalization.

No local include relationship is visible in this chunk because it is a middle segment of a large header.

## Risks and Edge Cases

- The chunk starts in the middle of `BIFPLR3_1_DEVICE_CNTL2`; a standalone review of this chunk cannot see the earlier shift definitions for fields such as completion timeout, ARI, AtomicOp, IDO, and LTR.
- The chunk ends in the middle of `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`; the visible block has only the first two shift definitions and lacks the remaining shifts and masks.
- Many macros have names ending in `..._MASK_MASK` for mask-register fields, for example AER mask registers. This is intentional under the generator's `REGISTER__FIELD_MASK` convention, but it is easy to misread as duplication or a typo.
- Width varies by register: some masks are 8-bit or 16-bit PCI config fields, others are 32-bit enhanced-capability fields. Consumers must use the correct register width and access path.
- Several groups are repeated nearly verbatim between `BIFPLR3_1` and `BIFPLR4_1`. Copy/paste or generator drift between logical ports would be hard to spot manually; validation should compare against authoritative register specifications or generator input.
- Reserved masks are explicitly defined for several registers. Driver code should avoid writing reserved bits unless the hardware specification says the full reserved mask is safe for a particular operation.
- ESM capability bitmaps are dense generated enumerations. Off-by-one errors in shift/mask pairs would silently report incorrect supported data rates.

## Unresolved Cross-Chunk References

- Previous chunk: must provide the beginning of `BIFPLR3_1_DEVICE_CNTL2`, including the earlier `__SHIFT` definitions that pair with masks visible at lines 59039-59048.
- Previous chunk: likely contains earlier `BIFPLR3_1` PCIe capability/device/link/slot/root definitions before the `DEVICE_CNTL2` tail visible here.
- Next chunk: must complete `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL` by adding the missing upstream preset/hint shifts and all masks for lane 10.
- Next chunk: likely continues `BIFPLR4_1` lane equalization definitions for lanes beyond 10 and any following enhanced capabilities.
- Whole-file merge should confirm how `BIFPLR3_1` and `BIFPLR4_1` address blocks relate to neighboring `BIFPLR*_1` blocks and to the corresponding offset header.


### chunk_51d69dcf8ed5_0026 lines 61448-63846

# Chunk Research: chunk_51d69dcf8ed5_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 61448-63846

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header slice. It contains only preprocessor constants and grouping comments for PCIe/NBIO register fields. There are no functions, structs, enums, executable statements, include directives, or local preprocessor conditionals in the requested range.

The range contains 2,174 `#define` lines: 1,088 `__SHIFT` macros and 1,086 `_MASK` macros. These constants define field bit positions and already-positioned masks for PCIe configuration-space style registers under `BIFPLR4_1_*` and `BIFPLR5_1_*`.

The range starts inside `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`: line 61448 begins with the later shift definitions for that register, while its comment and first two shifts are in the previous chunk. The range ends inside `BIFPLR5_1_PCIE_ESM_CAP_4`: lines 63843-63846 define only the first four ESM data-rate support shifts, while the remaining shifts and all masks for that register continue in the next chunk.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register access helpers. Each field generally has two constants:

- `REGISTER__FIELD__SHIFT`: the low bit position of `FIELD` inside `REGISTER`.
- `REGISTER__FIELD_MASK`: the mask for the field after it has already been shifted into its containing register.

Representative examples visible in this chunk:

- `BIFPLR4_1_PCIE_LANE_11_EQUALIZATION_CNTL__DOWNSTREAM_PORT_TX_PRESET__SHIFT` and `_MASK` describe PCIe lane equalization presets.
- `BIFPLR4_1_PCIE_ACS_CAP__P2P_REQUEST_REDIRECT__SHIFT` and `_MASK` describe Access Control Services capability bits.
- `BIFPLR5_1_COMMAND__BUS_MASTER_EN__SHIFT` and `_MASK` describe standard PCI command register bits for a BIFPLR5 function.
- `BIFPLR5_1_PCIE_UNCORR_ERR_STATUS__MALFORMED_TLP_ERR__SHIFT` and `_MASK` describe Advanced Error Reporting uncorrectable error status fields.
- `BIFPLR5_1_PCIE_ESM_CAP_1__ESM_8P0G__SHIFT` and `_MASK` describe Equalization Status Monitor data-rate capability bits.

The constants are intended for token-pasting register helper macros rather than direct string lookup. A consumer can combine a register token and field token to find the matching shift and mask. This makes the exact spelling of register and field names part of the API contract.

## Register Families Covered

The first visible part continues the `nbio_pcie0_bifplr4_cfgdecp` address block that begins before this range. It covers the tail of the BIFPLR4 PCIe capability map:

- Per-lane equalization controls for BIFPLR4 lanes 10-15, plus the tail of lane 10. Each lane exposes downstream/upstream TX preset and RX preset-hint fields.
- ACS enhanced capability list, capability bits, and control enables for source validation, translation blocking, peer-to-peer redirection, upstream forwarding, egress control, and direct translated peer-to-peer.
- Multicast capability/control/address/receive/block/overlay BAR registers.
- L1 PM Substates capability, control, and control2 fields for L1.1/L1.2 support, enable bits, common-mode restore time, LTR threshold, and power-on timing.
- Downstream Port Containment capability, control, status, and error source ID fields.
- Root Port PIO status, mask, severity, system error, exception, header log, implementation-specific log, and prefix log fields.
- PCIe ESM capability list, header, status, control, and ESM capability bitmap registers `CAP_1` through `CAP_7`, spanning rate bits from `ESM_8P0G` through `ESM_28P0G`.

At line 62246 the chunk switches to `// addressBlock: nbio_pcie0_bifplr5_cfgdecp`. The BIFPLR5 section starts from standard PCI configuration identity and bridge registers and proceeds through PCIe extended capabilities:

- Standard PCI identity and class/configuration registers: vendor ID, device ID, command, status, revision ID, program interface, subclass, base class, cache line, latency, header, and BIST.
- Bridge/resource registers: bus numbers, I/O base and limit, memory base and limit, prefetchable memory base/limit, upper prefetchable base/limit, high I/O base/limit, interrupt line/pin, bridge control, and secondary status.
- Power management, MSI, SSID, and MSI mapping capability registers.
- PCIe capability registers: device/link/slot/root capabilities, controls, and statuses, plus second-generation capability/control/status registers.
- Vendor-specific, virtual channel, device serial number, Advanced Error Reporting, secondary PCIe, lane error status, and lane equalization registers.
- ACS, multicast, L1 PM Substates, DPC, Root Port PIO, and ESM registers mirroring the BIFPLR4 tail section.

## Control Flow

There is no local runtime control flow. The comments group fields by register but do not affect compilation. Runtime behavior appears only when code elsewhere includes this header and uses these definitions in register access paths.

The expected external flow is:

1. Driver code selects a BIFPLR4 or BIFPLR5 register address from a companion generated address or offset header.
2. A register helper macro expands a register and field token into this header's `__SHIFT` and `_MASK` constants.
3. The helper reads, writes, or read-modify-writes the register using the mask and shift.
4. Hardware state changes in the PCIe/NBIO block, or a status/capability field is decoded from a hardware read.

This chunk does not define sequencing for link training, AER clearing, DPC handling, L1 PM transitions, multicast programming, ACS policy, ESM setup, or bridge-window configuration. It only supplies bitfield metadata for those flows.

## State And Semantics

The state represented here is hardware register layout, not software-owned storage. Each macro describes how to pack or unpack a named field in a 16-bit or 32-bit PCIe/NBIO register. Masks use C integer literals with an `L` suffix and are already aligned to their target bit positions.

Important hardware-state categories visible in the range:

- PCI command and status state, including I/O, memory, bus master, parity, SERR, interrupt disable, target/master abort, parity error, and capability-list bits.
- Bridge routing and resource-window state, including bus-number windows, memory windows, I/O windows, prefetchable memory windows, VGA/ISA forwarding, parity/SERR controls, and secondary-status bits.
- PCIe link/device state, including max payload, phantom functions, extended tags, endpoint L0s/L1 latency, ASPM, RCB, link disable/retrain, common clock, link speed, negotiated width, slot events, PME, CRS, LTR, OBFF, atomic operation support, IDO, EETLP, and emergency power reduction fields.
- Interrupt and power-management state, including PMI capability/status/control, MSI enable/count/address/data, SSID, and MSI mapping fields.
- Error-reporting state, including AER uncorrectable/correctable status/mask/severity, header logs, root error command/status, error source IDs, TLP prefix logs, DPC trigger/status fields, and Root Port PIO classification fields.
- PCIe isolation/resource features, including ACS and multicast capability/control/address/block/overlay fields.
- Link training and equalization state, including lane error status, per-lane equalization presets, link equalization requests, and ESM data-rate bitmaps.

Many fields are single-bit flags; others are multi-bit values such as payload size, request size, link speed, link width, power limits, latency scales, bus numbers, memory bases/limits, error source IDs, and ESM data-rate bitmaps. Correct consumers must treat `_MASK` values as positioned masks and shift raw field values by the paired `__SHIFT` before insertion.

## Dependencies

This chunk depends on the surrounding generated header for file-level structure, license, include guard, and the beginning and end of split register groups. The include guard and earlier `nbio_pcie0_bifplr4_cfgdecp` address-block comment are outside this range.

External dependencies are implicit:

- Companion NBIO 7.0 address/offset headers are required to know which MMIO or PCI configuration offsets correspond to these register names. This file only defines field positions and masks.
- AMDGPU register helper macros are expected to consume the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention through token pasting.
- Hardware register documentation or generated XML/source data is required for access semantics such as read-only, write-one-to-clear, sticky status, self-clearing, and reserved behavior. Those semantics are not encoded by shift/mask macros.
- Consumer code must select the matching BIFPLR4 or BIFPLR5 register namespace. The similarly shaped register families can compile with the wrong namespace if a caller mixes address and mask tokens from different blocks.

## Risks And Edge Cases

- The chunk begins mid-register at `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`. A merged per-file analysis must recover the missing comment and the `DOWNSTREAM_PORT_*` shift definitions from the previous chunk.
- The chunk ends mid-register at `BIFPLR5_1_PCIE_ESM_CAP_4`. The rest of the `ESM_16P*`, `ESM_17P*`, and `ESM_18P*` shifts and all masks for that register are in the next chunk.
- Generated hardware headers are brittle under manual edits. A single incorrect shift or mask can silently corrupt PCIe configuration, link training, interrupt routing, AER/DPC handling, or power-management behavior.
- Masks do not encode access permissions. Status fields such as AER errors, DPC status, Root Port PIO status, PME status, and link status may be sticky, write-one-to-clear, or hardware-updated; incorrect generic writes could clear or preserve the wrong bits.
- Reserved fields are present in several PCIe capability/status registers. Consumers should preserve reserved bits unless an authoritative hardware sequence says otherwise.
- BIFPLR4 and BIFPLR5 sections repeat many register names with different prefixes. Copying a field from one prefix to the other may compile but can mismatch the selected register address.
- Bridge-window fields and base/limit high fields are split across registers. Consumers need paired register programming logic outside this chunk to avoid inconsistent I/O or memory decode windows.
- ACS, multicast, DPC, AER, L1 PM Substates, and ESM fields have policy and sequencing implications that are not represented here. The macros make fields addressable; they do not validate whether a combination is legal for a given ASIC or link state.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`, including its grouping comment and the `DOWNSTREAM_PORT_TX_PRESET` and `DOWNSTREAM_PORT_RX_PRESET_HINT` shift definitions.
- Previous chunk: needed for the beginning of the `nbio_pcie0_bifplr4_cfgdecp` address block and earlier BIFPLR4 standard/PCIe capability registers.
- Next chunk: needed for the remainder of `BIFPLR5_1_PCIE_ESM_CAP_4`, including shifts after `ESM_16P3G` and all corresponding masks.
- Next chunk: needed for later BIFPLR5 ESM capability bitmap registers after `PCIE_ESM_CAP_4`.
- Outside this file: register addresses, reset/default values, generated source specifications, and all driver call sites that decide when these fields are read or written.


### chunk_c4fa45fd2280_0027 lines 63847-66233

# Chunk Research: chunk_c4fa45fd2280_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 63847-66233

## Scope

This chunk is a generated AMD NBIO 7.0 register bitfield mask/shift header segment. It contains preprocessor constants only: visible register fields are exposed as `__SHIFT` and `__MASK` macros, with comment headers naming the hardware register blocks. There are no C functions, structs, enums, runtime branches, or direct MMIO operations in this range.

The requested range starts in the middle of the `BIFPLR5_1_PCIE_ESM_CAP_4` definition, completes the BIFPLR5_1 ESM capability bitmap tail, defines the full visible `nbio_pcie0_bifplr6_cfgdecp` address block, and then enters the `nbio_pcie0_bifp0_pciedir_p` direct PCIe-port block through the first part of physical-layer error injection.

## APIs Defined In This Chunk

The API surface is the generated macro namespace consumed by AMDGPU register programming and decoding code:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Callers combine these constants with paired register offset headers and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, `WREG32`, and SOC15-style register accessors outside this file.

### BIFPLR5_1 ESM Capability Tail

Lines 63847-64087 finish the previous BIFPLR5_1 PCIe Equalization Search Mode capability bitmap series:

- The chunk begins inside `BIFPLR5_1_PCIE_ESM_CAP_4`; the `ESM_16P0G` through part of `ESM_18P7G` shifts are visible at the top, with matching masks for `ESM_16P0G` through `ESM_18P9G`.
- `BIFPLR5_1_PCIE_ESM_CAP_5` maps `ESM_19P0G` through `ESM_21P9G` to one-bit shift and mask entries.
- `BIFPLR5_1_PCIE_ESM_CAP_6` maps `ESM_22P0G` through `ESM_24P9G`.
- `BIFPLR5_1_PCIE_ESM_CAP_7` continues the ESM bitmap beyond that range and ends immediately before the next address block.

These macros represent supported PCIe ESM data-rate/setting capability bits for the previous BIFPLR5_1 block. Their register header and the beginning of `CAP_4` are outside the chunk.

### BIFPLR6_1 PCI Configuration Header And Bridge Registers

Lines 64090-64271 begin `addressBlock: nbio_pcie0_bifplr6_cfgdecp` and define standard PCI/PCIe configuration-space and bridge fields for `BIFPLR6_1`:

- Device identity and class fields: `VENDOR_ID`, `DEVICE_ID`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, and `BIST`.
- PCI command/status control: `COMMAND` and `STATUS` expose I/O, memory, bus-master, special-cycle, invalidate, VGA, parity, SERR, fast-back-to-back, interrupt-disable, capability-list, interrupt, devsel, master abort, target abort, parity, and related bits.
- Bridge window and bus topology fields: `SUB_BUS_NUMBER_LATENCY`, `IO_BASE_LIMIT`, `SECONDARY_STATUS`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, `PREF_BASE_UPPER`, `PREF_LIMIT_UPPER`, and `IO_BASE_LIMIT_HI`.
- Capability pointer and interrupt/bridge controls: `CAP_PTR`, `INTERRUPT_LINE`, `INTERRUPT_PIN`, `IRQ_BRIDGE_CNTL`, and `EXT_BRIDGE_CNTL`.

### Power Management, PCIe Core, Device, Link, Slot, And Root Capability Registers

Lines 64272-64631 define conventional PCI PM and PCIe capability registers:

- PM capability/list/status: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL` cover capability IDs, version, D1/D2 support, PME clock/support, aux current, power state, PME enable/status, data select/scale, B2/B3 support, and soft reset.
- PCIe capability base: `PCIE_CAP_LIST` and `PCIE_CAP` expose capability ID, next pointer, version, device/port type, slot implementation, and interrupt message number.
- Device capability/control/status: `DEVICE_CAP`, `DEVICE_CNTL`, and `DEVICE_STATUS` define payload size, phantom functions, extended tags, L0s/L1 latency, role-based error reporting, captured slot power, error reporting enables, relaxed ordering, max payload/read request, FLR, AUX power, transaction pending, and error status bits.
- Link capability/control/status: `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS` define link speed/width, ASPM, L0s/L1 exit latency, clock/power management, link bandwidth notification, common clock, retrain, disable, active-state flags, negotiated speed/width, slot clock config, and bandwidth-management/status bits.
- Slot/root capability and control/status: `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, and `ROOT_STATUS` define hotplug, MRL, presence, power controller, attention/power indicators, PME, CRS visibility, and root PME request/status fields.
- PCIe capability version 2 blocks: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2` define completion timeout, ARI, atomic ops, IDO, LTR, OBFF, TLP prefixes, supported/target link speed, equalization, SKP OS support, and reserved fields.

### MSI, SSID, MSI Mapping, Vendor-Specific, And Virtual Channel Capabilities

Lines 64634-64788 define additional BIFPLR6_1 capability structures:

- MSI registers: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, `MSI_MSG_DATA`, and `MSI_MSG_DATA_64`.
- Subsystem ID registers: `SSID_CAP_LIST` and `SSID_CAP`.
- MSI mapping registers: `MSI_MAP_CAP_LIST`, `MSI_MAP_CAP`, `MSI_MAP_ADDR_LO`, and `MSI_MAP_ADDR_HI`.
- Vendor-specific enhanced capability: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Virtual channel registers: `PCIE_VC_ENH_CAP_LIST`, `PCIE_PORT_VC_CAP_REG1`, `PCIE_PORT_VC_CAP_REG2`, `PCIE_PORT_VC_CNTL`, `PCIE_PORT_VC_STATUS`, `PCIE_VC0_RESOURCE_CAP`, `PCIE_VC0_RESOURCE_CNTL`, `PCIE_VC0_RESOURCE_STATUS`, `PCIE_VC1_RESOURCE_CAP`, `PCIE_VC1_RESOURCE_CNTL`, and `PCIE_VC1_RESOURCE_STATUS`.

These macros model capability-list linkage, MSI configuration, subsystem identifiers, vendor scratch fields, and VC0/VC1 traffic-class mapping, arbitration, enablement, and negotiation state.

### Serial Number, Advanced Error Reporting, Secondary Link, ACS, MC, L1 PM, And DPC

Lines 64793-65491 define most of the BIFPLR6_1 extended PCIe capability set:

- Device serial number: `PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`, `PCIE_DEV_SERIAL_NUM_DW1`, and `PCIE_DEV_SERIAL_NUM_DW2`.
- Advanced Error Reporting: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, `PCIE_ROOT_ERR_CMD`, `PCIE_ROOT_ERR_STATUS`, `PCIE_ERR_SRC_ID`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`.
- Secondary PCIe link and equalization: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and per-lane equalization controls for lanes 0 through 15.
- Access Control Services: `PCIE_ACS_ENH_CAP_LIST`, `PCIE_ACS_CAP`, and `PCIE_ACS_CNTL`.
- Multicast capability: `PCIE_MC_ENH_CAP_LIST`, `PCIE_MC_CAP`, `PCIE_MC_CNTL`, multicast address/receive/block registers, untranslated block registers, and overlay BAR registers.
- L1 PM substates: `PCIE_L1_PM_SUB_CAP_LIST`, `PCIE_L1_PM_SUB_CAP`, `PCIE_L1_PM_SUB_CNTL`, and `PCIE_L1_PM_SUB_CNTL2`.
- Downstream Port Containment and RP PIO logging: `PCIE_DPC_ENH_CAP_LIST`, `PCIE_DPC_CAP_LIST`, `PCIE_DPC_CNTL`, `PCIE_DPC_STATUS`, `PCIE_DPC_ERROR_SOURCE_ID`, `PCIE_RP_PIO_STATUS`, `PCIE_RP_PIO_MASK`, `PCIE_RP_PIO_SEVERITY`, `PCIE_RP_PIO_SYSERROR`, `PCIE_RP_PIO_EXCEPTION`, `PCIE_RP_PIO_HDR_LOG0` through `HDR_LOG3`, `PCIE_RP_PIO_IMPSPEC_LOG`, and `PCIE_RP_PIO_PREFIX_LOG0` through `PREFIX_LOG3`.

These fields are used for PCIe reliability, error classification/masking, root-port error reporting, lane equalization diagnostics, access control, multicast windows, low-power substates, containment, and PIO first-error/header logging.

### BIFPLR6_1 ESM Capability Block

Lines 65494-65931 define the BIFPLR6_1 PCIe ESM capability:

- `PCIE_ESM_CAP_LIST`, `PCIE_ESM_HEADER_1`, and `PCIE_ESM_HEADER_2` expose the enhanced capability list metadata, ESM vendor ID, revision, length, and capability ID.
- `PCIE_ESM_STATUS` exposes minimum time-in-electrical-idle value and scale.
- `PCIE_ESM_CTRL` exposes Gen3 and Gen4 data-rate selections plus the ESM enable bit.
- `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7` provide one-bit capability maps for supported ESM data-rate/settings. The visible names progress by tenths, starting at `ESM_8P0G` in `CAP_1` and continuing through higher ranges in later capability registers.

The BIFPLR6_1 ESM block mirrors the BIFPLR5_1 ESM capability pattern visible at the chunk start, but belongs to the new BIFPLR6_1 address block.

### BIFP0 PCIe Direct-Port Registers

Lines 65934-66233 start `addressBlock: nbio_pcie0_bifp0_pciedir_p` and define the beginning of the direct PCIe-port register mask set:

- Basic port registers: `BIFP0_PCIEP_RESERVED`, `BIFP0_PCIEP_SCRATCH`, and `BIFP0_PCIEP_PORT_CNTL`.
- Transmit-side controls and identifiers: `BIFP0_PCIE_TX_CNTL`, `BIFP0_PCIE_TX_REQUESTER_ID`, `BIFP0_PCIE_TX_VENDOR_SPECIFIC`, `BIFP0_PCIE_TX_REQUEST_NUM_CNTL`, `BIFP0_PCIE_TX_SEQ`, `BIFP0_PCIE_TX_REPLAY`, and `BIFP0_PCIE_TX_ACK_LATENCY_LIMIT`.
- Flow-control credit registers: `BIFP0_PCIE_TX_CREDITS_ADVT_P`, `ADVT_NP`, `ADVT_CPL`, `INIT_P`, `INIT_NP`, `INIT_CPL`, `TX_CREDITS_STATUS`, `TX_CREDITS_FCU_THRESHOLD`, `BIFP0_PCIE_FC_P`, `FC_NP`, and `FC_CPL`.
- Link lane status: `BIFP0_PCIE_P_PORT_LANE_STATUS`.
- Error and receive controls: `BIFP0_PCIE_ERR_CNTL`, `BIFP0_PCIE_RX_CNTL`, `BIFP0_PCIE_RX_EXPECTED_SEQNUM`, `BIFP0_PCIE_RX_VENDOR_SPECIFIC`, and `BIFP0_PCIE_RX_CNTL3`.
- Receive credit allocation: `BIFP0_PCIE_RX_CREDITS_ALLOCATED_P`, `RX_CREDITS_ALLOCATED_NP`, and `RX_CREDITS_ALLOCATED_CPL`.
- Physical-layer error injection begins at `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`, with fields for lane, framing, SKP parity/LFSR, loopback underflow/overflow, deskew, 8b/10b disparity/decode, SKP OS, invalid ordered-set identifier, and bad sync header injection. The next transaction-layer error-injection register starts after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only practical flow is compile-time inclusion: once this header is included, the macros become available to C translation units that program or decode NBIO PCIe registers.

Runtime control flow that depends on these macros is outside this file:

- PCIe enumeration, bridge configuration, hotplug, PME, MSI, LTR, OBFF, ASPM, and link-training paths can pack or decode the BIFPLR6_1 PCI/PCIe capability fields.
- AER, DPC, RP PIO, ACS, multicast, L1 PM substate, and equalization handlers can decode status bits, program masks/severity/control bits, and read logging registers.
- Low-level PCIe port bring-up, credit accounting, replay/ACK handling, receive filtering, and error injection paths can use the BIFP0 direct-port masks.

## State And Data Effects

This chunk has no direct state mutation. It defines numeric constants for fields in memory-mapped or config-space hardware registers.

The represented hardware state includes:

- BIFPLR5_1 and BIFPLR6_1 ESM capability bitmaps and ESM enable/rate/status controls.
- BIFPLR6_1 PCI identity, class code, command/status, bus numbering, memory/I/O window, interrupt, bridge-control, and capability-list state.
- PCIe device/link/slot/root configuration and status, including error enables, payload sizes, ASPM/LTR/OBFF, link speed/width, equalization, hotplug, PME, CRS visibility, and slot power controls.
- MSI message control/address/data, subsystem IDs, MSI mapping, vendor-specific scratch registers, and virtual-channel arbitration/resource state.
- AER/DPC/RP PIO state, including uncorrectable/correctable status, masks, severity, root error command/status, source IDs, header/TLP prefix logs, PIO masks/severity/syserror/exception, and containment trigger state.
- ACS, multicast, L1 PM substate, secondary link/equalization, lane error, and per-lane equalization control state.
- BIFP0 direct PCIe port transmit/receive state, including requester IDs, sequence/replay/ACK latency, advertised/initial/current credits, lane reversal/width, receive filtering, timeouts, PASID-related unsupported-request filtering, and RX credit allocation.
- BIFP0 physical-layer error-injection controls for targeted testing or hardware validation paths.

## Dependencies

- Register offsets are not defined in this `*_sh_mask.h` chunk. Consumers need paired NBIO 7.0 offset headers, generated register declarations, or SOC15/IP discovery tables to locate each register.
- Correct use depends on AMDGPU register helper APIs that apply masks and shifts consistently, especially `REG_SET_FIELD`/`REG_GET_FIELD` style helpers.
- The visible names mirror PCI/PCIe specification concepts, but access type, reset value, write-one-to-clear behavior, sequencing rules, and legal values are outside this chunk.
- The macros are ASIC/IP-version ABI constants. Similar BIFPLR, BIFP, or PCIe fields in other NBIO versions may not have identical positions or masks.
- Error-injection fields likely require external validation/debug gating and hardware sequencing not expressible in this header.

## Risks And Invariants

- The chunk boundaries split definitions. The first visible line is inside `BIFPLR5_1_PCIE_ESM_CAP_4`, and the final visible line is inside `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`; both neighboring chunks are needed for complete register definitions.
- These constants are hardware ABI. Any incorrect mask or shift can break PCIe config-space programming, error reporting, link training, interrupt routing, virtualization isolation, or direct-port diagnostics.
- Many fields are status or error bits with likely write-one-to-clear or sticky semantics. This header only provides bit positions; callers must preserve the correct access model from hardware documentation.
- Capability-list `NEXT_PTR`, enhanced-capability `CAP_ID/CAP_VER/NEXT_PTR`, and header length fields are structural. Incorrect decoding can desynchronize PCIe capability walking.
- Error reporting and containment fields are reliability-sensitive. Misprogramming AER/DPC/RP PIO masks or severities can hide fatal PCIe errors or trigger unnecessary containment/recovery.
- ACS, requester-ID, PASID-related RX ignore bits, MSI mapping, and VF/PF-facing PCIe controls are security-sensitive in virtualized or multi-function GPU configurations.
- Link, equalization, ESM, ASPM, L1 PM substate, credit, replay, ACK latency, and RX timeout fields are timing-sensitive. Wrong values can cause intermittent link instability or data-path hangs.
- Error-injection fields must not be used in normal production paths without strict gating because they intentionally synthesize physical-layer failures.
- Numeric masks use an `L` suffix. Normal kernel register helpers should keep operations at the expected register width and avoid signedness or promotion surprises.
- Reserved masks are exposed for some registers. Driver code should preserve reserved bits according to the hardware programming model rather than using them as writable fields.

## Unresolved Cross-Chunk References

- The start of `BIFPLR5_1_PCIE_ESM_CAP_4`, including its comment header and some shift entries, is before line 63847.
- Earlier BIFPLR5_1 PCIe/ESM capability registers and any address-block context for BIFPLR5_1 are outside this requested range.
- The remainder of `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL` and the following `BIFP0_PCIEP_ERROR_INJECT_TRANSACTION` definitions continue after line 66233.
- Later BIFP0 direct-port registers beyond the first physical-layer error-injection block are outside this chunk.
- Register offset definitions, reset values, access permissions, generated-source metadata, and hardware programming sequences are not present in this mask header segment.
- Actual AMDGPU call sites that include this file and decide when to read, write, preserve, poll, or clear these fields are in other source files and must be researched separately.


### chunk_08effb4ffa2d_0028 lines 66234-68567

# Chunk Research: chunk_08effb4ffa2d_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 66234-68567

## Scope

This chunk is a generated-style slice of the NBIO 7.0 register shift/mask header. It contains only C preprocessor constants and register-block comments. There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The visible content defines PCIe/NBIO bitfield `__SHIFT` and `_MASK` macros for BIFP0, BIFP1, and BIFP2 PCIe port register blocks. The chunk starts in the middle of `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`, contains the remainder of the BIFP0 PCIe link-control and management region, contains a complete `addressBlock: nbio_pcie0_bifp1_pciedir_p`, and then starts `addressBlock: nbio_pcie0_bifp2_pciedir_p` through the beginning of `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION`.

Within the requested line range there are 2,183 `#define` lines: 1,091 shift macros and 1,092 mask macros across 146 visible register-name prefixes. The one-extra mask count is a boundary artifact: the range begins with trailing masks from a previous register block and ends with early shifts from the next register block.

## APIs And Data Defined

The API surface is the generated macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: mask for the same field, usually with an `L` suffix.
- Register-block comments such as `//BIFP1_PCIE_LC_SPEED_CNTL` group the following field macros by hardware register.

Visible BIFP0 coverage includes:

- Tail of `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`, with physical-layer error-injection masks for loopback underflow/overflow, deskew, 8b10b disparity/decode, SKP ordered-set, invalid ordered-set identifier, and bad sync header.
- Transaction-layer error injection, NAK counters, captured LTR interrupt/status and threshold values.
- PCIe link-control and training registers: `BIFP0_PCIE_LC_CNTL`, `BIFP0_PCIE_LC_TRAINING_CNTL`, `BIFP0_PCIE_LC_LINK_WIDTH_CNTL`, `BIFP0_PCIE_LC_N_FTS_CNTL`, and `BIFP0_PCIE_LC_SPEED_CNTL`.
- Link-state debug/status fields `BIFP0_PCIE_LC_STATE0` through `BIFP0_PCIE_LC_STATE5`.
- Link management controls/status/masks, link-control extensions `LC_CNTL2` through `LC_CNTL7`, bandwidth-change, CDR, lane control, equalization coefficient controls, L1 PM substates, strap registers, BCH ECC, HPGI, HCNT descriptor, and TXCLK performance-count control.

Visible BIFP1 coverage is a full repeated PCIe directory block:

- Port and TX controls: `BIFP1_PCIEP_PORT_CNTL`, `BIFP1_PCIE_TX_CNTL`, requester ID, vendor-specific TX data, outstanding non-posted request controls, sequence/replay state, ACK latency, advertised/init TX credits, TX credit status, and FCU thresholds.
- RX and flow-control controls: port lane status, posted/non-posted/completion flow-control credit registers, `BIFP1_PCIE_ERR_CNTL`, `BIFP1_PCIE_RX_CNTL`, expected sequence number, vendor-specific RX data/status, root-complex PASID-related unsupported-request filters in `BIFP1_PCIE_RX_CNTL3`, and allocated RX credits for P/NP/CPL classes.
- Error injection and counters: physical-layer and transaction-layer error-injection fields, NAK counters, captured LTR interrupt/status and LTR threshold values.
- Link controller fields: `LC_CNTL`, training, link width, N_FTS, speed, state0-state5, management control/status/mask, CDR/lane/bandwidth controls, equalization controls, L1 PM substates, strap controls, BCH ECC, HPGI, HCNT descriptor, and TXCLK performance-count fields.

Visible BIFP2 coverage begins the next repeated PCIe directory block:

- Reserved/scratch and port/TX controls through requester ID, vendor TX data, outstanding request controls, sequence/replay/ACK latency, advertised/init TX credits, TX credit status, FCU thresholds, lane status, flow-control credits, error control, RX control, expected sequence number, vendor RX data/status, `RX_CNTL3`, allocated RX credits, full physical-layer error-injection fields, and the first seven shift fields of transaction-layer error injection.
- The chunk stops at `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION__ERROR_INJECT_TL_MALFORMED_TLP__SHIFT`; the remaining fields and all masks for this register are outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time register metadata.

The consuming flow is indirect:

1. NBIO 7.0 code includes `nbio_7_0_offset.h`, `nbio_7_0_sh_mask.h`, and related generated headers.
2. Driver code uses register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
3. The helper macros combine a register offset macro from the matching offset/SMN headers with a field mask and shift from this header.
4. Reads, writes, field extraction, and field insertion then operate on PCIe/NBIO hardware registers.

This chunk can affect runtime behavior only through the consumers that use these constants. A bad shift or mask can cause a later read-modify-write path to preserve, clear, set, or decode the wrong bits.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware reads or writes.

State affected by consumers includes:

- PCIe link training, link reset, link width negotiation, reconfiguration, dynamic lane power state, L0s/L1/L23 entry and exit behavior, ASPM/L1 PM substates, N_FTS transmission, and speed-change sequencing.
- TX/RX PCIe protocol state: requester IDs, outstanding NP requests, transmit sequence/replay state, ACK latency, posted/non-posted/completion credits, RX completion timeout policy, PASID/root-complex unsupported-request handling, TPH disable, and flow-control initialization.
- Error handling and diagnostics: AER header logging controls, ECRC/LCRC generation/drop behavior, poisoned advisory behavior, RX ignore masks, credit error/status bits, NAK counters, BCH ECC, HPGI status, link-management interrupts, and error-injection registers.
- Latency tolerance reporting: captured LTR interrupt masks/status and snoop/non-snoop threshold values.
- Performance counters: visible TXCLK performance control/count fields and overflow/upper counter fields.

Many fields are control/status or debug/test fields. Several visible masks are all-high-bit fields such as `0x80000000L`, so signedness and 32-bit width assumptions in consumers matter even though the macros use long constants.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c` includes `nbio/nbio_7_0_sh_mask.h` together with `nbio_7_0_default.h`, `nbio_7_0_offset.h`, and `nbio_7_0_smn.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c` includes this header and uses PCIe/NBIO register helpers for SOC15 devices.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h` also includes this header, making these NBIO 7.0 masks available to power-management code.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; it supplies register offset macros for the register names whose fields are defined here.
- The matching default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`; visible default macros exist for registers in this chunk, including `smnBIFP0_PCIEP_ERROR_INJECT_PHYSICAL_DEFAULT`, `smnBIFP1_PCIEP_PORT_CNTL_DEFAULT`, `smnBIFP1_PCIE_LC_SPEED_CNTL_DEFAULT`, and `smnBIFP2_PCIEP_ERROR_INJECT_TRANSACTION_DEFAULT`.
- Higher-level dependencies include SOC15 base-address metadata and AMDGPU register helper macros. This chunk supplies bitfield layout, not absolute register addresses or access ordering.
- Neighbor ASIC headers such as `nbio_7_2_0_sh_mask.h` define similar BIFP fields but are not interchangeable. For example, later NBIO variants add Gen4 speed bits and shift several `PCIE_LC_SPEED_CNTL` fields.

## Risks And Invariants

- Generated-register fidelity is the primary invariant. Any numeric change to a `__SHIFT` or `_MASK` macro can silently corrupt hardware register programming while preserving C compilation.
- Shift/mask pairs must stay aligned. Consumers commonly use token-pasting helpers that assume the macro spelling and register/field names match exactly.
- The BIFP0, BIFP1, and BIFP2 blocks are highly repetitive. Copying a field from one instance to another with the wrong prefix or wrong bit position would compile but target the wrong PCIe port semantics.
- Boundary risk: the first eight lines are masks for `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`; their corresponding early shifts and masks are before line 66234.
- Boundary risk: the final visible register, `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION`, is incomplete. Only shift fields through malformed TLP are present in this chunk; later shifts and all masks follow after line 68567.
- Several fields control destructive or disruptive hardware behavior, including link reset, speed-change initiation, lane reconfiguration, error injection, LCRC/ECRC generation, slave-buffer halt reset, and RX ignore masks. Incorrect use can cause link instability, hidden protocol errors, or misleading diagnostics.
- Status and control fields share registers in many blocks. Read-modify-write consumers must preserve unrelated bits, especially in link management, error control, RX control, and performance counter registers.
- Some visible fields are reserved-looking gaps or multi-bit enumerations rather than booleans. Validators should derive field width from masks, not infer it from naming.
- The macro namespace is global after inclusion. Including incompatible ASIC-generation headers in the same translation unit can create redefinition hazards or cause consumers to use a field layout from the wrong NBIO generation.

## Unresolved Cross-Chunk References

- The beginning of `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL` is before this chunk, including the comment header and the earlier physical-layer error-injection shifts/masks.
- The remainder of `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION` is after this chunk, including shifts for unexpected completion, completer abort, and completion timeout, plus all transaction-layer error-injection masks.
- The rest of the BIFP2 PCIe link-control/link-management block follows later in the file and is needed to compare BIFP2 fully against BIFP0/BIFP1.
- File-level license, include guard, earlier NBIO field blocks, later NBIO field blocks, and the closing `#endif` are outside the requested range.
- Absolute register addresses and base indexes require `nbio_7_0_offset.h` or `nbio_7_0_smn.h`; this chunk only defines bit positions and masks.
- Runtime sequencing, polling loops, locking, and hardware errata handling live in AMDGPU/NBIO/PM consumer code and hardware documentation, not in this macro-only slice.


### chunk_9a02ac17a7df_0029 lines 68568-70901

# Chunk Research: chunk_9a02ac17a7df_0029

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 68568-70901

## Scope

This chunk is a generated-style register field map for AMD NBIO 7.0 PCIe/BIF port register masks. It contains preprocessor constants only: 2,183 `#define` entries and 147 register/address-block comments across 2,334 lines. Every macro in the chunk follows the local `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` naming pattern; no functions, structs, enums, inline code, or include directives appear in this range.

The range begins in the middle of the `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION` register definition and ends in the middle of the `BIFP4_PCIEP_NAK_COUNTER` register definition. Those partial boundary registers require neighboring chunks for complete per-register coverage.

## APIs And Constants

The exported surface is a set of C preprocessor macros consumed by AMDGPU/NBIO code that reads, writes, or composes hardware register fields. The macros encode bit positions and bit masks for PCIe port instances:

- `BIFP2_*`: continuation of the BIFP2 PCIe port register field map, focused mostly on link-control and link-management registers.
- `BIFP3_*`: complete-looking BIFP3 address block `nbio_pcie0_bifp3_pciedir_p`, including port, TX, RX, flow-control, error, link-control, link-management, strap, hotplug, ECC, and performance counter fields.
- `BIFP4_*`: beginning of BIFP4 address block `nbio_pcie0_bifp4_pciedir_p`, covering the early port/TX/RX/error/error-injection registers through the start of `BIFP4_PCIEP_NAK_COUNTER`.

Major register families visible in this chunk:

- Error injection and counters: `*_PCIEP_ERROR_INJECT_PHYSICAL`, `*_PCIEP_ERROR_INJECT_TRANSACTION`, `*_PCIEP_NAK_COUNTER`, `*_PCIE_ERR_CNTL`.
- Link control and training: `*_PCIE_LC_CNTL`, `*_PCIE_LC_TRAINING_CNTL`, `*_PCIE_LC_LINK_WIDTH_CNTL`, `*_PCIE_LC_N_FTS_CNTL`, `*_PCIE_LC_SPEED_CNTL`, `*_PCIE_LC_CNTL2` through `*_PCIE_LC_CNTL7`.
- Link state and management: `*_PCIE_LC_STATE0` through `*_STATE5`, `*_PCIE_LINK_MANAGEMENT_STATUS`, `*_MASK`, `*_CNTL`, and `*_CNTL2`.
- PCIe power/ASPM/L1 substate controls: `*_PCIE_LC_L1_PM_SUBSTATE`, `*_PCIE_LC_L1_PM_SUBSTATE2`, plus ASPM and L1 fields in LC registers.
- TX path registers: `*_PCIE_TX_CNTL`, requester ID, sequence/replay, ACK latency, advertised/init credits, and FCU thresholds.
- RX path registers: `*_PCIE_RX_CNTL`, expected sequence, vendor-specific status, RX CNTL3, and allocated posted/non-posted/completion credits.
- Strap and platform/hotplug registers: `*_PCIEP_STRAP_LC`, `*_PCIEP_STRAP_MISC`, `*_PCIEP_HPGI_PRIVATE`, `*_PCIEP_HPGI`, `*_PCIEP_HCNT_DESCRIPTOR`.
- Miscellaneous status/control: reserved/scratch registers, port controls, lane status, BCH ECC control, TXCLK performance counter.

These constants are not callable APIs, but they are API-like compile-time names: downstream C code can use them with register access helpers, bitfield macros, or manual shift/mask operations.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time symbols only.

The implied operational flow is external: driver code selects a register address from companion NBIO register headers, then uses this header's `__SHIFT` and `_MASK` values to extract, clear, set, or test specific hardware fields. Status fields such as `LINK_SPEED_UPDATE`, `POWER_DOWN_COMMAND_COMPLETE`, `LC_SPEED_CHANGE_ATTEMPT_FAILED`, `HPGI_*_STATUS`, and NAK counters are passive readback points. Control fields such as `LC_RESET_LINK`, `LC_INITIATE_LINK_SPEED_CHANGE`, `LC_RECONFIG_NOW`, `ERR_REPORTING_DIS`, error-injection bits, and hotplug interrupt enables are written by code outside this chunk.

## State

The state modeled by this range is hardware register state for PCIe BIF ports, not in-memory driver state. Important state categories include:

- Link training state: current and previous LC states, TS count behavior, equalization progress, receiver detect/recovery, link width negotiation, speed negotiation, and retry/failure status.
- Power management state: L0s/L1/L23 behavior, ASPM controls, L1 substate overrides, LTR thresholds, port powered-down state, and power-down completion events.
- Flow-control state: posted, non-posted, and completion credits for TX advertisement/init/status and RX allocation.
- Error state and debug injection: ECRC/LCRC generation/drop controls, AER header logging controls, malformed/bad TLP/DLLP injection, physical-layer injection, RX ignore flags, and completion timeout controls.
- Hotplug and platform notification state: HPGI SMI/SCI enable/status bits, presence-detect private/status fields, hotplug descriptor slot and active flags.
- Strap/static capability state: lane reversal, compliance, negotiated lane count, OBFF/LTR support, BCH ECC enable, and port ordering.

For each field, the `__SHIFT` macro gives the least-significant bit position and the `_MASK` macro gives the raw register mask. Multi-bit fields are common, for example link width, speed, power state, credits, FTS counts, equalization coefficients, thresholds, and counters.

## Dependencies

This chunk depends on external context for meaning and use:

- Companion address headers provide the actual register offsets for the names whose field masks are defined here.
- AMDGPU/NBIO register access helpers decide whether fields are read-only, write-one-to-clear, strap-derived, or safe to write during link operation.
- PCIe hardware semantics define field behavior for link training, ASPM/L1 substates, equalization, flow control, error reporting, AER, hotplug, PASID/TPH/prefix handling, and LTR.
- Adjacent generated blocks in the same file define the same register families for other BIF ports and complete the partial boundary registers.

The BIFP2, BIFP3, and BIFP4 groups are highly repetitive. BIFP3 appears as a complete port block in this range; BIFP2 is a tail block continued from earlier lines; BIFP4 is a head block continued after this range.

## Risks

- Boundary incompleteness: `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION` lacks its first shift definitions in this chunk, and `BIFP4_PCIEP_NAK_COUNTER` lacks its mask definitions here. Any per-register analysis must merge with neighboring chunks.
- Generated macro drift: port blocks are expected to be structurally similar. A typo in a generated mask or shift, or an accidental mismatch between BIFP2/BIFP3/BIFP4 variants, would silently compile but cause wrong hardware bit manipulation.
- Mask-name ambiguity: registers such as `*_PCIE_LINK_MANAGEMENT_MASK` contain field names ending in `_MASK`, producing macro names like `...__LINK_SPEED_UPDATE_MASK_MASK`. This is intentional but easy for tooling or manual readers to misinterpret.
- Hardware side effects: many fields represent resets, forced retraining, error injection, hotplug notifications, or error-reporting suppression. Incorrect downstream writes could disrupt PCIe link operation or hide real errors.
- Access semantics are not visible here. This chunk does not identify read-only, write-one-to-clear, sticky status, strap-only, or reserved bits, so callers must rely on register documentation or established driver helpers.

## Unresolved Cross-Chunk References

- Lines before 68568 are needed to complete `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION`, specifically the earlier transaction-layer error-injection shift fields.
- Lines before 68568 likely contain the start of the BIFP2 address block and earlier BIFP2 TX/RX/error/flow-control registers; this chunk only covers the tail of BIFP2 from transaction error injection through performance counter.
- Lines after 70901 are needed to complete `BIFP4_PCIEP_NAK_COUNTER` and continue BIFP4 with LTR, link-control, link-management, strap, hotplug, ECC, and performance-counter fields.
- Companion register-offset definitions outside `nbio_7_0_sh_mask.h` are needed to map these mask/shift constants to actual MMIO/register addresses.
- Driver call sites outside this file are needed to determine which fields are actively used by Linux AMDGPU for link training, power management, error handling, and hotplug policy.


### chunk_1d8a6d7efbec_0030 lines 70902-73235

# Chunk Research: chunk_1d8a6d7efbec_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 70902-73235

## Scope

This chunk is a generated AMD NBIO 7.0 register field shift/mask header slice. It contains C preprocessor constants only: 2,182 visible `#define` directives and 148 generated comment anchors. There are no functions, structs, enums, inline helpers, executable statements, or direct runtime side effects.

The exposed API is the generated register-field naming convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same hardware register field.

These constants are consumed with the matching NBIO register offset header and AMDGPU register access helpers to pack, extract, test, or update PCIe/NBIO MMIO fields.

## Register Blocks And APIs

### BIFP4 continuation, lines 70902-71728

The range starts in the middle of the BIFP4 PCIe port block. Lines 70902-70903 are the last visible masks for `BIFP4_PCIEP_NAK_COUNTER`, whose comment and shift definitions start before this chunk.

Visible BIFP4 groups then cover:

- Captured LTR interrupt/status and threshold fields: `BIFP4_PCIEP_RX_CAPTURED_LTR_CTRL_STATUS` and `BIFP4_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`.
- Link controller policy and training fields: `BIFP4_PCIE_LC_CNTL`, `BIFP4_PCIE_LC_TRAINING_CNTL`, `BIFP4_PCIE_LC_LINK_WIDTH_CNTL`, `BIFP4_PCIE_LC_N_FTS_CNTL`, and `BIFP4_PCIE_LC_SPEED_CNTL`.
- Link state observation fields: `BIFP4_PCIE_LC_STATE0` through `BIFP4_PCIE_LC_STATE5`.
- Link management interrupt/status/control fields: `BIFP4_PCIE_LINK_MANAGEMENT_CNTL2`, `BIFP4_PCIE_LINK_MANAGEMENT_STATUS`, `BIFP4_PCIE_LINK_MANAGEMENT_MASK`, and `BIFP4_PCIE_LINK_MANAGEMENT_CNTL`.
- Additional link-controller tuning and equalization controls: `BIFP4_PCIE_LC_CNTL2` through `BIFP4_PCIE_LC_CNTL7`, `BIFP4_PCIE_LC_BW_CHANGE_CNTL`, `BIFP4_PCIE_LC_CDR_CNTL`, `BIFP4_PCIE_LC_LANE_CNTL`, `BIFP4_PCIE_LC_FORCE_COEFF`, `BIFP4_PCIE_LC_BEST_EQ_SETTINGS`, and `BIFP4_PCIE_LC_FORCE_EQ_REQ_COEFF`.
- Strap, low-power, and ordering fields: `BIFP4_PCIEP_STRAP_LC`, `BIFP4_PCIEP_STRAP_MISC`, `BIFP4_PCIE_LC_L1_PM_SUBSTATE`, `BIFP4_PCIE_LC_L1_PM_SUBSTATE2`, and `BIFP4_PCIE_LC_PORT_ORDER`.
- ECC, HPGI, descriptor, and performance counter fields: `BIFP4_PCIEP_BCH_ECC_CNTL`, `BIFP4_PCIEP_HPGI_PRIVATE`, `BIFP4_PCIEP_HPGI`, `BIFP4_PCIEP_HCNT_DESCRIPTOR`, and `BIFP4_PCIEP_PERF_CNTL_COUNT_TXCLK`.

### BIFP5 complete port block, lines 71729-72887

The comment `addressBlock: nbio_pcie0_bifp5_pciedir_p` opens a complete visible BIFP5 PCIe direction-port block. It repeats the same field model as adjacent BIFP instances but with the `BIFP5_` prefix.

Major field families include:

- Basic port storage/control: `BIFP5_PCIEP_RESERVED`, `BIFP5_PCIEP_SCRATCH`, and `BIFP5_PCIEP_PORT_CNTL`.
- Transmit path configuration: `BIFP5_PCIE_TX_CNTL`, requester ID, vendor-specific field, request-number control, sequence/replay controls, ACK latency limit, advertised/initial posted, non-posted, and completion credits, credit status, and FCU thresholds.
- Receive and flow-control state: `BIFP5_PCIE_P_PORT_LANE_STATUS`, `BIFP5_PCIE_FC_P`, `BIFP5_PCIE_FC_NP`, `BIFP5_PCIE_FC_CPL`, `BIFP5_PCIE_ERR_CNTL`, `BIFP5_PCIE_RX_CNTL`, expected sequence number, RX vendor-specific field, `BIFP5_PCIE_RX_CNTL3`, and allocated RX posted, non-posted, and completion credits.
- Error-injection and counters: `BIFP5_PCIEP_ERROR_INJECT_PHYSICAL`, `BIFP5_PCIEP_ERROR_INJECT_TRANSACTION`, `BIFP5_PCIEP_NAK_COUNTER`, captured LTR status, and captured LTR threshold values.
- Link controller, training, width, speed, low-power, equalization, link-management, strap, HPGI, BCH ECC, descriptor, and TXCLK performance-counter groups matching the BIFP4 visible families.

The BIFP5 section is the most self-contained part of this chunk: its address-block marker, early TX/RX fields, link-controller fields, and final HPGI/perf-counter fields are all visible inside the requested range.

### BIFP6 beginning, lines 72888-73235

The comment `addressBlock: nbio_pcie0_bifp6_pciedir_p` starts the BIFP6 port block. This chunk contains the front part of BIFP6 through the shift definitions for `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`.

Visible groups include:

- Basic port storage/control: `BIFP6_PCIEP_RESERVED`, `BIFP6_PCIEP_SCRATCH`, and `BIFP6_PCIEP_PORT_CNTL`.
- TX setup and flow control: `BIFP6_PCIE_TX_CNTL`, requester ID, vendor-specific field, request-number control, sequence/replay fields, ACK latency, advertised/initial posted, non-posted, and completion credits, credit status, and FCU thresholds.
- RX and error-control fields: `BIFP6_PCIE_P_PORT_LANE_STATUS`, flow-control posted/non-posted/completion registers, `BIFP6_PCIE_ERR_CNTL`, `BIFP6_PCIE_RX_CNTL`, expected sequence number, vendor-specific RX fields, `BIFP6_PCIE_RX_CNTL3`, and allocated RX credit registers.
- Physical and transaction error-injection fields, NAK counters, captured LTR control/status, and the first six captured LTR threshold shift definitions.

The BIFP6 block is incomplete in this chunk. The masks for `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` and later BIFP6 link-controller registers continue after line 73235.

## Control Flow

There is no local C control flow. This chunk influences runtime behavior indirectly through macro expansion:

1. NBIO/AMDGPU code includes `nbio_7_0_sh_mask.h` with the matching offset header.
2. Driver code or generated register-list macros select a register and field by name.
3. Existing MMIO helpers use the `__SHIFT` and `_MASK` constants to form register values or decode register reads.
4. Hardware behavior changes only when external code performs the actual MMIO read, write, or read-modify-write.

Incorrect constants here can still compile cleanly while changing the bits that external code reads or writes.

## State Represented

The state represented is PCIe/NBIO hardware state, not software-owned memory state. Important state categories are:

- Link training and policy state: L0/L1/L23 behavior, reset, wake, FTS, speed change, lane width, compliance, hot reset, de-emphasis, equalization, and link disable/idle controls.
- Link observation state: LC state registers, link-management status/mask/control fields, bandwidth-change signaling, and lane/port status fields.
- Flow-control and transaction state: TX advertised/init credits, TX credit status, RX allocated credits, posted/non-posted/completion flow-control fields, sequence/replay counters, ACK latency, and request-number control.
- Error handling and diagnostics: PCIe error control, RX ignore/error bits, physical-layer and transaction-layer error injection, NAK counters, BCH ECC fields, and HPGI/private HPGI fields.
- Power-management and latency tolerance: LTR captured status/thresholds, L1 PM substate fields, ASPM/PMI related fields, strap-derived link controls, and low-power entry/exit delay fields.
- Performance and metadata: TXCLK performance counter fields, HCNT descriptor fields, port order, scratch, reserved, and vendor-specific fields.

The macros do not encode access type. A field may be read-only, write-one-to-clear, sticky, strap-derived, debug-only, or sequencing-sensitive according to hardware documentation outside this header.

## Dependencies

- The surrounding include guard, license, and earlier register groups are outside this chunk in the same generated header.
- Register addresses are supplied by the matching NBIO 7.0 offset header; this file only supplies field shifts and masks.
- Visible repository include sites for `nbio_7_0_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- Runtime use depends on AMDGPU/NBIO register access helpers and on token-pasting/register-list conventions that expect exact generated names.
- The BIFP4, BIFP5, and BIFP6 blocks are generated instance variants of the same PCIe direction-port register schema. Cross-instance comparison is useful for validation, but each prefix maps to a distinct hardware port instance.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can target the wrong bitfield while leaving all C syntax and macro references valid.
- Several masks use high bits, including `0x80000000L` and wide multi-bit masks. Consumers should preserve existing unsigned register-width idioms and avoid signedness-sensitive transformations.
- Error-injection fields are intentionally dangerous if written by mistake; they can force physical-layer or transaction-layer PCIe errors.
- Link reset, training, speed, width, ASPM/PMI, L1 substate, and strap-control fields are sequencing-sensitive. Writing them outside the expected NBIO/PCIe flow can break link training or power management.
- Status, mask, and control names are similar across link-management registers. Automated tooling must not infer access semantics solely from suffixes such as `STATUS`, `MASK`, or `CNTL`.
- BIFP instances are repetitive but not interchangeable. A token-paste or copy/paste bug changing `BIFP5_` to `BIFP6_` can route a valid field update to a different port.
- The requested line range splits register definitions at both ends, so chunk-local validators must tolerate partial register groups.

## Unresolved Cross-Chunk References

- The `BIFP4_PCIEP_NAK_COUNTER` comment and its shift definitions are immediately before line 70902; this chunk starts with only its two mask definitions.
- Earlier BIFP4 TX/RX/error-injection groups and the `addressBlock` marker for the BIFP4 instance are outside this chunk.
- `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` is incomplete: line 73235 ends after the six shift definitions, while its six mask definitions continue after this chunk.
- The BIFP6 link-controller, strap, L1 substate, HPGI, descriptor, and performance-counter groups are expected to continue after line 73235 by analogy with BIFP4 and BIFP5 but are not visible here.
- Register offsets, base address mapping, register access helpers, access-type rules, reset defaults, and hardware sequencing requirements are all external to this generated shift/mask slice.


### chunk_7a3a3749cd74_0031 lines 73236-75649

# Chunk Research: chunk_7a3a3749cd74_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 73236-75649

## Scope And Role

This chunk is a generated AMDGPU NBIO 7.0 register field mask header slice. It contains only C preprocessor definitions and comment markers for hardware register bitfields. There are no functions, structs, variables, branches, loops, or runtime statements in this range.

The visible API is a macro namespace used by AMD GPU PCIe/NBIO code when composing, clearing, or decoding register fields. The chunk contains 2,169 `#define` entries: 1,082 `__SHIFT` constants and 1,087 `_MASK` constants. The mismatch is intentional for this slice because the first six lines are the mask tail of `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`, and the final line is only the shift half of `NB_PCIE0SHADOW0_IO_BASE_LIMIT_HI`.

The range starts in the middle of the preceding LTR threshold register's masks, then covers a large BIFP6 PCIe link-control/status block, the `nbio_pcie0_pciedir` address block, software reset/clock/power/LNC/SMU-related fields, a northbridge config-space shadow block, an IOMMU shadow block, and the beginning of the PCIE0 shadow config block.

## APIs And Data Defined

The exported constants follow the generated AMD register convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a field.
- `REGISTER__FIELD_MASK` gives the bit mask to isolate or update the field.
- Comment markers such as `//BIFP6_PCIE_LC_CNTL` or `// addressBlock: nbio_pcie0_pciedir` identify the register or generated address block whose fields follow.

Major macro families visible in this chunk include:

- `BIFP6_PCIE_LC_*` link-control definitions: `LC_CNTL`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_N_FTS_CNTL`, `LC_SPEED_CNTL`, `LC_STATE0` through `LC_STATE5`, `LC_CNTL2` through `LC_CNTL7`, link bandwidth change, CDR, lane control, equalization coefficient forcing, best equalization settings, link management status/mask/control, strap fields, L1 PM substates, port order, BCH ECC, HPGI, host counter descriptor, and TX clock performance count control.
- `PCIE_*` definitions under `nbio_pcie0_pciedir`: scratch/reserved words, RX NAK counters, PCIe control and configuration controls, TX tracking address/control, bandwidth-by-unit ID, CNTL2/RX_CNTL2, TX F0 and SWUS attributes, CI/bus controls, LC state/status registers, write-protect control, last TLP capture words, I2C access, config and low-power controls, packet-buffer/decoder/misc status, RX advertisement, sideband controls, CLKREQ mapping, SDP slave attribute controls, performance event selectors and counters, PRBS controls/status/pattern/counters, and 16 per-lane PRBS error counters.
- `SWRST_*` definitions: command status, general control, command words, root/software-reset control words 0 through 6, and endpoint command/control fields.
- Clock, power, SMU, and link counter definitions: `CPM_CONTROL`, SMN aperture IDs, RSMU master/slave/power-gating/timer controls, `LNCNT_*` counters and weights, SMU/HP status and interrupt signaling, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, and fenced SMU PCIe registers.
- `NB_NBCFG1_*` config definitions under `nbio_iohub_nb_nbcfg_nb_cfgdec`: vendor/device IDs, command/status, class/revision/header/cache/latency, adapter IDs, PCI control and arbitration, SMN index/data windows 0 through 6 with extension registers, scratch registers, DRAM slot base/top-of-DRAM fields, index/data mutexes, and NB performance counter control.
- IOMMU shadow definitions under `nbio_iohub_nb_iommushadow_iommushadow_cfgdecp`: IOMMU MMIO enable and IOMMU capability base low/high address fields.
- Beginning of `NB_PCIE0SHADOW0_*` definitions under `nbio_iohub_nb_PCIE0shadow0_pcieshadow_cfgdecp`: command enables, secondary/subordinate bus numbers, IO base/limit, memory base/limit, prefetchable memory base/limit, upper prefetch base/limit, and the first shift for high IO base/limit.

## Control Flow

There is no direct control flow. The preprocessor constants become inputs to runtime control flow elsewhere in the driver.

The implied external flow is typical register read/modify/write sequencing: downstream AMDGPU code includes this header and a companion address header, reads a 32-bit or 16-bit register, clears a `_MASK`, shifts a value by the matching `__SHIFT`, writes the result, or polls status masks. Link-training, reset, PRBS, PM, IOMMU, and config-space fields in this chunk all require external ordering and timeout logic that is not represented here.

The chunk itself is structurally ordered by generated register blocks. It proceeds from BIFP6 link control into PCIe direct registers, then software reset and NBIO sideband/control blocks, then NB config-space shadows, IOMMU shadows, and PCIE0 bridge shadow registers.

## State And Data Effects

This chunk mutates no software state by itself. It describes hardware state encoded in NBIO/PCIe registers:

- PCIe link training and power-management state: L0s/L1/L23 behavior, link reset, PM acknowledgements, L1 immediate acknowledge, ASPM/PMI controls, target link speed overrides, hardware/software speed-change gating, link-width renegotiation, upconfigure support, FTS counts, CDR controls, lane enable/reversal, equalization request/coefficients, L1 PM substates, and link-management interrupts or masks.
- PCIe transaction and fabric state: NAK counters, config-control behavior, TX tracking address/status, bandwidth accounting by unit ID, CI and bus controls, last TLP capture registers, RX advertisement, sideband port mappings, SDP attributes, and write-protect state.
- Performance and PRBS state: multiple clock-domain performance selector/counter pairs, event port selectors, PRBS clear/status/free-run/misc/user-pattern fields, bit counters, and per-lane PRBS error counters.
- Reset and clock/power state: software reset command/status fields, reset delay and target fields for root/endpoint controls, clock power management, RSMU power gating, BIOS timer controls, and SMU/HP command or interrupt status propagation.
- NB config and SMN aperture state: PCI configuration identity/class/command/status fields, adapter/subsystem IDs, PCI control and arbitration bits, DRAM aperture fields, SMN index/data indirect access windows, scratch registers, mutex unlock bits, and NB performance counter control/reset/shadow timing.
- IOMMU and PCIE0 shadow config state: IOMMU enable/base-address fields and bridge-like PCIe shadow command, bus-number, IO/memory, and prefetchable window fields.

Masks range from narrow single-bit flags to full `0xFFFFFFFFL` data/address fields. Several bridge/config fields use 16-bit-style masks, while many PCIe and NBIO control fields use full 32-bit masks.

## Dependencies

This header slice depends on surrounding generated AMD ASIC register files for complete use:

- Companion NBIO 7.0 offset/address headers provide register addresses or indices. This `_sh_mask` file only defines field shifts and masks.
- Downstream AMDGPU register helpers perform the actual read, modify, write, polling, and indirect SMN/config access operations.
- Other chunks of `nbio_7_0_sh_mask.h` provide adjacent definitions that are cut by this line range, including the start of `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` before line 73236 and the remainder of `NB_PCIE0SHADOW0_IO_BASE_LIMIT_HI` after line 75649.
- Runtime behavior depends on hardware concepts not documented in this header: PCIe LTSSM/link training, ASPM and L1 substates, PRBS test modes, software reset sequencing, SMN indirect windows and mutexes, NB config-space shadows, IOMMU capability base programming, and SMU/RSMU coordination.

No local includes, typedefs, helper functions, or conditional compilation blocks appear in this requested line range.

## Risks And Invariants

- These macros are hardware contract data. A wrong shift, mask, suffix, or register prefix can compile cleanly while causing silent hardware misprogramming.
- Shift and mask pairs must remain synchronized. Most complete field definitions in this chunk use one `__SHIFT` and one `_MASK`; tooling should flag the deliberate boundary exceptions rather than treating them as local corruption.
- The chunk begins with only masks for `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`, so a consumer looking only at this chunk cannot see the matching shifts for LTR snoop/nonsnoop value, scale, and required bits.
- The chunk ends after `NB_PCIE0SHADOW0_IO_BASE_LIMIT_HI__IO_BASE_31_16__SHIFT`; the matching mask and likely IO limit high field are outside the range.
- Reset, link training, speed change, ASPM, L1 substate, equalization, PRBS, and IOMMU fields have hardware ordering requirements that are not encoded by the constants. Callers need external sequencing, waits, and access-mode knowledge.
- Many fields are status, interrupt, mask, clear, or write-one-to-clear candidates by name, but the header does not specify read-only/sticky/self-clearing semantics.
- Multiple similarly named blocks exist with different prefixes: `BIFP6_PCIE_*`, generic `PCIE_*`, `NB_NBCFG1_*`, and `NB_PCIE0SHADOW0_*`. Copying a field name between namespaces can accidentally target a different register block.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be treated as unsigned register bit patterns by consumers; storing them in signed or narrow integer types can produce truncation or sign-related bugs.
- SMN index/data and mutex definitions imply shared indirect register windows. Correct locking/ownership policy is outside this header and must be handled by runtime code.

## Unresolved Cross-Chunk References

- The register marker and `__SHIFT` definitions for `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` are immediately before this chunk.
- Later lines are needed to complete `NB_PCIE0SHADOW0_IO_BASE_LIMIT_HI` and likely continue the PCIE0 shadow bridge configuration window.
- Address macros for all registers in this range are absent here and must be resolved in the matching NBIO 7.0 address/offset header.
- Access modes, reset values, sticky-bit behavior, and reserved-bit write requirements are not visible in this mask-only generated slice.
- Runtime code that uses these macros, including register helper calls, polling loops, reset orchestration, link-training policy, IOMMU setup, and SMN mutex handling, lives outside this chunk.


### chunk_5001b891e571_0032 lines 75650-78302

# Chunk Research: chunk_5001b891e571_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 75650-78302

## Scope

This chunk is a middle slice of the generated NBIO 7.0 register shift/mask header. It is data-only C preprocessor content: the range defines `*_SHIFT` and `*_MASK` constants for NBIO/IOHC PCIe shadow configuration, miscellaneous northbridge/IOHC controls, trap machinery, SB bridge configuration, and the beginning of SION QoS/credit scheduling registers.

The requested range starts inside the `NB_PCIE0SHADOW0` bridge-window definitions and ends inside the `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Lower` group, so it is not a standalone logical block. It contains 2,079 visible `#define` lines: 1,039 shift definitions and 1,156 mask definitions. The count differs because some shifted fields are partly outside the requested range and because register names that include `MASK` also define field-mask macros.

## APIs And Data Defined

- The public API surface is generated macro constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The macros describe bit positions and masks only; register offsets live in the matching NBIO 7.0 offset header.
- `NB_PCIE0SHADOW0` continues from a previous chunk with bridge I/O base/limit, memory base/limit, prefetchable memory, IRQ bridge control, port 80 decode, PMI power state, slot power limit, CRS software visibility, and ARI forwarding fields.
- Complete repeated PCIe-shadow bridge groups are visible for `NB_PCIE0SHADOW1` through `NB_PCIE0SHADOW6` and `NB_NBIF1SHADOW0` through `NB_NBIF1SHADOW1`. Each instance has the same bridge command, bus-number, I/O, memory, prefetchable, interrupt/VGA/ISA, power, slot, CRS, and ARI field layout.
- `FASTREG_APERTURE` defines lower aperture address/control fields before the main miscellaneous block starts.
- The `nbio_iohub_nb_misc_misc_cfgdec` block defines NB/IOHC control fields: hardware-init write lock, spare registers, revision ID, reference clock mode, PCIe CRS delay/limit counts, P2P reset behavior, IOMMU disable, bus number controls, AER compliance, MMIO base/limit, TOM2/TOM3 DRAM windows, SB location, LCLK clock-gating soft overrides, performance event selection and counters, programmable device remap for PBr0-PBr8, software NMI/SMI/SCI/GIC status, interrupt EOI, sync flood controls, pin/intr controls, dropped DMA status, and CAM target/data registers.
- DMA dropped-log registers for posted and non-posted traffic expose 32 independent one-bit fields per lower/upper register.
- PCIe VDM and stall-control registers define VDM enable/port/ID routing fields and per-crossbar-port stall controls.
- Base address registers define low/high split fields for PSP, SMU, IOAPIC, FASTREG, FASTREGCNTL, and SMMU address windows.
- Trap request/response definitions cover live request status, address, command, attributes, data strobes, 16 request data words, response trigger/status, 16 response data words, and 16 programmable trap comparators (`TRAP0` through `TRAP15`) with enable, SMU interrupt, cross-trigger, address, command, and mask fields.
- Decode override and bypass controls define per-client request decode, response decode, response pass-posted-write, userbit bypass, and SMN master status fields.
- `SB_*` bridge definitions mirror the PCIe shadow bridge layout for command, bus numbering, I/O/memory/preferable windows, IRQ bridge control, PMI power state, slot capability, CRS visibility, and ARI forwarding.
- QoS definitions include `IOHC_QOS_CONTROL` virtual-channel priorities, `USB_QoS_CNTL` unit ID priorities/enables, and SION scheduling tables for clients 0 through 4. The SION entries are mostly full-width 32-bit lower/upper masks for request, read-response, write-response burst targets, timeslots, and credit-pool allocations.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants consumed by NBIO register access code.

Typical consuming flow is:

1. NBIO/IOHC code includes `nbio_7_0_sh_mask.h` with the matching `nbio_7_0_offset.h`.
2. Register helper macros paste a register and field name into `REG__FIELD_MASK` and `REG__FIELD__SHIFT`.
3. Callers read, write, or update a hardware register using the offset macro plus these field masks/shifts.
4. Hardware state changes according to the targeted field: PCI bridge decode windows, IOMMU and bus configuration, clocks, interrupts, trap filters, address windows, or QoS scheduling.

Bad values in this chunk do not alter C control flow directly, but they can make later register update helpers preserve, clear, or set the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable C state and performs no reads or writes.
- Its constants are compile-time metadata for hardware register fields.
- Consumers can affect PCIe bridge command state (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`), bridge window programming, VGA/ISA decode, CRS visibility, ARI forwarding, IOMMU disable, P2P behavior, DRAM/MMIO aperture limits, clock-gating overrides, interrupt signaling/EOI, sync flood status, CAM programming, DMA dropped-log status, and trap request/response state.
- The trap definitions describe both observation state (`TRAP_STATUS`, `TRAP_REQUEST*`, `TRAP_RESPONSE*`) and programmable comparator state (`TRAP0`-`TRAP15` controls, addresses, commands, and masks).
- The SION QoS fields are modeled as full 32-bit lower/upper words. Consumers likely treat these as packed scheduler bitmaps or credit quantities rather than named subfields.

## Dependencies

- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; without that file these masks cannot identify absolute registers.
- Consumers normally depend on AMDGPU/NBIO register helper macros that combine an offset with `*_MASK` and `*_SHIFT` constants for masked read-modify-write operations.
- The generated macro naming convention is itself a dependency: call sites use token pasting and expect exact register/field spelling.
- Neighbor chunks in this same header provide the start of `NB_PCIE0SHADOW0`, the continuation of SION client 4 and later clients, and the closing header structure.
- Hardware semantics come from the NBIO 7.0 register specification or generator input, not from executable code in this header.

## Risks And Invariants

- The primary invariant is exact bitfield fidelity. A wrong mask or shift can silently program a different hardware bit while still compiling cleanly.
- Shift/mask pairs must stay consistent: each `FIELD__SHIFT` should match the bit position implied by `FIELD_MASK`.
- Repeated shadow bridge blocks are intentionally near-identical across instances. Copy/paste or generator errors that substitute the wrong instance prefix would compile but target the wrong symbolic register.
- The chunk starts and ends mid-block. Local completeness checks will see partial groups for `NB_PCIE0SHADOW0` and `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Lower`; that is a chunking artifact, not necessarily a source defect.
- Some masks are 16-bit-style bridge masks such as `0x0001L`, while many IOHC tables use full `0xFFFFFFFFL` masks. Width-preserving suffixes and leading zeros matter for generated consistency and readability.
- Status fields with names like `RW1C`, dropped DMA logs, EOI bits, and trap response triggers may have write-one-to-clear or write-trigger behavior in hardware. Generic read-modify-write code must know those semantics outside this header.
- The SION full-word lower/upper fields are opaque in this chunk; changing them as ordinary scalar values risks corrupting packed scheduler or credit encodings.

## Unresolved Cross-Chunk References

- The beginning of `NB_PCIE0SHADOW0_COMMAND`, bus-number, I/O, memory, and prefetchable definitions is before line 75650.
- The remainder of `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Lower`, `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Upper`, client 4 credit allocations, and later SION clients continue after line 78302.
- Absolute register addresses and address-block boundaries require `nbio_7_0_offset.h`.
- The actual NBIO programming paths, register access helpers, and any trap/QoS configuration logic are outside this generated header.
- The generator or register database that proves these masks and shifts is not visible in this chunk.


### chunk_5d880b679bdc_0033 lines 78303-80629

# Chunk Research: chunk_5d880b679bdc_0033

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 78303-80629

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header slice. It defines preprocessor constants only; there are no C functions, structs, enums, static data objects, or executable statements. The constants expose bit positions (`__SHIFT`) and bit masks (`_MASK`) for hardware registers in the NBIO RAS and PSP RAS configuration areas, plus the tail of an earlier IOHC SION client4 credit section.

The chunk contains 2180 `#define` macros. It begins with `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Upper` and related client4 credit allocation registers before the visible `nbio_iohub_nb_rascfg_ras_cfgdec` address block starts at line 78335. It ends inside `PSP_EGRESS_POISON_STATUS_HI`; bits 0-27 shifts are present in this chunk, while the remaining shifts and all masks for that register continue after line 80629.

## APIs and Register Surfaces

The exported API is the macro naming contract used by register access code:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the mask as a long integer literal, usually `0x...L`.
- Full-width 32-bit fields use shift `0x0` and mask `0xFFFFFFFFL`.
- Single-bit status fields use one shift and one one-hot mask.
- Repeated per-bit status registers enumerate bits as `_0` through `_31` or `Id0` through `Id31`.

Visible register groups:

- IOHC SION client4 tail: `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Upper`, request/data/read-response/write-response pool credit allocation lower/upper registers, and `IOHC_SION_LiveLock_WatchDog_Threshold`. These are all single-field register macros except the watchdog threshold, whose visible mask is `0x000000FFL`.
- `nbio_iohub_nb_rascfg_ras_cfgdec`: the main NBIO RAS configuration/status block. It includes parity controls, parity severity controls, global RAS status, parity error status/counters, miscellaneous RAS controls, scratch registers, event action controls for parity and PCIe/NBIF ports, sync flood/NMI status, poison controls/status/masks/severity, and APML controls/status/trigger fields.
- `nbio_iohub_nb_psprascfg_pspras_cfgdec`: the start of the PSP RAS configuration/status block. This chunk includes `PSP_SYNCFLOOD_STATUS`, `PSP_INTERNAL_POISON_STATUS`, `PSP_EGRESS_POISON_STATUS_LO`, and the beginning of `PSP_EGRESS_POISON_STATUS_HI`.

Important field layouts:

- `PARITY_CONTROL_0` splits two 16-bit thresholds: corrected parity at bits 15:0 and uncorrectable poison/UCP threshold at bits 31:16.
- `PARITY_CONTROL_1` configures parity error injection: group select, group type select, ID select, command, trigger, and inject-allow fields.
- `PARITY_SEVERITY_CONTROL_{UNCORR,CORR,UCP}_0` encodes severity for groups 0-4 as adjacent 2-bit fields.
- `RAS_GLOBAL_STATUS_LO` reports global parity/event sources such as corrected/nonfatal/fatal/SERR parity, hotplug wake/NMI/SCI/SMI, software SMI/SCI/NMI, APML NMI, APML sync flood, pin sync-flood NMI, and private APML sync flood.
- `RAS_GLOBAL_STATUS_HI` maps aggregate per-port errors for `PCIE0PortA` through `PCIE0PortG` and `NBIF1PortA/B`.
- `PARITY_ERROR_STATUS_{UNCORR,CORR,UCP}_GRP0` through `_GRP4` expose 32 individual detected-ID bits per group.
- `PARITY_COUNTER_{CORR,UCP}_GRP0` through `_GRP4` expose count and overflow fields for each group.
- Repeated `*_ACTION_CONTROL` registers use the same four-field action schema: `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`. The targets include generic parity classes, PCIe0 ports A-G, and NBIF1 ports A-B, with SERR/internal fatal/internal nonfatal/internal corrected/external fatal/external nonfatal/external corrected/parity variants.
- `SYNCFLOOD_STATUS` and `PSP_SYNCFLOOD_STATUS` identify sync flood sources from RAS control, APML, pin, private source, and IOHC ports 8-31.
- `POISON_ACTION_CONTROL` defines action controls for internal poison, egress poison low segment, and egress poison high segment.
- `INTERNAL_POISON_STATUS` and `PSP_INTERNAL_POISON_STATUS` expose bits 0-7. `INTERNAL_POISON_MASK` masks those 8 bits.
- `EGRESS_POISON_STATUS_LO/HI` and `PSP_EGRESS_POISON_STATUS_LO/HI` expose per-bit poison status fields; the normal NBIO pair is complete here, but the PSP high register is split by the chunk boundary.
- `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER` cover APML error reporting, NMI/sync-flood enable, output disable, and NMI trigger.

## Control Flow

There is no runtime control flow in this chunk. Compile-time consumers include this header and compose register reads/writes using the shift and mask constants. Any actual sequencing, locking, polling, write-one-to-clear behavior, or error-handling policy lives in driver code or hardware documentation outside this chunk.

The logical hardware flow implied by the macro families is:

1. Configure thresholds, severity, masks, and action controls.
2. Hardware records parity, poison, sync-flood, APML, NMI, PCIe, and NBIF status bits.
3. Driver code can decode status registers by applying the masks and shifts.
4. Action-control fields determine whether an error can generate APML reporting, interrupts, link disable, or sync flood.

## State

The state represented here is hardware register state, not in-memory software state. State categories include:

- Configuration: parity thresholds, parity error injection controls, severity controls, miscellaneous RAS output/interrupt enables, poison masks, poison severity maps, APML enables, and action controls.
- Status: global RAS low/high status, parity error detected bits, sync flood sources, NMI source, poison status bits, APML status bits, and PSP-specific poison/sync-flood status.
- Counters: corrected and UCP parity counters with overflow bits for groups 0-4.
- Scratch: `RAS_SCRATCH_0` and `RAS_SCRATCH_1` are full-width 32-bit scratch fields.

Because this is a raw generated mask header, it does not define access width, volatility, reset values, read side effects, or clear semantics.

## Dependencies

This chunk depends on surrounding generated register headers for the corresponding register offsets and address-space selection. The sibling `_sh_mask.h` file supplies only field layout constants; actual register addresses are normally found in matching offset headers in the same AMD ASIC register include area.

The visible address-block comments establish two hardware namespaces:

- `nbio_iohub_nb_rascfg_ras_cfgdec`
- `nbio_iohub_nb_psprascfg_pspras_cfgdec`

The initial IOHC SION client4 macros are part of an address block that starts before this chunk, so their containing block is not visible here.

Representative searches for selected macros in the AMD DRM tree showed these names primarily as generated header definitions and sibling ASIC-version variants, not as direct C call sites in this inspected output. Consumers may use token-pasting access helpers, generated tables, or version-specific aliases that are not obvious from plain literal macro-name search.

## Risks

- Boundary risk: `PSP_EGRESS_POISON_STATUS_HI` is incomplete in this chunk. Any per-chunk parser or report merger must combine this with the next chunk to see bits 28-31 and the masks for bits 0-31.
- Boundary risk: the first IOHC SION client4 macros lack their address-block comment in this slice, so attributing them requires the previous chunk.
- Generated-header risk: hand edits to these constants would be high risk because mismatched shifts/masks would silently corrupt hardware register programming.
- Width/sign risk: masks use long integer suffixes such as `0x80000000L`. Consumer code should use unsigned-width-safe operations when shifting or comparing high bits.
- Semantic risk: masks identify bit positions but not behavior. Status bits may be sticky, write-one-to-clear, read-clear, or level-sensitive depending on hardware semantics outside this header.
- Repetition risk: many register families differ only by port, severity class, or group number. Copy/paste or automated transformation errors are easy to miss unless validated against source register specifications.
- Hardware-action risk: fields controlling sync flood, interrupt generation, APML error output, and link disable affect platform error handling. Incorrect programming can suppress fatal reporting or trigger disruptive actions.

## Unresolved Cross-Chunk References

- The IOHC SION address block and preceding client4 schedule/burst/time-slot registers start before line 78303.
- `PSP_EGRESS_POISON_STATUS_HI` continues after line 80629 with remaining shift definitions and masks.
- PSP parity controls begin after this range; line 80667 in nearby context starts `PSP_PARITY_CONTROL_0`, but it is outside this chunk.
- Register offset definitions, reset values, access permissions, and field meanings beyond names are outside this `_sh_mask.h` slice.
- Runtime use sites for these macros require cross-referencing NBIO 7.0 driver code, generated offset headers, and any macro-token-pasting register access helpers.


### chunk_80d7c8e4cf00_0034 lines 80630-83051

# Chunk Research: chunk_80d7c8e4cf00_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 80630-83051

## Scope

This chunk is a generated-style AMD NBIO 7.0 register bitfield header fragment. It exports preprocessor constants only: `*_SHIFT` values identify bit positions and `*_MASK` values identify the corresponding field masks. There are no functions, structs, enums, storage definitions, or executable control flow in this range.

The first line continues a register that began before this chunk: `PSP_EGRESS_POISON_STATUS_HI` masks for status bits 28-31 are visible at lines 80630-80665, while the start of the same register is outside the line range.

## APIs And Exports

The exported interface is the macro namespace consumed by AMDGPU/NBIO register access code. Callers are expected to combine these masks and shifts with MMIO/SMN register reads and writes defined elsewhere, typically using the matching address-offset header for the same ASIC block.

Major macro groups in this chunk:

- `PSP_*`: PSP poison, parity control/status, parity error status groups, threshold counters, and parity action controls.
- `NB_PCIE0DEVINDCFG*`, `NB_NBIF1DEVINDCFG*`, `NB_INTSBDEVINDCFG0`: IOHC bridge control/status, steering, and scratch fields for repeated device-indirect configuration blocks.
- `NB_PCIEDUMMY*`: PCI dummy device/vendor, status/command, class/revision, and header-type field definitions.
- `IOMMU_SMN_*`, `IOAPIC_MIO_*`, `NB_*RCBDG_INDCFG*`: index/data apertures for indirect SMN, IOAPIC, and root-complex bridge register access.
- `IOMMU_L2_1_*`: IOMMU L2 PCI/config capability fields, MSI fields, MMIO capability/write fields, stall controls, and SMMU ID registers.
- `L2_*` and `PPR_CONTROL`: IOMMU L2 indexed control/status fields for translation-walker, command processor, credits, error rules, clock/memory power gating, page size, and performance counters.

## Register Areas

`PSP` parity and poison fields dominate lines 80630-81716. The parity model is split into uncorrected (`UNCORR`), uncorrected-poison or UCP (`UCP`), and corrected (`CORR`) error-status groups 0-4. Each status group exposes bit-per-ID fields named `ParityErrDetected_Id0` through `ParityErrDetected_Id31`, with corresponding masks from `0x00000001L` through `0x80000000L`. Counter registers for UCP and corrected parity expose `ThresholdCounter` in bits 0-15 and `ResetEn` at bit 31. Four action-control registers expose `APML_ERR_En` for SERR, fatal, non-fatal, and corrected parity paths.

The device-indirect bridge blocks begin at line 81719 and repeat a common layout through line 82198. Each `*_IOHC_Bridge_CNTL` register defines disable and policy bits such as `BridgeDis`, `BusMasterDis`, `CfgDis`, `P2pDis`, `VDMDis`, `MaskUR_Enable`, posted-write/no-snoop controls, `IDOMode`, external-device CRS controls, `APIC_Enable`, and `APIC_Range`. Each instance also defines `MaskUR_Status`, `ForceSteering` plus an 8-bit `SteeringValue`, and two full-width scratch registers. Visible instances cover PCIE0 device-indirect config 0-6, NBIF1 device-indirect config 0-1, and INTSB device-indirect config 0.

PCI dummy config blocks at lines 82199-82250 define basic PCI configuration fields for two dummy endpoints: device/vendor IDs, command/status, revision and class code, header type, and writable header-type fields.

Indirect aperture blocks at lines 82251-82355 expose full-width index/data pairs. These include IOMMU SMN index/data 0-1, IOAPIC MIO index/data, PCIE0 root-complex bridge indirect config 0-6, and NBIF1 root-complex bridge indirect config 0-1. The macros only define the 32-bit payload fields; ordering and side effects of index-before-data accesses are handled by code outside this header.

IOMMU L2 config fields start at line 82356. The chunk defines PCI-style IOMMU identity and command/status fields, capability headers, base/range/misc capability fields, MSI capability/address/data/mapping fields, writable override registers ending in `_W`, DSFX/DSSX/DSCX dummy/control fields, DVM poison control, DMA/request stall controls, and SMMU ID registers. These fields describe reported IOMMU and SMMU capabilities such as translation support, MSI vectors, guest/physical/virtual address widths, feature flags, and architecture/implementation IDs.

The IOMMU L2 indexed register block begins at line 82798 and continues through the end of this chunk. It defines L2 status and sideband location fields, L2 controls, page-directory-cache controls, translation-walker controls, command-processor controls, guest-address masking, debug address fields, credit controls, error-rule disable registers, clock and memory power-gating controls, PPR interrupt coalescing fields, page-size controls, and performance counter event/count fields. The final visible line starts `L2_L2B_DVM_CTRL_0__DVM_INTGFX_REQID__SHIFT`; the rest of that register is in the next chunk.

## Control Flow

There is no runtime control flow. Compile-time behavior is limited to macro substitution by the C preprocessor. The implicit usage flow for consumers is:

1. Include this sh/mask header plus a companion offset/address header.
2. Read a hardware register via the ASIC register access layer.
3. Extract fields using `value & FIELD_MASK`, usually shifted by `FIELD__SHIFT`.
4. Compose writes by clearing `FIELD_MASK` and ORing shifted field values.

Indirect-register groups imply a hardware access sequence, but that sequence is not implemented here. Index/data pairs such as `IOMMU_SMN_INDEX_0` and `IOMMU_SMN_DATA_0` or `NB_PCIE0RCBDG_INDCFG*_RC_SMN_INDEX/DATA` require external code to write an index before reading/writing data.

## State

This header owns no mutable software state. The named fields correspond to hardware state in PSP, NBIO bridge, PCI dummy, IOAPIC, IOMMU L2, and IOMMU L2 indexed registers. State classes visible in this chunk include:

- Error state: PSP poison/parity status bits, IOMMU PCI status bits, DVM poison control, and L2 error-rule disable fields.
- Configuration state: bridge disable/policy fields, IOMMU command/capability/base/range fields, MSI/mapping fields, SMMU feature fields, and L2 control fields.
- Counters and thresholds: PSP parity threshold counters, L2 credit fields, PPR interrupt delays, L2 performance counter event selectors and count registers.
- Debug/test state: bridge scratch registers, PCI dummy fields, IOMMU dummy registers, L2 translation-walker debug fields, and BIST/header fields.
- Power/performance state: L2 clock gating, memory power-gating thresholds, page size, prefetch, cache, and credit controls.

## Dependencies

The chunk depends on the surrounding generated register-header convention: comments name register blocks, macro names encode register and field names, and numeric masks are hexadecimal constants with `L` suffixes. It is useful only with external definitions for actual register addresses and access helpers.

Likely consumers are AMDGPU NBIO, PSP, PCIe, and IOMMU code paths under the Linux DRM AMD driver tree. They depend on exact macro spelling and bit placement. No standard-library or kernel API is referenced directly in this chunk.

## Risks

The main risk is silent hardware misprogramming if any mask or shift diverges from the ASIC register specification. Because the macros are untyped constants, the compiler cannot validate field width, reserved-bit handling, read-only/write-only policy, or whether a field belongs to the selected register instance.

Repeated layouts create copy/paste or generation risks. Device-indirect bridge blocks are nearly identical across PCIE0, NBIF1, and INTSB instances, so an incorrect prefix or one wrong bit mask could compile cleanly but target the wrong hardware behavior. The parity group macros similarly repeat 32 IDs across several status classes.

Reserved-field macros are present for many IOMMU and L2 registers. Callers that write whole registers without preserving reserved bits may violate hardware requirements; this chunk does not encode access permissions or reset values.

Indirect apertures expose full-width index/data fields without ordering semantics. Consumers must know whether reads/writes require locking, posted-write flushing, polling, or index/data serialization; none of that is documented in this fragment.

The chunk starts and ends in the middle of logical register groups. `PSP_EGRESS_POISON_STATUS_HI` begins before line 80630, and `L2_L2B_DVM_CTRL_0` continues after line 83051, so any per-register validation must include adjacent chunks.

## Unresolved Cross-Chunk References

- Earlier chunks contain the beginning of `PSP_EGRESS_POISON_STATUS_HI` and likely related PSP poison status/control definitions needed to understand the full poison reporting model.
- Earlier chunks likely define address offsets for the same PSP parity, NBIO bridge, PCI dummy, IOMMU, and L2 registers, or the companion offset header does. This chunk only supplies masks and shifts.
- Later chunks contain the remainder of `L2_L2B_DVM_CTRL_0` and subsequent IOMMU L2 indexed registers.
- Consumer code outside this header determines whether these fields are read-only, write-one-to-clear, sticky status, lock-protected, or safe for read-modify-write operations.


### chunk_78c931a16bfc_0035 lines 83052-85538

# Chunk Research: chunk_78c931a16bfc_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 83052-85538

## Scope

This chunk is a data-only slice of the generated AMD NBIO 7.0 shift/mask register-field header. It contains C preprocessor constants for hardware register bit positions and masks; it has no executable C code.

The range starts inside `L2_L2B_DVM_CTRL_0`: line 83051 contains `DVM_INTGFX_REQID__SHIFT` before the chunk, while this chunk contains the queue-id shift and both masks. It then covers L2B DVM/SDP/memory-power fields, L2B shadow bus-number fields, L2B PSP error-reporting fields, IOAPIC configuration and shadow remap fields, full IOMMU L1 PCIE0 and IOAGR control/shadow/PSP blocks, L2A control/shadow fields, and the beginning of SMMU MMIO identification. The range ends inside `SMMU_IDR0`; `SMMU_IDR0__RAS_MASK` and `SMMU_IDR1` start immediately after this chunk.

Within the requested range there are 2,070 `#define` directives, 391 comment/register markers, and 13 generated `addressBlock` markers. No structs, enums, functions, typedefs, include directives, or inline helpers are defined here.

## APIs And Data Defined

The public API is the generated macro namespace:

- `REGISTER__FIELD__SHIFT` gives a bit offset.
- `REGISTER__FIELD_MASK` gives the unshifted field mask.

Consumers include this file with the matching NBIO offset/default headers and use token-pasting register helpers or direct C preprocessor names to build masked MMIO/SMN read-modify-write operations.

Major visible register groups are:

- L2B IOMMU control continuation: `L2_L2B_DVM_CTRL_0`, `L2_L2B_DVM_CTRL_1`, `L2B_SDP_MAXCRED`, `L2B_SDP_PARITY_ERROR_EN`, `L2_ECO_CNTRL_1`, and `L2_L2B_MEMPWR_GATE_5` through `_10` define DVM request/queue IDs, invalidation page sizes, pending limits, SDP credits, parity enables, ECO bits, and memory-power maintain counters.
- L2B shadow and PSP blocks: `SHDW_PCIE0_Port*_NBIO_SUB_BUS_NUMBER_LATENCY` and `SHDW_NBIF1_Port*_NBIO_SUB_BUS_NUMBER_LATENCY` expose secondary/subordinate bus-number fields. `L2BPSP_*` defines PSP hardware-error reporting enable/status and first/second event-code capture.
- IOAPIC configuration: `FEATURES_ENABLE`, `IOAPIC_BR0_INTERRUPT_ROUTING` through `BR8`, serial IRQ status, scratch registers, clock-gating controls, SDP port control, performance counter controls/counts, and page-slave control define interrupt routing, feature mode, low-power clock gating, and performance observation fields.
- IOAPIC shadow remap: `IOAPICSHDW_NB_PROG_DEVICE_REMAP_PBr0` through `PBr8` map bridge-programmed device identifiers.
- IOMMU L1 PCIE0 and IOAGR blocks: both address blocks have parallel `L1_PERF_*`, `L1_CNTRL_0` through `_5`, bank selection/disable, WQ status, feature support/control, program-memory controls, clock controls, guest address controls, ATS response controls, DMA/host request stall controls, SDP credit controls, ECO control, and page-slave control fields.
- IOMMU L1 shadow blocks for PCIE0 and IOAGR: `SHDWL1_IOMMU_MMIO_*` groups define device-table base/size, MMIO control, MMIO exclusion base/limit, PASID/domain/device counter bank locks, counter source banks, PASID/domain/device match banks, and IOMMU capability bits.
- IOMMU L1 PSP blocks for PCIE0 and IOAGR: `L1PSP_ERR_REP_CNTRL`, `L1PSP_CPD_STATUS_*`, `L1PSP_CPD_REQADDR_*`, and `L1PSP_REQ_CNTRL` cover CPD error reporting, timeout/overflow status, captured request address, and request controls.
- L2A IOMMU block: `L2_PERF_*`, `L2_STATUS_0`, `L2_CONTROL_*`, DTC/ITC/PTC controls, credit/update-filter/error-rule controls, clock gating, page-size controls, memory-power gating, power-gate control, and ECO control define the shared L2A translation-cache and fabric-facing controls.
- L2A shadow block: `SHDWL2A_IOMMU_MMIO_*`, SMI filter registers, device-table sizes, IOMMU capability/control write mirrors, and MMIO control write-capability fields expose shadowed IOMMU MMIO configuration and advertised capabilities.
- SMMU MMIO block start: `SMMU_IDR0` defines feature-identification fields such as stage-1/stage-2 support, translation table format, coherent access, HTTU, ATS, PRI, VMID/ASID width, endianness, stall/termination models, stream-table level, and RAS shift. The final `RAS` mask is outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only flow implied by the data is the external register-access pattern:

1. Driver code selects the NBIO 7.0 register offset or SMN address from sibling generated headers.
2. A field value is shifted by the matching `__SHIFT` value and constrained by the matching `_MASK`.
3. Register helpers read, modify, write, poll, or decode hardware state using the resulting bit layout.

The visible field names imply external sequencing that is not encoded here: IOMMU enable and capability programming, DVM/TLB invalidation setup, L1/L2 cache control, page-table cache behavior, memory/clock/power-gating setup, IOAPIC routing, PSP error capture, and SMMU feature discovery must be ordered by driver code or firmware-facing logic outside this generated header.

## State And Data Effects

The macros are immutable compile-time constants. They do not read or write memory by themselves. When used by consumers, they affect or observe hardware state in these domains:

- IOMMU translation state: L1/L2 cache filtering, fragmentation behavior, cache hit policy, DTC/ITC/PTC way/hash controls, page-size support, guest-address mode, ATS response behavior, DVM invalidation sizing, and device-table/exclusion-window shadow configuration.
- Flow-control and queue state: L1/L2 credits, L2B SDP max credits, WQ status fields for IOAGR/PCIE0, pending DVM limits, and DMA/host request stall controls.
- Error and diagnostics state: parity-error enables, L1/L2 PSP error-reporting controls, captured CPD request addresses, hardware-error first/second event codes, error-rule controls, IOAPIC and IOMMU performance counters, and SMMU feature ID fields.
- Interrupt and routing state: IOAPIC feature enables, bridge interrupt route group/swizzle/map fields, serial IRQ status, and IOAPIC shadow device remaps.
- Power and clock state: IOAPIC glue clock-gating fields, L1 clock control, SDP clock request controls, L2A/L2B memory-power gate maintain counters, L2A power-gate controls, and L2A clock-gate controls.
- Capability/advisor state: L1/L2A shadow capability macros advertise IOMMU enable, architecture/DVM mode, IO-TLB/EFR support, prefetch/PPR/NX/GT/GA/PC/HATS/US/GAM support, PAS max, DTE segmentation, EPH support, and SMMU IDR0 features.

## Dependencies

- This file is generated and depends on the rest of `nbio_7_0_sh_mask.h` for a complete header guard and adjacent partial register groups.
- Matching address/default data lives in sibling NBIO 7.0 generated headers, especially `nbio_7_0_offset.h`, `nbio_7_0_smn.h`, and `nbio_7_0_default.h`. For example, `nbio_7_0_default.h` contains default-value symbols for representative registers in this chunk such as `smnL2_L2B_DVM_CTRL_0_DEFAULT`, `smnIOMMU_L1_PCIE0_L1_CNTRL_0_DEFAULT`, `smnSHDWL2A_IOMMU_MMIO_CNTRL_0_DEFAULT`, and `smnSMMU_IDR0_DEFAULT`.
- Similar NBIO revisions under the same directory, such as `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, `nbio_7_9_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h`, define neighboring hardware contracts. Consumers must include the correct ASIC-version header because same-looking field names can differ by generation.
- Exact sampled field macros from this chunk were found only in generated headers during a local search, not in normal C call sites. They may still be consumed indirectly through generated token-pasting helpers, tables, platform code outside the searched subset, or reserved for firmware/debug paths.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Incorrect shifts or masks can write the wrong hardware bits while still compiling cleanly.
- Macro spelling is part of the API. Token-pasting helpers rely on exact register and field names, including capitalization such as `Reserved`, `RESERVED`, `Ioapic_*`, and mixed-case field names.
- Reserved fields are explicitly represented in many registers. Consumers should avoid writing reserved masks except as part of documented reset/default values.
- Several blocks are duplicated with only an instance prefix change, especially `IOMMU_L1_PCIE0_*` versus `IOMMU_L1_IOAGR_*` and their shadow/PSP variants. Copy/paste mistakes can silently target the wrong IOMMU instance.
- Counter and match-bank macros are dense and repetitive. Bank, counter, high/low, PASID/domain/device, and valid/mask fields must remain paired with the correct register instance.
- Control and status fields coexist in the same chunk. Code must distinguish writable control bits from status, captured-address, feature-ID, and capability-reporting fields.
- Page-size, DVM invalidation, device-table, exclusion-window, and capability bits affect address translation correctness. Misprogramming them can cause translation faults, stale mappings, or access-permission bypass/denial.
- Power and clock-gating fields can affect register visibility and hardware readiness. They require external sequencing not documented by this header.

## Unresolved Cross-Chunk References

- The first complete register group is not fully contained: `L2_L2B_DVM_CTRL_0__DVM_INTGFX_REQID__SHIFT` is on line 83051, before the requested range.
- `SMMU_IDR0` is also incomplete: `SMMU_IDR0__RAS_MASK` is on line 85539, immediately after this range, and `SMMU_IDR1` begins at line 85540.
- Earlier chunks contain the preceding L2B performance-counter and DVM context; later chunks continue SMMU MMIO ID, queue, control, status, command, event, stream-table, and translation state if present in this generated header.
- The address selection mechanism for these fields is outside this chunk. Offset/SMN headers and runtime register-helper code are needed to map each field group to an actual MMIO or SMN access path.
- Runtime sequencing for IOMMU enablement, cache invalidation, IOAPIC routing, PSP error handling, power gating, and SMMU feature discovery is not visible in this generated field-definition slice.


### chunk_bb51c02aaf7f_0036 lines 85539-88106

# Chunk Research: chunk_bb51c02aaf7f_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 85539-88106

## Scope

This chunk is a middle slice of the generated NBIO 7.0 register shift/mask header. It is data-only C preprocessor content: 2,059 visible `#define` constants, all following the generated field macro convention `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`. There are no C functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range.

The range starts at the final visible mask for `SMMU_IDR0` (`SMMU_IDR0__RAS_MASK`) and then covers the rest of the visible SMMU MMIO register field definitions through `SMMU_STRTAB_BASE_CFG`. It continues through six address blocks:

- `nbio_iohub_nb_ioagrcfg_ioagr_cfgdec`
- `nbio_sst0_sst_core_sstcorecfg`
- `nbio_sst1_sst_core_sstcorecfg`
- `nbio_iohub_iommu_l2mmio_l2mmiocfg`
- `nbio_iohub_nb_nbcfg_nb_cfgdec`
- `nbio_iohub_iommu_l2_iommul2cfg`

The chunk ends inside `IOMMU_L2_2_IOMMU_STATUS`: the shift definitions and first seven masks are visible, while the final three status masks and subsequent L2 PCI configuration fields are outside the requested range.

## APIs And Data Defined

The public API surface is a generated set of preprocessor constants used by AMDGPU/NBIO register access code. Each `__SHIFT` macro gives the bit offset of a field inside a register, and each `_MASK` macro gives the corresponding bit mask. The chunk contains 1,031 `__SHIFT` definitions and 1,028 `_MASK` definitions; the imbalance is caused by the requested line boundaries cutting across complete register definitions.

Major visible register families:

- SMMU capability/control fields: `SMMU_IDR1` through `SMMU_IDR5`, `SMMU_IIDR`, `SMMU_AIDR`, `SMMU_CR0`, `SMMU_CR0ACK`, `SMMU_CR2`, `SMMU_GBPA`, and stream-table base/config registers. Fields describe SMMU features such as SID/SSID sizing, queue sizing, supported page granularities, output address size, MSI/ATS/PRI/VATOS-related capabilities, enable/acknowledge state, abort/update control, and stream-table base address layout.
- IOAGR configuration fields: `IOAGR_GLUE_CG_LCLK_CTRL_*`, request/response decode overrides, user-bit bypass, SDP port control, performance counter controls/counts, program master/slave controls, SION scheduling registers, pool credit allocation registers, and livelock watchdog threshold.
- SST core 0 and SST core 1 fields: duplicated `SST_CORE0_*` and `SST_CORE1_*` definitions for clock controls, enable controls, RSMU HCID/SIID fields, statistic fields, SION burst target/timeslot fields, wrapper clock-gating override fields, credit allocation fields, and backdoor registers.
- IOMMU L2 MMIO fields: device table, command, event, PPR, GA, and alternate buffer base registers; IOMMU control and status registers; extended feature registers; exclusion ranges; SMI filter registers; MARC base/relocation/length windows; head/tail pointers; overflow/autoresponse controls; MSI capability/address/data/mapping capability fields; DSFX/DSCX/DSSX; counter configuration; counter bank fields; PASID/domain/device match fields; and counter report fields.
- NB PCI/config fields: `NB_NBCFG2_NB_*` definitions for vendor/device/class IDs, command/status, revision, header, adapter/subsystem IDs, PCI control, SMN index/data windows, scratch registers, PCI arbitration, DRAM slot/top-of-DRAM fields, index/data mutex locks, and NB performance counter control.
- Beginning of IOMMU L2 PCI config fields: `IOMMU_L2_2_IOMMU_VENDOR_ID`, `IOMMU_L2_2_IOMMU_DEVICE_ID`, `IOMMU_L2_2_IOMMU_COMMAND`, and the partial `IOMMU_L2_2_IOMMU_STATUS` definition.

The largest groups by prefix in this range are `IOMMU_MMIO_*` (1,026 macros), `IOAGR_*` (374 macros), `NB_NBCFG2_*` (142 macros), `SST_CORE0_*` and `SST_CORE1_*` (112 each), `IOMMU_MARC_*` (112), `SMMU_*` (99), `IOMMU_L2_2_*` (42), and `SMI_FILTER_*` (40).

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow indirectly when included C code uses register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, or `SOC15_REG_FIELD`-style token-pasting macros.

The usual consuming flow is:

1. A C file includes `nbio_7_0_offset.h` and this matching `nbio_7_0_sh_mask.h`.
2. The caller reads a 32-bit register value through an AMDGPU MMIO, PCIE, SMN, or SOC15 helper.
3. A field helper pastes the register and field tokens into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
4. The helper masks, shifts, updates, or extracts the field value.
5. The caller writes the updated register value back where needed.

The chunk therefore provides bitfield contracts for later register programming but does not itself branch, loop, allocate, synchronize, read, or write.

## State And Data Effects

The header has no mutable state. Its constants describe hardware state layout for NBIO, IOAGR, SST, SMMU, and IOMMU registers.

State affected by consumers can include:

- SMMU feature discovery and enable/acknowledge state.
- IOAGR clock gating, soft clock overrides, request/response decode behavior, SION scheduling, pool credits, performance counters, and livelock monitoring.
- SST core clocking, enable state, RSMU identifiers, statistics, SION wrapper controls, and credit allocation.
- IOMMU device-table, command, event, PPR, GA, and alternate queue base addresses; control bits; status bits; MSI programming; exclusion/MARC address windows; head/tail pointers; overflow thresholds; and performance counters.
- NB PCI config-space-visible command/status/class/header/subsystem state, SMN indirect index/data windows, DRAM slot registers, mutex lock bits, and NB performance control.

Most fields are simple bit slices, but some represent high-risk control state: enable bits (`IOMMU_EN`, queue enables, PCI command enables), interrupt bits, MSI address/data fields, address base/limit fields split across low/high registers, lock/unlock bits, and error/status bits.

## Dependencies

- Direct include sites found in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`, supplies register offsets for the same symbolic register names. This chunk supplies field masks/shifts only.
- The matching default and SMN headers, `nbio_7_0_default.h` and `nbio_7_0_smn.h`, provide reset/default values and SMN index constants used alongside these masks.
- AMDGPU helper macros in `amdgpu.h`, `soc15.h`, and `soc15_common.h` depend on exact generated names such as `reg__field_MASK`, `reg__field__SHIFT`, and `reg##_BASE_IDX`.
- The IOMMU-related field definitions also depend semantically on the AMD IOMMU hardware register contract; this header does not encode access ordering, write-one-to-clear behavior, queue ownership, or synchronization rules.

## Risks And Invariants

- Exact macro names are part of the API. Renaming a register, changing field case such as `INT_Status`, or changing the double-underscore convention can break token-pasting consumers at compile time.
- Numeric values must match the ASIC register specification exactly. A wrong mask or shift can silently corrupt unrelated bits in MMIO registers, which is especially risky for IOMMU enable/control, MSI, queue base, status, and address-window fields.
- Low/high register pairs must be programmed consistently by consumers. This chunk contains many split base/limit/head/tail/counter definitions with `_0` and `_1`, `_LO` and `_HI`, or `Lower` and `Upper` suffixes.
- Duplicated core instances (`SST_CORE0_*` and `SST_CORE1_*`) have intentionally parallel field layouts. Copy or generation drift between instances could compile but program only one SST core correctly.
- Repeated IOMMU counter-bank groups encode a regular bank/counter/source/match/report pattern. Consumers or validation scripts must preserve bank and counter indices; a single swapped suffix can route a performance counter to the wrong selector or report field.
- Reserved fields are explicitly defined in several registers. Consumers should avoid treating named reserved masks as ordinary writable feature bits unless the hardware specification requires it.
- The chunk boundaries are not complete register boundaries. `SMMU_IDR0__RAS_MASK` belongs to a register whose shifts and earlier masks are in the previous chunk, and `IOMMU_L2_2_IOMMU_STATUS` is missing three masks that appear after line 88106.
- Because this is generated hardware metadata, manual edits are high risk and should be validated against the register database or regenerated source, not only against C compilation.

## Unresolved Cross-Chunk References

- The preceding chunk contains the `SMMU_IDR0` comment, all `SMMU_IDR0__*__SHIFT` definitions, and the earlier `SMMU_IDR0` masks that pair with the `SMMU_IDR0__RAS_MASK` line at this chunk's start.
- The following chunk contains the remaining `IOMMU_L2_2_IOMMU_STATUS` masks for received target abort, received master abort, signaled system error, and parity error detected, then continues into `IOMMU_L2_2_IOMMU_REVISION_ID` and later L2 PCI config fields.
- Register offsets for every visible register are outside this chunk in `nbio_7_0_offset.h`; absolute MMIO addresses cannot be resolved from this chunk alone.
- Runtime users that actually program SMMU/IOMMU queues, MSI, MARC windows, NB config, IOAGR scheduling, and SST controls are outside this generated header. This range only reveals the bit layout they must use.
- Access semantics such as read-only capability fields, write-one-to-clear status bits, required queue disable/flush ordering, and reserved-bit preservation are not encoded in these macros and require the hardware specification or consuming driver code.


### chunk_db72a7c10be9_0037 lines 88107-90522

# Chunk Research: chunk_db72a7c10be9_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 88107-90522

## Scope And Role

This chunk is a generated AMDGPU NBIO 7.0 register field shift/mask header section. It defines C preprocessor constants only; there are no functions, structs, enums, branches, or executable side effects.

The visible API consists of `_SHIFT` and `_MASK` macros for fields in NBIO IOMMU L2 instance 2, a PCIe dummy configuration block, PCIe root/bridge function `BIFPLR0_2`, and the beginning of parallel PCIe function `BIFPLR1_2`. These macros are intended to be paired with companion address/offset definitions and AMDGPU register read/modify/write helpers.

The chunk starts in the tail of `IOMMU_L2_2_IOMMU_STATUS` masks, covers the remaining visible IOMMU capability/MMIO/SMMU identification definitions, then covers the full `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec` block visible here, a large `nbio_pcie0_bifplr0_cfgdecp` block through PCIe ESM capabilities, and ends in the middle of `BIFPLR1_2_IO_BASE_LIMIT_HI`.

## APIs And Visible Entry Points

The macro API follows the generated convention:

- `REGISTER__FIELD__SHIFT`: bit position for a hardware field.
- `REGISTER__FIELD_MASK`: mask for isolating or clearing that field.
- Comment markers such as `//BIFPLR0_2_DEVICE_CAP` group the macros for one register.
- `// addressBlock:` comments mark generated hardware address block boundaries.

Major visible macro namespaces:

- `IOMMU_L2_2_*`: IOMMU PCI config-style identity, command/status, capability, MSI, MMIO control, range, dummy, L2/IOHC stall, and SMMU identification fields.
- `NB_PCIEDUMMY0_2_*`: compact dummy PCIe endpoint/config decode fields for vendor/device ID, command/status, class/revision, and header type.
- `BIFPLR0_2_*`: PCIe bridge/root port configuration and enhanced capability fields, including standard PCI command/status/header, bridge windows, PM, PCIe capability, MSI/MSI mapping, vendor-specific capability, virtual channels, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substates, DPC/RP PIO, and ESM link-speed capability registers.
- `BIFPLR1_2_*`: the start of a second BIFPLR PCIe configuration block. The visible subset mirrors the early bridge/header/window portion of `BIFPLR0_2`.

## Control Flow

There is no runtime control flow. The chunk is declarative metadata consumed by code elsewhere.

The structural flow is sequential:

1. Finish the last visible `IOMMU_L2_2_IOMMU_STATUS` masks and define IOMMU revision, class, BIST, subsystem ID, capability pointer, interrupt, capability-header/base/range/misc, MSI, MSI mapping, writable override, MMIO control, range, dummy, stall-control, and SMMU ID fields.
2. Switch to `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec` and define minimal dummy PCIe config-space fields.
3. Switch to `nbio_pcie0_bifplr0_cfgdecp` and define conventional PCI/PCIe bridge config-space fields: IDs, command/status, class/header/BIST, bus numbers, I/O and memory apertures, bridge controls, PM capability, PCIe capability, link/device/slot/root fields, and PCIe capability version 2 fields.
4. Continue `BIFPLR0_2` through MSI, SSID, MSI-map, vendor-specific, virtual-channel, device-serial, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, DPC, RP PIO, and ESM capability masks.
5. Begin `nbio_pcie0_bifplr1_cfgdecp` with the same early PCIe bridge-style definitions as `BIFPLR0_2`, ending before the masks for `BIFPLR1_2_IO_BASE_LIMIT_HI`.

Downstream code is expected to compose register values by clearing `_MASK`, shifting field values by `_SHIFT`, and writing through NBIO/PCIe register access paths. Status fields are expected to be decoded by masking and shifting readback values.

## State And Data

All state represented here is hardware register state encoded as bitfields.

Key state categories:

- IOMMU identity and PCI config state: revision, programming interface, subclass/base class, cache line, latency, header/BIST, subsystem IDs, capability pointers, and interrupt line/pin.
- IOMMU capability state: capability header type/revision/extension flags, base address low/high, valid unit/bus/device range, MSI vectors for normal/PPR/GA signaling, address/data fields, architecture mode, SMMU MMIO enable/lock, DVM mode, and MSI mapping enable/fixed/type fields.
- IOMMU MMIO/SMMU state: writable control bits for prefetch/PPR/NX/GT/IA/GA/HE/PC, ATS/GATS/GLX/GAM/dual-PPR/dual-event-log support, range fields, DSFX/DSCX/DSSX dummy fields, poison/DVM and IOHC stall controls, and SMMU IDR/IIDR/AIDR capabilities such as S1/S2 support, TTF, ATS, PRI, VMID/ASID width, queue sizes, output address size, granule support, stall limits, implementer, variant, product, and architecture revision.
- PCI bridge state for `BIFPLR0_2` and the visible `BIFPLR1_2` subset: command bits, status/error flags, revision/class/header, bus numbering, I/O/memory/prefetchable windows, interrupt line/pin, parity/SERR/VGA/ISA/secondary reset controls, and power-management capability/status.
- PCIe capability state: device capabilities/control/status, link capabilities/control/status, slot capabilities/control/status, root control/status, PCIe capability 2 link/device controls, MSI message control/address/data, subsystem ID, MSI-map base address, vendor-specific scratch fields, and virtual-channel arbitration/resource state.
- Reliability and error state: AER uncorrectable/correctable status/mask/severity fields, advanced error capability control, header/TLP prefix logs, root error command/status/source ID, DPC capabilities/control/status/source ID, and root-port PIO status/mask/severity/system-error/exception/log fields.
- Isolation and routing state: ACS capability/control bits for source validation, translation blocking, peer-to-peer redirects, upstream forwarding, egress control, and direct translated P2P; multicast group, address, receive, block, untranslated-block, and overlay BAR fields.
- Link training and power state: lane equalization fields for lanes 0-15, secondary link control/status, L1 PM substate capability/control/timing fields, supported link speeds, compliance/de-emphasis controls, and ESM capability bitmaps.
- ESM capability state: `BIFPLR0_2_PCIE_ESM_CAP_1` through `_7` expose dense per-speed support bits from roughly `ESM_8P0G` through `ESM_28P0G`, with one bit per 0.1G step in the visible ranges.

Most constants use an `L` suffix and are sized to 8-, 16-, or 32-bit register fields depending on the target register. Reserved fields are explicitly named and masked in several registers.

## Dependencies

This chunk depends on the generated AMDGPU ASIC register header ecosystem:

- Companion NBIO 7.0 address/offset headers provide the actual register addresses. This file only supplies field positions and masks.
- Earlier and later sections of `nbio_7_0_sh_mask.h` provide adjacent fields for registers split by the chunk boundaries and additional repeated PCIe/IOMMU instances.
- Driver code must use the exact generated macro spelling, including mixed-case names such as `IOMMU_L2_2_L2_IOHC_DmaReq_Stall_Control` and `BIFPLR0_2_PCIE_DPC_CAP_LIST`.
- PCI/PCIe semantic interpretation comes from hardware specs and AMD register-generation metadata; this header does not encode access width, reset values, write-one-to-clear behavior, or sequencing requirements.
- Callers are expected to combine these masks with standard AMDGPU register helpers, PCI config access paths, and any companion `*_offset.h`/`*_d.h` definitions.

## Risks And Edge Cases

- The chunk starts mid-register: only four `IOMMU_L2_2_IOMMU_STATUS` masks are visible at lines 88107-88110. The corresponding comment, earlier shifts, and earlier masks are outside this chunk.
- The chunk ends mid-register: `BIFPLR1_2_IO_BASE_LIMIT_HI` includes only `IO_BASE_31_16__SHIFT` and `IO_LIMIT_31_16__SHIFT` at lines 90521-90522. Its masks are outside this chunk.
- Many PCIe error/status bits may have side-effect access semantics in hardware, such as write-one-to-clear or latched status, but this mask header does not state those semantics.
- Reserved fields have generated masks. Register update code should generally preserve reserved bits unless a hardware programming sequence explicitly requires a value.
- Repeated register layouts invite copy/paste mistakes. `BIFPLR0_2` and `BIFPLR1_2` early bridge fields are near mirrors, but macros are instance-specific and compile-time interchangeable only by name, not by register address.
- AER, DPC, RP PIO, ACS, multicast, L1 PM, and ESM fields can affect error containment, peer-to-peer routing, power state entry, and link behavior. Incorrect masks can compile successfully while causing platform-level PCIe behavior changes.
- Multi-register values are split across low/high or multiple log words, including MSI addresses, MSI map addresses, prefetchable memory windows, serial number, MC address/overlay fields, AER header logs, TLP prefix logs, and RP PIO logs. Callers must update/read all pieces consistently.
- ESM capability fields are dense one-bit speed maps. Off-by-one speed-to-bit mapping errors are easy because the field names increment by 0.1G while bit positions increment by one.
- The generated header does not expose validation that `_SHIFT` and `_MASK` agree. Any manual edit or stale generated data would silently affect all downstream users.

## Unresolved Cross-Chunk References

- The beginning of `IOMMU_L2_2_IOMMU_STATUS` is immediately before line 88107 and is required for a complete status register map.
- Earlier chunks are needed to understand the surrounding IOMMU L2 instance 2 address block and any preceding IOMMU status/control fields.
- Later chunks are needed for the rest of `BIFPLR1_2_IO_BASE_LIMIT_HI` and the remaining `BIFPLR1_2` PCIe capability, AER, DPC, RP PIO, and ESM definitions.
- Companion NBIO 7.0 register offset/address headers are required to map these field macros to register addresses.
- Driver source using these macros is outside this chunk, so write ordering, access width, polling loops, and side-effect handling remain unresolved.


### chunk_d26d2205c18f_0038 lines 90523-92932

# Chunk Research: chunk_d26d2205c18f_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 90523-92932

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header segment. It contains only C preprocessor constants, not executable C functions. The constants describe bit positions and bit masks for PCI/PCIe bridge configuration-space registers in the `BIFPLR1_2` block and the beginning of the next `BIFPLR2_2` block. The chunk exposes 2,176 `#define` macros in the observed range.

The chunk begins inside `BIFPLR1_2_IO_BASE_LIMIT_HI`: the shift definitions for `IO_BASE_31_16` and `IO_LIMIT_31_16` are in the previous chunk, while this chunk starts with their masks. It ends on the `//BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` comment without the associated field macros, which continue in the following chunk.

## APIs And Macro Surface

The public interface here is the macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted bit mask for that field.

These macros are intended for inclusion by AMD GPU driver code that reads, writes, or composes NBIO PCIe configuration registers. There are no inline helpers, structs, enums, function declarations, or conditional compilation blocks in this range.

Major `BIFPLR1_2` register groups covered here:

- PCI bridge/common config fields: `CAP_PTR`, `INTERRUPT_LINE`, `INTERRUPT_PIN`, `IRQ_BRIDGE_CNTL`, `EXT_BRIDGE_CNTL`, plus the tail of `IO_BASE_LIMIT_HI`.
- Power management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe base capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, `ROOT_STATUS`.
- PCIe capability version 2 fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, `SLOT_STATUS2`.
- MSI/MSI mapping and subsystem fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data fields, `SSID_CAP_LIST`, `SSID_CAP`, `MSI_MAP_*`.
- PCIe extended capability fields: vendor-specific, VC, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM capability fields.
- Per-lane PCIe equalization fields for lanes 0 through 15.

The `BIFPLR2_2` portion starts at line 92216 with `addressBlock: nbio_pcie0_bifplr2_cfgdecp`. It defines the start of a parallel PCIe bridge/configuration block: vendor/device IDs, command/status, class/revision/header/BIST, bus numbering, I/O/memory/prefetchable windows, interrupt and bridge control, PM/PCIe/device/link/slot/root capability fields, MSI/MSI-map/SSID, vendor-specific, VC, VC0/VC1 resource fields, device serial number fields, and then the heading for AER capability list.

## Control Flow

There is no runtime control flow in this chunk. All behavior is deferred to external driver code that includes this header and uses the constants to pack or unpack hardware register values. The only ordering signal is lexical: comments identify each register, followed by all of its field shift macros and all of its field mask macros.

The chunk's logical progression is:

1. Finish the `BIFPLR1_2_IO_BASE_LIMIT_HI` register from the previous chunk.
2. Define the remainder of the `BIFPLR1_2` PCI/PCIe bridge register fields, including a long ESM capability sequence ending at `PCIE_ESM_CAP_7`.
3. Start `BIFPLR2_2` with a new address block marker and repeat a comparable PCI/PCIe bridge register layout through device serial number.
4. Stop at the next AER enhanced capability-list comment, leaving its shift/mask definitions to the next chunk.

## State And Data Model

This chunk models hardware register state as immutable compile-time constants. Each macro captures one bitfield's position or mask. The state represented includes:

- PCI command/status enable and error bits such as I/O, memory, bus master, SERR, parity, interrupt disable, capability-list presence, and abort/error status.
- PCI bridge resource windows: bus numbers, I/O base/limit, memory base/limit, prefetchable memory base/limit and upper-address fields.
- PCIe capabilities, controls, and status for device, link, slot, and root-port behavior.
- Error reporting state for AER, DPC, RP PIO, ACS, and ESM-related registers.
- MSI/MSI-map addressing and data fields.
- Virtual channel and traffic-class mapping fields.
- L1 PM substate timing/control fields and lane equalization coefficients.

All numeric values use hexadecimal integer literals, usually with an `L` suffix for masks. Shift values are encoded as small hexadecimal offsets. Reserved fields are still represented where the generated register model exposes them.

## Dependencies

Direct dependencies are minimal because this is a pure macro header segment. Its effective dependencies are external:

- Consumers must include this file in a C translation unit or another generated AMD register header.
- Register address definitions are expected in companion NBIO headers, likely with similar `nbio_7_0_*` naming. This chunk only provides field masks/shifts, not register offsets.
- Driver code must know whether it is operating on the `BIFPLR1_2` or `BIFPLR2_2` address block before applying these macros.
- Any code composing field values must apply shifts and masks consistently, typically by shifting a value by the `__SHIFT` amount and then masking with the matching `_MASK`.

## Risks

- Boundary completeness risk: the chunk starts after the `BIFPLR1_2_IO_BASE_LIMIT_HI` shift macros and before only its masks; any merged report must pair this with the previous chunk.
- Boundary completeness risk: the final `BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` heading has no macro definitions in this chunk; the next chunk owns that register's fields.
- Generated-header drift risk: driver code usually relies on exact register names and bit positions matching hardware documentation. A single incorrect mask, suffix, or shift can silently corrupt register programming.
- Name-similarity risk: `BIFPLR1_2` and `BIFPLR2_2` contain many parallel register names. Accidental use of one block's macro with another block's register address may compile but target the wrong hardware function.
- Width risk: masks range from byte-sized fields to full `0xFFFFFFFFL` fields. Consumers must use a wide enough integer type and avoid sign-extension assumptions around `long` width on nonstandard build targets.
- Reserved-field risk: reserved masks such as `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2` are exposed. Consumers should avoid treating reserved fields as programmable functionality unless hardware documentation explicitly allows it.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete the full `BIFPLR1_2_IO_BASE_LIMIT_HI` field definition, because line 90523 begins with masks after the corresponding shift definitions.
- Earlier chunks: likely contain the beginning of the `BIFPLR1_2` address block, including vendor/device/class/header and bridge-window definitions before `IO_BASE_LIMIT_HI`.
- Following chunk: required to resolve the `BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` field macros introduced by the trailing comment at line 92932.
- Companion generated headers: register offset/address macros are not visible in this chunk, so consumers must combine these masks/shifts with address definitions from other `nbio_7_0` headers.


### chunk_3ac8e46aff00_0039 lines 92933-95337

# Chunk Research: chunk_3ac8e46aff00_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 92933-95337

## Scope

This chunk is a middle slice of the generated NBIO 7.0 register shift/mask header. It contains C preprocessor constants for bitfield shifts and masks only; there are no functions, structs, enums, inline helpers, includes, or executable statements in the requested range.

The range starts inside the `BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` register block, after that block's comment at line 92932, and continues through the end of the BIFPLR2_2 PCIe extended-capability field definitions. It then crosses an address-block marker at line 94060, `addressBlock: nbio_pcie0_bifplr3_cfgdecp`, and defines the beginning of the analogous BIFPLR3_2 PCI/PCIe configuration field map. The requested range ends one macro before the complete `BIFPLR3_2_PCIE_DPC_STATUS` field set; `RP_PIO_FIRST_ERROR_POINTER_MASK` is on line 95338 outside this chunk.

The visible data is generated-style, with register comments followed by paired `#define <REGISTER>__<FIELD>__SHIFT` and `#define <REGISTER>__<FIELD>_MASK` constants. This chunk contains 2,173 `#define` lines: 1,087 shift macros and 1,086 mask macros. The mismatch is caused by the line-range ending before the final visible `BIFPLR3_2_PCIE_DPC_STATUS` mask.

## APIs And Data Defined

- The public API surface is preprocessor constants consumed by AMDGPU/NBIO register access macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32_FIELD15`, and related SOC15 MMIO helpers.
- Macro names encode the register and bitfield, for example `BIFPLR2_2_PCIE_UNCORR_ERR_STATUS__DLP_ERR_STATUS__SHIFT` and `BIFPLR2_2_PCIE_UNCORR_ERR_STATUS__DLP_ERR_STATUS_MASK`.
- Shift constants are bit positions. Mask constants are the already-shifted bit masks, usually with an `L` suffix.
- The chunk covers two PCIe function/register-map prefixes:
  - `BIFPLR2_2`: 1,038 visible macros, mostly the tail of a PCIe configuration/extended-capability map.
  - `BIFPLR3_2`: 1,135 visible macros, starting at the `nbio_pcie0_bifplr3_cfgdecp` address block.
- The opening BIFPLR2_2 area covers Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, source IDs, and TLP prefix logs.
- The BIFPLR2_2 continuation defines PCIe secondary/link equalization, ACS, multicast, L1 PM substate, DPC, root-port PIO, and ESM fields.
- The BIFPLR2_2 ESM capability blocks are dense bitmaps for Equalization State Machine speeds: `PCIE_ESM_CAP_1` spans 8.0G through 10.9G, later blocks continue the pattern, and `PCIE_ESM_CAP_7` reaches 28.0G.
- The BIFPLR3_2 section begins with standard PCI/PCI bridge configuration fields: vendor/device IDs, command/status, revision/class codes, cache/latency/header/BIST, bus numbers, I/O and memory windows, interrupt line/pin, bridge controls, and capability pointers.
- Later BIFPLR3_2 fields cover PCI PM capability/status, PCIe capability/device/link/slot/root controls and status, second-generation capability fields, MSI and MSI-map capability fields, vendor-specific extended capability fields, virtual-channel resource fields, device serial number, AER, secondary/link equalization, ACS, multicast, L1 PM substate, and DPC fields.
- Many registers are represented as single full-width fields, such as header/TLP/PIO log words with mask `0xFFFFFFFFL`; others expose packed control/status bitfields.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly when included by driver code:

1. A consumer includes `nbio_7_0_sh_mask.h` with the matching NBIO offset/default/SMN headers.
2. Driver code reads a 32-bit register through a SOC15 or PCIE accessor.
3. `REG_GET_FIELD`-style helpers use `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` to extract a field value.
4. `REG_SET_FIELD` or `WREG32_FIELD15`-style helpers use the same constants to clear and insert a field before writing the register back.

The chunk therefore affects runtime behavior only through the correctness of generated bit positions. For example, a wrong AER mask would make error-status handling inspect or update the wrong bit, while a wrong PCI command/status field could change how bridge/device configuration is interpreted by consumers.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for NBIO/PCIe registers.
- Consumers may use the fields to inspect or program PCIe error state, link status, equalization settings, ACS policy, multicast controls, L1 substate timing, DPC behavior, bridge windows, MSI information, virtual channels, and root-port PIO diagnostics.
- Status-like fields include PCIe AER correctable/uncorrectable status bits, root error status bits, lane error status bits, DPC trigger/busy fields, and PIO error-class bits.
- Control-like fields include error masks/severity, root error report enables, ACS enables, multicast enables, L1 PM substate enables/timers, DPC trigger/interrupt/software-trigger controls, PCI command bits, bridge control bits, link control fields, slot control fields, and virtual-channel controls.
- Capability-like fields describe what hardware advertises rather than a driver-owned state value, including AER, PCIe link/device/slot/root capabilities, ACS, multicast, L1 PM substate, DPC, MSI, virtual channel, and vendor-specific capability headers.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; it supplies register addresses such as `reg...`/`mm...` names while this chunk supplies field layout.
- The matching default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`; defaults for some visible registers, such as `smnBIFPLR2_2_PCIE_UNCORR_ERR_STATUS_DEFAULT` and `smnBIFPLR3_2_PCIE_DPC_STATUS_DEFAULT`, are outside this chunk.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c` includes this header and uses NBIO 7.0 masks/shifts through SOC15, PCIE, and field-update helpers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c` also includes the NBIO 7.0 generated headers and uses PCIe/NBIO field helpers for SOC15-era devices.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h` includes this header as part of the SMU10 register bundle.
- The macros depend on common AMDGPU bitfield helper definitions, especially token-pasting helpers that expect exactly the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Nearby NBIO generated variants such as `nbio_7_7_0_sh_mask.h` contain analogous BIFPLR2_2/BIFPLR3_2 fields, but this file is the NBIO 7.0 hardware contract and should not be mechanically substituted with another ASIC version.

## Risks And Invariants

- Exact generated values are the core invariant. A one-bit error in either a shift or mask can silently corrupt register interpretation or updates.
- Every complete field definition should have a matching shift and mask. This requested range is not complete at either boundary: the first register comment is just before the chunk, and the final `BIFPLR3_2_PCIE_DPC_STATUS__RP_PIO_FIRST_ERROR_POINTER_MASK` is just after it.
- Shift and mask values must agree. For single-bit fields, the mask should equal `1 << SHIFT`; for multi-bit fields, the mask width and position must match the hardware field.
- Token-pasted consumers require stable macro names. Renaming `BIFPLR3_2_PCIE_LANE_10_EQUALIZATION_CNTL` fields, changing underscore placement, or altering `_MASK`/`__SHIFT` suffixes can break compilation even if numeric values remain unchanged.
- Repeated blocks are intentional. Equalization controls for lanes 0-15, AER status/mask/severity blocks, root-port PIO status/mask/severity/syserror/exception blocks, and BIFPLR2_2/BIFPLR3_2 capability blocks share shapes; duplicate-looking masks are expected and are not by themselves evidence of copy-paste error.
- Some masks are 16-bit capability fields while others are 32-bit register fields. Width-sensitive consumers must not assume all masks cover a full 32-bit register.
- The BIFPLR3_2 bridge configuration block contains standard PCI fields whose semantics are constrained by the PCIe specification; generated values should match spec-defined bit positions.
- Manual edits are high risk because this header is likely generated from an ASIC register database. Regeneration and comparison against sibling offset/default headers are safer than hand-editing individual constants.

## Unresolved Cross-Chunk References

- Lines before 92933 contain the start of the current BIFPLR2_2 PCIe configuration map, including the comment for `BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` and preceding device-serial-number fields.
- Line 95338 contains the missing mask for `BIFPLR3_2_PCIE_DPC_STATUS__RP_PIO_FIRST_ERROR_POINTER`; later lines continue into `BIFPLR3_2_PCIE_DPC_ERROR_SOURCE_ID` and root-port PIO status/mask fields.
- Register addresses for all visible fields are outside this chunk in `nbio_7_0_offset.h`; without them this range identifies field positions but not absolute MMIO/SMN locations.
- Hardware reset/default values are outside this chunk in `nbio_7_0_default.h`.
- Runtime use sites that decide when to read, write, mask, clear, or preserve these fields are outside this generated header, primarily in AMDGPU NBIO, SOC15, PCIe, SMU/power-management, and error-handling code.
- The generator or authoritative ASIC register database is not present in this range, so the reason for any reserved gaps, repeated field shapes, or BIFPLR2_2 versus BIFPLR3_2 differences remains external.


### chunk_7f030fad118f_0040 lines 95338-97716

# Chunk Research: chunk_7f030fad118f_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 95338-97716

## Scope

This chunk is a generated-style register field mask and shift table for AMD NBIO 7.0 PCIe/BIFPLR configuration blocks. It contains only preprocessor constants: 2,180 `#define` entries and 197 comment markers over 2,379 lines. There are no C functions, structs, enums, inline helpers, storage definitions, or executable statements in this range.

The chunk begins in the tail of the `BIFPLR3_2` register set at a `BIFPLR3_2_PCIE_DPC_STATUS` mask line, continues through `BIFPLR3_2` DPC root-port PIO and ESM capability masks, then starts `// addressBlock: nbio_pcie0_bifplr4_cfgdecp` at line 95904 and defines most of the `BIFPLR4_2` PCI/PCIe configuration, extended capability, DPC, root-port PIO, and ESM field masks visible up to a partial `BIFPLR4_2_PCIE_ESM_CAP_7` block.

## APIs and Exports

The exported API surface is a large set of C preprocessor constants following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit position or low bit of a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field.

These macros are intended to be consumed by AMDGPU/NBIO register access code together with register address macros defined in sibling ASIC register headers. Typical users combine them with read-modify-write helpers, field encode/decode helpers, or direct bit tests. This chunk supplies field layout only; it does not provide register offsets, typed wrappers, or accessors.

Primary exported register groups in this chunk:

- `BIFPLR3_2_PCIE_DPC_*`, `BIFPLR3_2_PCIE_RP_PIO_*`, and `BIFPLR3_2_PCIE_ESM_*` constants at lines 95338-95902.
- `BIFPLR4_2_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST, bridge bus/window, interrupt, and bridge-control fields at lines 95905-96084.
- `BIFPLR4_2_PMI_*` power-management capability and status/control fields at lines 96086-96124.
- `BIFPLR4_2_PCIE_CAP`, device capability/control/status, link capability/control/status, slot, root, and second-generation PCIe capability fields at lines 96125-96447.
- `BIFPLR4_2_MSI_*`, `SSID_*`, `MSI_MAP_*`, vendor-specific capability, and virtual-channel capability/resource fields at lines 96448-96606.
- PCIe advanced error reporting fields, including uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, header logs, root error command/status, and error source ID at lines 96620-96823.
- PCIe secondary capability and per-lane equalization controls for lanes 0-15 at lines 96836-97000.
- ACS, multicast, L1 PM substates, DPC, root-port PIO, and ESM fields at lines 97001-97716.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order. That order mirrors PCI/PCIe configuration-space layout and extended capability sequencing:

1. Tail of the previous `BIFPLR3_2` DPC/root-port PIO/ESM capability block.
2. Start of the `BIFPLR4_2` address block and conventional PCI bridge header fields.
3. PCI PM capability, PCIe capability, MSI/SSID/MSI-map and vendor-specific capabilities.
4. PCIe virtual channel, device serial number, advanced error reporting, secondary capability, ACS, multicast, L1 PM substates, DPC, root-port PIO, and ESM capability blocks.

Any runtime behavior comes from external code that includes this header and applies the masks/shifts to hardware register values. The header itself is passive compile-time metadata.

## State and Data Model

The state represented here is hardware register state, not software state. The constants describe how callers should interpret or modify NBIO PCIe configuration register bits.

Important state categories visible in the chunk:

- PCI command/status state: I/O, memory, bus mastering, SERR, parity response, interrupt disable, device status, secondary status, bridge reset, and bridge windows.
- Power management state: PME support/enables/status, power state, data select/scale, auxiliary current, B2/B3 support, and bus power enable.
- PCIe device/link/slot/root state: payload size, read request size, relaxed ordering, no-snoop, error reporting enables, link width/speed/training, ASPM and clock management, slot events, root error routing, and capability version/type fields.
- Interrupt and identity state: MSI enable/count/address/data fields, subsystem IDs, MSI map enable/fixed/type/address fields, and device serial number fields.
- Error-reporting state: AER uncorrectable/correctable status, masks, severities, ECRC controls, first error pointer, root error command/status, error source ID, TLP header logs, and TLP prefix logs.
- Link tuning state: lane error status and per-lane equalization presets/hints for lanes 0-15.
- Isolation and routing state: ACS source validation, translation blocking, peer-to-peer redirect, upstream forwarding, egress control, and direct translated P2P fields.
- Multicast state: multicast group count/enable, base addresses, receive/block masks, untranslated block masks, and overlay BAR fields.
- Low-power substates: L1.1/L1.2 capability and enable bits, common-mode restore time, T_POWER_ON scale/value, and LTR L1.2 threshold fields.
- DPC and root-port PIO state: DPC trigger/control/status/source ID and root-port PIO status, mask, severity, sys-error, exception, header logs, implementation-specific log, and prefix logs.
- ESM capability state: ESM capability list/header/status/control and speed-bin capability bitmaps.

The `BIFPLR4_2_PCIE_ESM_CAP_1` through `CAP_7` macros are dense bitmaps where each bit represents support for a 0.1 GT/s-like speed bin naming convention from `8P0G` upward. The chunk ends before the `CAP_7` mask block is complete.

## Dependencies

This chunk depends only on the C preprocessor and its include context. It has no local `#include` directives and introduces no type dependencies.

External dependencies are implied:

- Register address definitions for matching `BIFPLR3_2_*` and `BIFPLR4_2_*` registers must exist elsewhere, likely in the paired `nbio_7_0_offset.h` or adjacent generated AMD ASIC register headers.
- Callers must use AMDGPU register read/write helpers and field helpers correctly. These macros do not encode access width, access permissions, reset values, write-one-to-clear semantics, or side effects.
- Consumers need PCI/PCIe capability semantics to interpret fields such as AER, ACS, DPC, VC, MSI, L1 PM substates, and ESM.

The line range is internally consistent with the wider generated naming scheme but is not standalone: it starts and ends mid-logical block.

## Risks and Edge Cases

- The chunk starts at line 95338 in the middle of `BIFPLR3_2_PCIE_DPC_STATUS`; the corresponding `DPC_TRIGGER_STATUS`, `DPC_TRIGGER_REASON`, and other shift/mask definitions are in an earlier chunk.
- The chunk ends at line 97716 after only the first two `BIFPLR4_2_PCIE_ESM_CAP_7` mask definitions. Remaining `CAP_7` masks and any following registers are in a later chunk.
- Because these are raw constants, incorrect use by callers can silently corrupt register fields. Multi-bit fields require both masking and shifting; single-bit fields still need proper write semantics from the hardware documentation.
- Some macro names intentionally include repeated words, for example `BIFPLR4_2_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because the register is itself a mask register and the field name ends in `_MASK`. This is awkward but consistent with generated register headers; ad hoc cleanup could break existing users.
- Many status fields may be sticky or write-one-to-clear in hardware, but that semantic is not represented here. Callers must not infer clear behavior from the presence of a `_STATUS_MASK` macro.
- Constants use `L` suffixes. On common kernel targets this is expected, but users should avoid assumptions about signedness beyond the established AMD register macro conventions.
- The address block name `nbio_pcie0_bifplr4_cfgdecp` suggests a specific PCIe/BIFPLR instance. Copying `BIFPLR4_2` masks to other BIFPLR instances is only safe when the corresponding register layout is identical.
- Generated headers can contain duplicate layouts across instances. Manual edits risk desynchronizing masks among `BIFPLR3_2`, `BIFPLR4_2`, and nearby instance blocks.

## Unresolved Cross-Chunk References

- Earlier chunk context is needed for the beginning of `BIFPLR3_2_PCIE_DPC_STATUS`; this chunk only includes the final `RP_PIO_FIRST_ERROR_POINTER_MASK` line before moving into `BIFPLR3_2_PCIE_DPC_ERROR_SOURCE_ID`.
- Earlier chunks likely contain the start of the `BIFPLR3_2` PCI/PCIe config block and address-block marker, plus address offset definitions in a separate header.
- Later chunk context is needed for the rest of `BIFPLR4_2_PCIE_ESM_CAP_7`; only shifts through `ESM_28P0G` and masks for `ESM_25P0G` and `ESM_25P1G` are visible here.
- Later chunks may define additional `BIFPLR4_2` ESM capability masks/registers or transition to another address block.
- Consumers and access semantics must be resolved from implementation files using these macros and from the paired offset/header definitions; no read/write paths are visible in this chunk.


### chunk_84938ece24df_0041 lines 97717-100120

# Chunk Research: chunk_84938ece24df_0041

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 97717-100120

## Scope

This chunk is part of the generated AMD NBIO 7.0 `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, enums, runtime branches, storage definitions, or direct register accesses in this range.

The visible range starts inside `BIFPLR4_2_PCIE_ESM_CAP_7`, containing only tail masks for ESM speed fields `ESM_25P2G` through `ESM_28P0G`. It then covers the full `// addressBlock: nbio_pcie0_bifplr5_cfgdecp` macro section, from `BIFPLR5_2_VENDOR_ID` through `BIFPLR5_2_PCIE_ESM_CAP_7`. It enters the next `// addressBlock: nbio_pcie0_bifplr6_cfgdecp` section and continues from `BIFPLR6_2_VENDOR_ID` through the shift definitions for `BIFPLR6_2_LINK_STATUS2`.

Approximate visible macro counts in this line range:

- 1,079 `__SHIFT` macros.
- 1,102 `_MASK` macros.
- The mask/shift imbalance is caused by the chunk beginning with `BIFPLR4_2_PCIE_ESM_CAP_7` masks whose shifts are before line 97717, and ending with `BIFPLR6_2_LINK_STATUS2` shifts whose masks are after line 100120.

## APIs And Definitions

The API surface is the macro namespace consumed by AMDGPU NBIO/PCIe code and register helper macros. Each complete field normally has two compile-time constants:

- `REGISTER__FIELD__SHIFT`, giving the bit offset.
- `REGISTER__FIELD_MASK`, giving the already-positioned bit mask.

The `BIFPLR5_2` block exposes a complete PCI/PCIe root-port-like configuration decode surface:

- Standard PCI configuration fields: vendor/device IDs, command/status, revision/class/prog-if, cache line, latency, header/BIST, bus numbering, I/O windows, memory and prefetchable memory windows, capability pointer, interrupt line/pin, bridge control, and extended bridge control.
- Power management capability fields: PM capability list, PM capability attributes, and PM status/control fields such as PME, data select/scale, power state, and bridge-extension status.
- PCI Express capability fields: PCIe capability header, device/link/slot/root capabilities, controls, and status registers, plus second-generation capability/control/status registers such as `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot 2 fields.
- MSI and identity/mapping capabilities: MSI capability list/control/address/data fields, subsystem ID capability, MSI mapping capability, and MSI mapping address fields.
- Enhanced PCIe capabilities: vendor-specific capability/header/data fields, virtual channel capability and VC0/VC1 resource control/status fields, device serial number dwords, and Advanced Error Reporting fields.
- AER details: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- Secondary PCIe and link training details: secondary enhanced capability list, `PCIE_LINK_CNTL3`, lane error status, and per-lane equalization controls for lanes 0 through 15.
- Access Control Services, multicast, L1 PM substates, Downstream Port Containment, RP PIO status/mask/severity/syserror/exception fields, RP PIO logs, and ESM capability/control/status fields.
- ESM capability registers `BIFPLR5_2_PCIE_ESM_CAP_1` through `_7`, exposing many single-bit speed support masks from `ESM_0P0G` style names through `ESM_28P0G`.

The `BIFPLR6_2` block repeats the same generated register schema, but this chunk only includes its beginning: standard PCI configuration fields through bridge/PM/PCIe capability fields, ending in the shift list for `BIFPLR6_2_LINK_STATUS2`. The corresponding `BIFPLR6_2_LINK_STATUS2` masks and later `BIFPLR6_2` capabilities are outside this chunk.

## Control Flow

There is no executable control flow. The only ordering is generated textual ordering by address block and register:

- Tail of previous `BIFPLR4_2` ESM capability masks.
- Complete `nbio_pcie0_bifplr5_cfgdecp` address block.
- Beginning of `nbio_pcie0_bifplr6_cfgdecp` address block.

Runtime control flow lives in driver code that pairs these field constants with matching register address macros. That code is responsible for PCIe enumeration, bridge/window programming, link training, error handling, power management, interrupt/MSI setup, and capability traversal. This chunk only provides the bit positions and masks used by such code.

## State And Data Model

This chunk defines immutable compile-time constants. It does not allocate, initialize, or mutate C state.

The logical data model is a generated hardware register map:

- `BIFPLR4_2_PCIE_ESM_CAP_7` maps one-bit ESM speed-capability fields in a 32-bit capability word.
- `BIFPLR5_2_*` maps one PCIe configuration decode block with standard PCI config-space registers, PCIe capabilities, enhanced capabilities, error-reporting state, link/lane training state, containment/PIO state, and ESM speed capability state.
- `BIFPLR6_2_*` begins a sibling PCIe configuration decode block with the same field naming pattern as `BIFPLR5_2`.

The visible state classes include:

- PCI command/status state: access enables, bus mastering, parity/SERR handling, interrupt disable/status, abort/error status, and DEVSEL timing.
- Bridge aperture state: bus numbers, I/O base/limit, memory base/limit, prefetchable memory base/limit, and upper 32-bit aperture fields.
- PCIe device/link/slot/root state: payload/read-request sizes, error reporting enables, relax/no-snoop settings, link speed/width/training/clock/ASPM controls, slot hotplug/control/status bits, PME root status, and completion timeout/LTR/OBFF/atomic operation fields.
- Interrupt and identity state: MSI enable/multiple-message fields, 32/64-bit MSI address/data fields, subsystem vendor/device IDs, MSI mapping base address fields.
- Reliability and containment state: AER uncorrectable/correctable error bits, root error summary/source fields, DPC control/status/error source, and RP PIO decode status/mask/severity/syserror/exception/log fields.
- Link training detail state: lane error status and repeated lane equalization control fields for lanes 0-15 in `BIFPLR5_2`.
- ESM capability state: dense one-bit speed support maps split across `PCIE_ESM_CAP_1` through `_7`.

Access type, reset value, write-one-to-clear behavior, and hardware side effects are not encoded by these macros. Those semantics must be supplied by the register specification and consumers.

## Dependencies

This fragment has no local include or symbol dependencies beyond the C preprocessor and the surrounding header context. It is useful only with the rest of the generated AMD register-header set and AMDGPU register access infrastructure.

Practical dependencies include:

- Matching NBIO 7.0 register address/offset definitions for the same `BIFPLR4_2`, `BIFPLR5_2`, and `BIFPLR6_2` register names.
- AMDGPU/NBIO helper macros that combine register offsets with `*_SHIFT` and `*_MASK` constants for field extraction, insertion, and read-modify-write operations.
- PCI/PCIe core concepts and hardware register specifications for semantic details such as capability list layout, AER/DPC clear behavior, link training sequencing, MSI programming, and bridge aperture rules.
- Adjacent generated chunks for complete definitions of partial registers at this chunk's boundaries.

## Risks

- Boundary incompleteness: lines 97717-97745 contain only masks for `BIFPLR4_2_PCIE_ESM_CAP_7`; its comment, shifts, and first two masks are before this chunk.
- Boundary continuation: the chunk ends at `BIFPLR6_2_LINK_STATUS2__LINK_EQUALIZATION_REQUEST__SHIFT`; all corresponding `BIFPLR6_2_LINK_STATUS2` masks are after line 100120.
- Generated-name fragility: consumers rely on exact macro names. A typo in a long `BIFPLR*_2_PCIE_*` field name can compile-fail or, worse, select a different valid field if generated or concatenated incorrectly.
- Bitfield correctness risk: wrong shifts or masks would silently target the wrong hardware bits during PCIe setup, link training, error clearing, or capability programming.
- Access-semantics ambiguity: many names indicate status, interrupt, error, or clear-like behavior, but this header does not describe whether fields are read-only, write-one-to-clear, latched, posted, or side-effectful.
- Signedness/width sensitivity: many masks use `L` suffixes, including high-bit values such as `0x80000000L` and `0xFFF80000L`. Consumers should use established AMD bitfield helpers rather than ad hoc signed arithmetic.
- Repetition risk: `BIFPLR5_2` and `BIFPLR6_2` are near-duplicate generated blocks. Copy/paste or table-index mistakes in runtime users could apply a mask from the wrong BIFPLR instance.

## Unresolved Cross-Chunk References

- `BIFPLR4_2_PCIE_ESM_CAP_7` shifts and the masks for `ESM_25P0G` and `ESM_25P1G` are before line 97717.
- The rest of the `BIFPLR6_2_LINK_STATUS2` definition, starting with `CUR_DEEMPHASIS_LEVEL_MASK`, is after line 100120.
- The remainder of the `BIFPLR6_2` address block after `LINK_STATUS2` is outside this chunk and should mirror later PCIe/MSI/enhanced-capability sections visible for `BIFPLR5_2`.
- Register offsets, access permissions, reset values, and field-level hardware behavior are not visible in this `*_sh_mask.h` range and must be resolved from paired generated offset headers, register specs, or AMDGPU NBIO/PCIe implementation code.
- Runtime consumers of these macros are not visible here; any control-flow descriptions above are inferred from PCIe field names and generated AMD register-header conventions.


### chunk_e14a6f8d27f6_0042 lines 100121-102528

# Chunk Research: chunk_e14a6f8d27f6_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 100121-102528

## Scope

This chunk is a generated-style register shift/mask slice for NBIO 7.0 PCIe/NBIO configuration fields. It contains only C preprocessor `#define` constants and section comments; there are no functions, structs, enums, inline helpers, executable statements, or include-guard transitions in this line range.

The visible range starts inside the `BIFPLR6_2_LINK_STATUS2` field definitions, continues through the tail of the `BIFPLR6_2` PCIe capability/register field set, defines a small `NB_PCIEDUMMY1_2` dummy PCI configuration block, and then begins the `BIF_CFG_DEV0_RC2` root-complex configuration field set. The chunk ends in the middle of `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`, after the upstream TX preset shift and before the remaining lane 11 fields and masks.

Within the requested range there are 2,161 `#define` lines: 1,079 `__SHIFT` definitions, 1,082 `_MASK` definitions, and 242 visible register/comment groups. By prefix, the chunk contributes 1,192 `BIFPLR6_2_*` definitions, 18 `NB_PCIEDUMMY1_2_*` definitions, and 951 `BIF_CFG_DEV0_RC2_*` definitions.

## APIs And Data Defined

The API surface is the macro namespace exported by this header. Each register field is represented by paired constants:

- `...__FIELD__SHIFT` gives the low bit position for a field.
- `...__FIELD_MASK` gives the already-positioned bit mask for that field.

The `BIFPLR6_2` part covers PCIe capability and extended-capability fields for one PLR/root-port-like function. Visible groups include MSI and MSI mapping, subsystem ID, vendor-specific capability headers, virtual channel capability/control/status, device serial number, Advanced Error Reporting status/mask/severity/control/logging, root error reporting, PCIe secondary capability, link equalization, ACS, multicast, L1 PM substate, DPC, RP PIO status/mask/severity/system-error/exception/logs, and ESM data-rate capability fields.

The `BIFPLR6_2_PCIE_ESM_CAP_1` through `BIFPLR6_2_PCIE_ESM_CAP_7` macros are dense bitmaps of supported Enhanced Speed Mode rates. They enumerate rates from `ESM_8P0G` through `ESM_28P0G`, assigning one bit per rate step across seven capability registers. These are pure capability bits, not logic for negotiating the speed.

The `NB_PCIEDUMMY1_2` block exposes basic PCI config fields for a dummy NB PCIe device: vendor/device ID, command/status, revision/class code, header type/device type, and a write-oriented header type device-type bit.

The `BIF_CFG_DEV0_RC2` block begins a PCIe root-complex config-space field map. Visible groups include standard PCI header fields, bridge bus numbering, IO/memory/prefetchable windows, interrupt and bridge control fields, PM capability/status, PCIe capability, device/link/slot/root capability and control/status fields, MSI/SSID/MSI-map/vendor-specific definitions, VC resource fields, AER fields, secondary PCIe link equalization controls, lane error status, and lane equalization control registers from lane 0 through the beginning of lane 11.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is preprocessor symbol substitution when consumers include `nbio_7_0_sh_mask.h`.

Typical consuming flow is indirect:

1. NBIO or PCIe driver code includes generated NBIO register offset and shift/mask headers.
2. Code reads a 16-bit or 32-bit PCIe/NBIO register value through MMIO, config-space, or generated register-access helpers.
3. The `_MASK` constants isolate fields and the `__SHIFT` constants align extracted values or prepare write values.
4. Register-update helpers combine masks, shifts, and offsets from companion headers to change hardware state.

Because this chunk has no functions, it does not branch, loop, allocate memory, or call into other code. Its effect on control flow is through correctness of hardware field descriptions: if a mask or shift is wrong, later driver decisions about link state, errors, power management, interrupts, routing, or equalization may be based on the wrong bits.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines compile-time constants that describe hardware state layout.

State represented by these macros includes:

- PCIe link training and equalization status/control, including per-lane presets and lane error bits.
- MSI and MSI-map address/control fields.
- PCI bridge/root-complex command, status, bus number, memory window, IO window, interrupt, and bridge-control fields.
- PCIe PM and L1 substate capability/control fields.
- Advanced Error Reporting uncorrectable/correctable status, masks, severities, header logs, prefix logs, root error command/status, and error source IDs.
- ACS, multicast, DPC, RP PIO, and ESM capability/control/status fields.
- Virtual channel capability/control/resource mapping and negotiation status.

The constants model hardware and firmware-visible state, but this header does not determine reset values, access permissions, write-one-to-clear behavior, or side effects. Those semantics must come from the register database, hardware documentation, or consuming driver code.

## Dependencies

This chunk depends on the surrounding generated header namespace. It assumes the rest of `nbio_7_0_sh_mask.h` defines adjacent NBIO register fields with the same naming convention and that companion offset/address headers define the corresponding register addresses.

The visible macros are likely consumed through AMDGPU NBIO/PCIe register helper patterns that combine a register offset macro with a field mask and shift macro. The local `rg` check for representative symbols found no direct uses outside this header under `sources/linux/drivers/gpu/drm/amd`, so these names may be included for generated-map completeness, token-pasted access patterns, or external/downstream consumers not visible in direct text search.

Important external dependencies not present in this chunk include:

- Matching register offset definitions for `BIFPLR6_2_*`, `NB_PCIEDUMMY1_2_*`, and `BIF_CFG_DEV0_RC2_*`.
- NBIO register access helpers/macros that apply masks and shifts.
- PCIe configuration and AER/DPC/ACS/VC/PM code that gives semantic meaning to the fields.
- The hardware register source database used to generate this header.

## Risks And Invariants

The primary invariant is bit-exact hardware contract fidelity. A one-bit shift or mask error can silently corrupt PCIe capability reporting, link setup, AER/DPC handling, interrupt routing, bridge-window programming, or per-lane equalization data.

Macro names are part of the API. Token-pasting consumers require exact prefixes, register names, field names, and suffixes. Renaming a field while preserving the numeric value can still break builds.

The generated naming pattern is regular but not completely uniform. For example, many status/mask/severity registers repeat the same field layout under different register names, while some fields intentionally contain repeated words such as `..._MASK__..._MASK` because the hardware field itself is named as a mask. Automated cleanup should not collapse these names.

The `BIFPLR6_2` and `BIF_CFG_DEV0_RC2` sections describe similar PCIe concepts but are distinct register namespaces. Copying masks between them can compile while targeting the wrong hardware function. One visible difference is `BIFPLR6_2_PCIE_LINK_CNTL3`, which includes `ENABLE_LOWER_SKP_OS_GEN` bits and a high reserved mask, while `BIF_CFG_DEV0_RC2_PCIE_LINK_CNTL3` in this chunk only exposes `PERFORM_EQUALIZATION`, `LINK_EQUALIZATION_REQ_INT_EN`, and a broad reserved field.

Reserved masks are exported in several groups. Consumers should avoid writing arbitrary values into reserved bits unless the existing driver pattern or hardware documentation says they are safe.

The line range ends mid-register group at `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`. Any local validation that expects every visible shift to have its visible mask in the same chunk must account for the next chunk.

## Unresolved Cross-Chunk References

- Lines before 100121 contain the start of `BIFPLR6_2_LINK_STATUS2` and earlier `BIFPLR6_2` PCIe capability fields.
- Lines after 102528 contain the rest of `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`, later lane equalization controls, and the remaining `BIF_CFG_DEV0_RC2`/subsequent NBIO field definitions.
- The corresponding offset header and base-address definitions are outside this chunk, so absolute register addresses cannot be resolved here.
- Runtime code that reads, writes, clears, or interprets these fields is outside this chunk; access width, locking, ordering, and side-effect semantics are not visible.
- The authoritative generated-register source is not present, so this chunk cannot independently prove whether every reserved bit, ESM rate, or PCIe capability bit matches the ASIC specification.


### chunk_dc5c2749ae19_0043 lines 102529-104963

# Chunk Research: chunk_dc5c2749ae19_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 102529-104963

## Scope

This chunk is a generated AMD NBIO 7.0 shift/mask header slice. It contains only C preprocessor register-field constants and register-name/address-block comments; there are no functions, structs, enums, conditionals, loops, storage definitions, or executable statements.

The range starts in the middle of `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`, after some of that register's shift definitions and before its masks. It then completes the visible tail of the `DEV0_RC2` PCIe secondary/ACS area, covers the full visible `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` address block for `BIF_CFG_DEV1_RC2_*`, and starts the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block for `BIF_CFG_DEV0_EPF0_3_*`. The requested range ends inside `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS`: the final visible line is the `STOPPED_MASK`, while `PRG_RESPONSE_PASID_REQUIRED_MASK` and following PRI/PASID registers continue after this chunk.

Within this requested window there are 2,148 `#define` lines and 281 visible `//BIF_CFG...` register comments, plus two visible address-block comments. Definitions follow the generated naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; the chunk defines bit positions and bit masks, not register offsets, reset values, or access helpers.

## APIs And Data Defined

The public API surface is the preprocessor macro namespace exported by `nbio_7_0_sh_mask.h`. Consumers include the header and refer to exact macro tokens for NBIO PCI/PCIe configuration-space register fields.

Visible `DEV0_RC2` tail:

- Completes lane equalization metadata for lanes 11-15, with fields for downstream/upstream TX preset, downstream/upstream RX preset hint, and reserved bit 15. Complete lane entries use shifts `0x0`, `0x4`, `0x8`, `0xc`, `0xf` with masks `0x000F`, `0x0070`, `0x0F00`, `0x7000`, `0x8000`.
- Defines ACS enhanced capability list, ACS capability, and ACS control fields for source validation, translation blocking, peer-to-peer redirect/egress behavior, upstream forwarding, direct translated P2P, and egress vector size.

Visible `DEV1_RC2` root/bridge configuration block:

- Standard PCI config identity/class/header fields: vendor/device IDs, command/status, revision/program/sub/base class, cache-line/latency/header/BIST, BAR1, bridge bus numbering, IO/memory/prefetchable windows, capability pointer, interrupt line/pin, bridge control, and external bridge control.
- Power-management capability fields: PMI capability list, PM capability bits, and PM status/control fields such as power state, PME enable/status, data select/scale, bus power enable, and no-soft-reset.
- PCIe capability fields: capability list/header, device capability/control/status, link capability/control/status, slot/root capability/control/status, and the PCIe Capability 2 generation fields for atomic operations, completion timeout, ARI, IDO, LTR, OBFF, end-to-end TLP prefixes, and link equalization/status.
- Interrupt capabilities: MSI capability list/control/address/data, 64-bit data, SSID capability, MSI map capability and address fields.
- Extended PCIe capabilities: vendor-specific capability/header/scratch registers, virtual channel capability/control/status and VC0/VC1 resources, device serial number, Advanced Error Reporting status/mask/severity/control/header logs/root error fields/TLP prefix logs, secondary PCIe extended capability, lane error status, per-lane equalization controls for lanes 0-15, and ACS list/capability/control fields.

Visible `DEV0_EPF0_3` endpoint-function configuration block:

- Standard endpoint PCI config fields: vendor/device IDs, command/status, revision/class fields, cache-line/latency/header/BIST, BAR1-BAR6, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability list.
- Endpoint PM and PCIe fields: PM capability/status/control; PCIe capability list/header; device/link capability/control/status; PCIe capability 2 fields for timeout, ARI, atomic operations, IDO, LTR, OBFF, TPH completion, and TLP prefix behavior.
- MSI/MSI-X fields: MSI capability/control/address/data/mask/pending variants, MSI-X capability/control/table/PBA fields.
- Endpoint extended PCIe capability fields: vendor-specific capability/header/scratch, VC capability and VC0/VC1 resources, device serial number, AER status/mask/severity/control/header logs/TLP prefix logs, BAR enhanced capability and BAR1-BAR6 size/index controls, power-budgeting registers, DPA capability/status/control and substate power allocation registers, secondary PCIe extended capability, link control 3, lane error status, lane 0-15 equalization controls, ACS, ATS, and PRI page-request list/control/status fields through the partial page-request status register.

## Control Flow

There is no runtime control flow in this chunk. Its behavior is compile-time substitution:

1. AMDGPU/NBIO code includes `nbio_7_0_sh_mask.h` together with companion NBIO 7.0 register address/default headers.
2. Driver code selects a register address from another generated header or from a register table.
3. Register access helpers combine a field value with the matching `__SHIFT` and `_MASK` macros to pack writes, preserve unrelated bits, or decode reads.
4. Hardware-visible behavior occurs only in the external MMIO/SMN/config-space access path; this header itself performs no reads or writes.

In-tree includes visible outside this chunk are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.

## State And Data Effects

- The chunk defines no mutable C state and has no direct side effects.
- The constants describe hardware register bit layout for NBIO 7.0 PCIe root-complex and endpoint-function configuration registers.
- Consumer writes using these macros can affect PCI command enables, bus-mastering, memory/IO decode, bridge windows, interrupt enables, power-management state, PCIe link control, completion timeout behavior, FLR initiation, atomic operation routing, ARI/LTR/OBFF/IDO controls, MSI/MSI-X setup, AER masks/severity/reporting, VC resource configuration, BAR sizing controls, DPA substates, lane equalization presets, ACS isolation behavior, ATS enablement, and PRI page-request control.
- Consumer reads using these macros can decode PCI status/error bits, class/header information, link speed/width/training/status, slot/root status, MSI/MSI-X capability state, AER status/logging, lane error/equalization state, ACS/ATS/PRI capabilities, and endpoint BAR/DPA capability fields.
- Reserved fields are represented explicitly where the generated register database exposes them. These entries preserve bit layout but do not imply those bits are safe for software to set.

## Dependencies

- `nbio_7_0_sh_mask.h` supplies the surrounding include guard and the rest of the generated NBIO 7.0 field namespace outside this line range.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h` contains matching default-value macros for the same visible address blocks, including `smnBIF_CFG_DEV1_RC2_*_DEFAULT` and `smnBIF_CFG_DEV0_EPF0_3_*_DEFAULT`.
- Other companion NBIO 7.0 headers in the same directory, such as `nbio_7_0_offset.h` and `nbio_7_0_smn.h`, are needed to resolve actual register addresses or address-space details where available.
- Runtime access depends on AMDGPU/NBIO register helpers, SMN/MMIO/config-space access conventions, and higher-level initialization/error-handling paths outside this generated header.
- The register comments show address-block boundaries, but this chunk alone does not define C objects for those blocks; the comments are metadata for generated naming organization.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask compiles cleanly but can route data to the wrong PCIe configuration bit, potentially changing link behavior, interrupt delivery, error reporting, address decoding, isolation, or IOMMU-related capabilities.
- Macro token names are ABI-like for generated driver code. Renaming a register, field, device/function prefix, or suffix can break token-pasting consumers even when the numeric literal is unchanged.
- The chunk starts mid-register at `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`; local validators will see orphan masks and late shift fields unless they include the previous chunk.
- The chunk ends mid-register at `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS`; local validators will not see `PRG_RESPONSE_PASID_REQUIRED_MASK` in this range.
- Repetition across lanes 0-15 and across `DEV0_RC2`, `DEV1_RC2`, and `DEV0_EPF0_3` namespaces is intentional generated hardware metadata, not duplicate dead code.
- Some masks are 16-bit PCI config fields while many endpoint/root-complex fields use 32-bit masks. Consumers must use the correct register width and read-modify-write discipline from the surrounding access layer.
- Capability list `NEXT_PTR` fields and enhanced-capability headers describe hardware capability chaining, but this chunk cannot prove the actual runtime capability order without the companion address/default data and device-specific programming model.
- Security-sensitive fields appear here, especially ACS, ATS, PASID-adjacent PRI, peer-to-peer redirect, and translation-blocking controls. Misprogramming them can affect DMA isolation or address translation behavior even though this header only exposes constants.

## Unresolved Cross-Chunk References

- Lines before 102529 contain the comment and earlier shift definitions for `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`, plus earlier `DEV0_RC2` PCIe capability/register groups.
- Lines after 104963 complete `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS` and continue with outstanding page request capacity/allocation, PASID enhanced capability/capability/control, and likely later endpoint-function register metadata.
- Actual register offsets, SMN addresses, reset/default values, access permissions, and side-effect behavior are outside this shift/mask slice.
- Runtime users of most individual `BIF_CFG_DEV1_RC2_*` and `BIF_CFG_DEV0_EPF0_3_*` field macros are not visible in this chunk; the report can identify the hardware field surface but not every call path that programs it.
- The relationship between `DEV1_RC2` root-complex capability defaults and the endpoint `DEV0_EPF0_3` capability chain requires companion generated headers and NBIO initialization code outside this local range.


### chunk_65a64c813987_0044 lines 104964-107428

# Chunk Research: chunk_65a64c813987_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 104964-107428

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,079 `#define` entries plus generated register comments. The macro API follows the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit index, and `REGISTER__FIELD_MASK` gives the packed mask. These constants are intended to be paired with matching register address definitions from `nbio_7_0_offset.h` and, where relevant, reset values from `nbio_7_0_default.h`.

## APIs And Data Defined

The visible API is compile-time bitfield metadata for NBIF/BIF PCI configuration-space registers under device 0 endpoint-function blocks:

- The chunk starts inside the tail of `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS`, then covers the remainder of the EPF0_3 PCIe advanced-capability tail. This includes outstanding Page Request Interface capacity/allocation, PASID capability/control, TPH requester capability/control, multicasting capability/control/address/block fields, LTR, ARI, SR-IOV capability/control/status/VF layout fields, and AMD GPU IOV vendor-specific capability fields.
- `BIF_CFG_DEV0_EPF0_3_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` defines the GPU IOV vendor-specific layout for SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/VCE command completion and hang/FLR/VM-busy events, a soft PF FLR bit, HVVM mailbox DW0-DW2 fields, context metadata, total frame-buffer accounting, per-VF frame-buffer size/offset entries for VF0 through VF15, and UVD/VCE/GFX scheduler payload words DW0 through DW8.
- At line 105520 the chunk opens address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` and defines a broad EPF1_2 PCI config header and extended-capability map. This includes standard PCI header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/cache/latency/header/BIST, BAR1-BAR6, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min/max latency), vendor capability, power-management capability/status-control, PCIe capability blocks, MSI/MSI-X, VSEC scratch fields, VC resources, device serial number, AER, BAR enhanced capability, power budgeting, DPA, secondary PCIe capability/lane equalization, ACS, ATS, PRI, PASID, TPH, MC, LTR, ARI, SR-IOV, and GPU IOV vendor-specific fields.
- The EPF1_2 PCIe capability block exposes device and link fields such as payload size, phantom functions, extended tags, L0s/L1/link bandwidth, slot clock, link training, target speed, equalization phase status, lane error status, and per-lane equalization control for lanes 0-15.
- The EPF1_2 AER block defines uncorrectable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic-op egress blocked, and TLP prefix blocked. It also defines correctable status/mask bits, advanced error capability/control, header log DW0-DW3, and TLP prefix log DW0-DW3.
- At line 107260 the chunk starts address block `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` and defines the EPF2_2 standard PCI header prefix through the first mask of `PMI_STATUS_CNTL`. This visible EPF2 section covers vendor/device IDs, command/status, revision/class fields, BAR1-BAR6, subsystem/ROM/capability/interrupt/min-max latency fields, vendor capability, adapter ID write alias, PMI capability list, PMI capability, and the beginning of PMI status/control.

Several families are deliberately repeated by endpoint function or instance number. The EPF0_3 and EPF1_2 GPU IOV sections have matching VF0-VF15 frame-buffer fields and UVDSCH/VCESCH/GFXSCH DW0-DW8 payload words. EPF1_2 lane equalization is repeated for lanes 0-15. EPF1_2 and EPF2_2 standard PCI header fields share the same bit layouts under different register prefixes.

## Control Flow

There is no runtime control flow in this chunk. The visible constants affect control flow indirectly when driver code uses field helpers or manual mask/shift expressions to construct values for PCI config, extended-capability, SR-IOV, IOMMU/ATS/PRI/PASID, error-reporting, and GPU virtualization registers.

Typical consuming flow:

1. NBIO 7.0 consumers include `nbio_7_0_offset.h` for register addresses and `nbio_7_0_sh_mask.h` for field metadata.
2. Code uses token-pasting helpers such as `REG_SET_FIELD` or `REG_GET_FIELD`, or equivalent mask/shift expressions, with the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
3. The resulting bit patterns are written through MMIO/SMN/config-space access paths or decoded from hardware state.

The chunk itself cannot branch, allocate, or call anything. Its control significance is that it describes which bits control PCIe capabilities, VF enablement, mailbox status, AER reporting, and endpoint link/resource features.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. It describes externally mutable hardware/configuration state:

- PCI command/status fields can enable I/O, memory, bus mastering, SERR, interrupts, and expose parity/abort/error status.
- Power-management fields describe D-state, PME, bus-power, data-select/scale, and reset behavior.
- PCIe device/link fields describe payload and request sizes, relaxed ordering, no-snoop, error reporting enables, link speed/width/training state, target link speed, ASPM/L1 behavior, and equalization state.
- MSI/MSI-X fields describe interrupt message control, mask/pending state, table/PBA BAR indicator and offsets.
- VC, ACS, ATS, PRI, PASID, TPH, LTR, ARI, MC, SR-IOV, and BAR enhanced-capability fields describe traffic classes, peer-to-peer isolation, address translation, page requests, PASID enablement, TPH steering, latency tolerance, alternative routing, multicast, VF layout, VF BARs, and migration state.
- GPU IOV vendor-specific fields describe VF shadow state, PF/VF mailbox handshake bits, interrupt causes/enables for engine events, soft PF FLR, per-VF frame-buffer accounting, and scheduler data words.

Because this is compile-time data, local memory corruption is not a failure mode. Incorrect values or names would instead misprogram hardware fields or make token-pasting consumers fail to compile.

## Dependencies

- Direct include users in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`, each including both NBIO 7.0 offset and shift/mask headers. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c` includes the matching offset header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` supplies the corresponding `mm...`, `ix...`, or `smn...` address constants. This chunk only supplies field positions and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h` supplies default values for many registers in this range, including the EPF0_3/EPF1_2 GPU IOV and EPF1_2 PCIe capability registers.
- Common AMDGPU register helpers depend on exact macro spelling. Token-pasting calls require `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names to match the register and field tokens used by consumers.
- The PCIe concepts represented here also depend on kernel PCI/SR-IOV/IOMMU-level semantics, but this header does not include or call those APIs.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can enable the wrong PCIe capability, hide or expose the wrong error status, corrupt VF resource accounting, or break mailbox handshakes.
- Macro names are part of the API. Renaming a register prefix, field token, endpoint suffix, or instance number can break token-pasting consumers even if the numeric value remains unchanged.
- Repeated layouts must remain aligned. VF0-VF15 frame-buffer fields, HVVM mailbox per-VF ack/valid bits, scheduler DW0-DW8 fields, BAR1-BAR6 fields, VC0/VC1 resources, and lane 0-15 equalization fields are copy-patterned and easy to misalign.
- Full-width masks such as `0xFFFFFFFFL` represent payload registers, base addresses, logs, scratch fields, and allocation/capacity values. Consumers must not assume every macro describes a narrow field.
- Several generated field names embed spelling from the hardware source, for example `TPH_REQR_EXTND_TPH_REQR_SUPPORED`; consumers may rely on that exact spelling.
- The slice starts and ends in the middle of register definitions. Completeness checks must account for boundary lines outside this requested chunk.
- This file is generated-style hardware contract data. Manual edits risk diverging from the authoritative register database and from matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before 104964 contain the beginning of `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS`, including its comment and earlier shift/mask definitions. This chunk starts only at `PRG_RESPONSE_PASID_REQUIRED_MASK`.
- The full `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block and earlier EPF0_3 PCIe capability definitions are outside this chunk.
- Lines after 107428 complete `BIF_CFG_DEV0_EPF2_2_PMI_STATUS_CNTL`, adding the remaining masks for `NO_SOFT_RESET`, `PME_EN`, `DATA_SELECT`, `DATA_SCALE`, `PME_STATUS`, `B2_B3_SUPPORT`, `BUS_PWR_EN`, and `PMI_DATA`, then continue through the rest of the EPF2_2 PCIe capability map.
- The actual register addresses, base-index values, and default/reset values are outside this chunk in `nbio_7_0_offset.h` and `nbio_7_0_default.h`; they are needed to map these bitfields to concrete MMIO/config-space locations and reset behavior.
- Runtime programming paths for SR-IOV, ATS/PRI/PASID, AER, MSI/MSI-X, GPU IOV mailbox, and VF frame-buffer allocation are not visible in this header slice. The specific macros in this chunk appear primarily as generated contract data rather than directly referenced by name in the limited C-code search performed for this chunk.


### chunk_41d038fea2ca_0045 lines 107429-109888

# Chunk Research: chunk_41d038fea2ca_0045

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 107429-109888

## Scope

This chunk is part of a generated AMD NBIO 7.0 register field mask header. It contains C preprocessor definitions only; there are no functions, structs, inline helpers, branches, loops, allocations, or runtime side effects in this line range.

The exposed API is the register-field macro convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a named hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

These macros are meant to be paired with the matching NBIO register address/default headers and consumed by AMDGPU code that reads, writes, packs, or tests PCIe/NBIO configuration-space fields.

## Visible Register Groups

### Tail of `BIF_CFG_DEV0_EPF2_2`, lines 107429-108175

The chunk starts in the middle of `BIF_CFG_DEV0_EPF2_2_PMI_STATUS_CNTL`: the visible lines include masks for `NO_SOFT_RESET`, `PME_EN`, `DATA_SELECT`, `DATA_SCALE`, `PME_STATUS`, `B2_B3_SUPPORT`, `BUS_PWR_EN`, and `PMI_DATA`, while the corresponding shifts and `POWER_STATE_MASK` are immediately before this chunk.

After that boundary, the EPF2 block defines field shifts and masks for standard and extended PCI configuration capabilities:

- PCI capability list and PCI Express capability fields: `SBRN`, `FLADJ`, `DBESL_DBESLD`, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS`.
- PCIe 2 capability/control/status fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, plus empty slot capability/control/status second-generation placeholders.
- MSI and MSI-X capability fields: capability list IDs/next pointers, MSI message control/address/data/mask/pending fields, 64-bit variants, MSI-X table and PBA fields.
- SATA capability and indexed-data-port fields: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, and `SATA_IDP_DATA`.
- Vendor-specific and advanced error reporting fields: vendor-specific enhanced capability headers/data, AER enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- PCIe BAR enhanced capability fields: BAR capability/control pairs for BAR1 through BAR6, including supported size, index, total number, and configured size.
- Power management extensions: power budget capability list, data select/data/capability, dynamic power allocation capability/status/control, DPA substate power allocation registers 0 through 7, ACS capability/control, and ARI capability/control.

### Complete `BIF_CFG_DEV0_EPF3_2`, lines 108176-109091

Line 108176 begins address block `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`. The visible EPF3 block is structurally complete in this chunk, covering a full endpoint-function PCI configuration image:

- Base PCI header fields: vendor/device IDs, command/status, revision and class code bytes, cache line, latency, header type, BIST, base address registers 1 through 6, adapter ID, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- Vendor and power-management capabilities: vendor capability list, adapter ID write view, PMI capability list, PMI capability, and PMI status/control.
- PCIe capability set: PCIe capability list/header, device/link capability, control, and status registers, including second-generation capability/control/status registers.
- MSI/MSI-X, SATA, vendor-specific, AER, BAR, power-budget, DPA, ACS, and ARI capability groups with the same field families as EPF2.

This repetition indicates the file is encoding near-identical PCIe configuration layouts for multiple endpoint functions. The macro prefix identifies the endpoint function, while the field names preserve PCIe capability semantics.

### Partial `BIF_CFG_DEV0_EPF4_2`, lines 109092-109888

Line 109092 begins address block `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`. The visible EPF4 section covers the start of another endpoint-function PCI configuration block:

- Base PCI header and capability fields through vendor/power management.
- PCIe capability, device/link capability/control/status, and second-generation PCIe control/status definitions.
- MSI/MSI-X, SATA, vendor-specific, AER, header log, TLP prefix log, BAR enhanced capability, BAR1 through BAR6 capability/control, and power budget enhanced capability/data-select/data fields.

The chunk ends inside `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA`. It includes shifts for `BASE_POWER`, `DATA_SCALE`, `PM_SUB_STATE`, `PM_STATE`, `TYPE`, and `POWER_RAIL`, and masks through `TYPE_MASK`. `POWER_RAIL_MASK` appears immediately after the requested range.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is external: driver code includes this generated header and uses the constants in register access paths, typically with read/modify/write helpers or bitfield extraction/packing idioms.

Within the file, ordering is declarative. Each register comment is followed by one or more `#define` entries for shifts and masks. The address-block comments mark generated hardware map sections rather than C scopes.

## State

The represented state is hardware/PCI configuration state, not software-owned memory state:

- Identity and enumeration state: vendor/device IDs, class code, revision, header type, capability pointers, BAR layout, ROM base address, and interrupt routing.
- Command/control state: PCI command bits, bus-mastering/memory-space enables, parity/SERR controls, power state controls, MSI/MSI-X enables, PCIe device/link controls, DPA controls, ACS controls, and ARI controls.
- Status and fault state: PCI status bits, device/link status, power-management status, AER uncorrectable/correctable error status, DPA status, and MSI pending bits.
- Capability-description state: PCIe device/link capabilities, BAR size support, power budget descriptors, DPA latency/power allocation data, ACS capability, and ARI capability.
- Log state: AER TLP header log and TLP prefix log registers expose full-width captured packet data fields.

The macros do not encode access semantics such as read-only, write-one-to-clear, sticky, hardware-owned, or reset-default behavior. Those meanings must come from the hardware spec, the matching default/offset headers, and call-site logic.

## Dependencies

- This header depends only on the C preprocessor and the outer include guard defined elsewhere in `nbio_7_0_sh_mask.h`.
- The field masks/shifts are normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` for register addresses and `nbio_7_0_default.h` for reset/default values.
- Runtime consumers are outside this chunk in AMDGPU/NBIO/PCIe code paths that program NBIO PCI configuration registers through SMN/MMIO accessors.
- The field names mirror PCI/PCIe capability concepts, so external interpretation depends on PCI Express capability definitions and AMD NBIO 7.0 hardware documentation.

## Risks

- This is generated hardware contract data. Editing a shift or mask can compile cleanly while causing incorrect register programming, broken PCIe enumeration, bad interrupt setup, or misreported capabilities.
- Chunk boundaries split register definitions. Processing this range alone gives incomplete definitions for `BIF_CFG_DEV0_EPF2_2_PMI_STATUS_CNTL` at the start and `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA` at the end.
- Several fields use high bits and `L`-suffixed constants, including full-width `0xFFFFFFFFL` logs and masks with bit 31 set. Consumers should preserve unsigned register-sized arithmetic and existing kernel bitfield patterns.
- Status, mask, severity, and control registers share similar names. Confusing AER status fields with AER mask/severity fields can alter error reporting behavior rather than merely observe it.
- PCIe capability fields are repeated across endpoint functions. Copy/paste or generated-prefix mistakes could configure the wrong endpoint function even when the field layout is otherwise valid.
- MSI/MSI-X, BAR, ACS, ARI, DPA, and power-budget fields affect interrupt routing, resource sizing, peer-to-peer isolation/forwarding, function grouping, and power management. Writes require correct hardware sequencing and function context.

## Unresolved Cross-Chunk References

- Lines before 107429 contain the `//BIF_CFG_DEV0_EPF2_2_PMI_STATUS_CNTL` comment, all shift definitions for that register, and `POWER_STATE_MASK`.
- Lines after 109888 contain `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA__POWER_RAIL_MASK` and the rest of the EPF4 DPA, ACS, and ARI capability definitions.
- Earlier chunks contain the beginning of the `BIF_CFG_DEV0_EPF2_2` endpoint-function block, including the base PCI header and earlier power-management capability fields.
- Later chunks continue EPF4 and likely subsequent endpoint-function/register blocks.
- Register addresses and defaults are not in this file chunk; they must be resolved from the matching NBIO 7.0 offset/default headers.
- The actual runtime paths that consume these macros are outside this generated mask header.


### chunk_df8ce08d9598_0046 lines 109889-112367

# Chunk Research: chunk_df8ce08d9598_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 109889-112367

## Scope

This chunk is a generated-style AMD NBIO 7.0 register shift/mask header slice. It contains only C preprocessor constants for hardware register bit fields. There are no functions, structs, enums, typedefs, variables, includes, executable statements, direct MMIO accesses, or runtime decisions in this range.

The visible API consists of macros using the standard generated naming forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk spans 2,479 source lines and contains 2,131 `#define` lines plus 342 register/address-block comments. It starts mid-register at the final visible mask for `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA__POWER_RAIL_MASK`, finishes the tail of endpoint function `EPF4`, covers complete generated field-mask blocks for `EPF5` and `EPF6`, and then covers the beginning of `EPF7` through the `//BIF_CFG_DEV0_EPF7_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` marker only.

## APIs And Data Defined

The public compile-time API is a flat macro namespace for PCI/PCIe configuration-space field extraction and insertion on `BIF_CFG_DEV0_EPF<n>_2_*` registers. The macro prefix identifies device 0, endpoint function number, and NBIO BIF CFG decode path; the suffix identifies the field shift or raw bit mask.

Visible macro families:

- `BIF_CFG_DEV0_EPF4_2_*` tail: completes the power-budget data field with `POWER_RAIL_MASK`, then defines the power-budget capability, Dynamic Power Allocation extended capability, DPA capability/status/control/substate power-allocation fields, ACS extended capability/cap/control fields, and ARI extended capability/cap/control fields for `EPF4`.
- `BIF_CFG_DEV0_EPF5_2_*`: a complete address block beginning at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`. It defines conventional PCI config header fields, PCI capability-list nodes, PCIe capability fields, MSI/MSI-X fields, SATA capability fields, vendor-specific extended capability fields, Advanced Error Reporting fields, BAR extended capability fields, power-budget fields, DPA fields, ACS fields, and ARI fields.
- `BIF_CFG_DEV0_EPF6_2_*`: another complete address block with the same generated layout as `EPF5`, under `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`.
- `BIF_CFG_DEV0_EPF7_2_*` beginning: starts at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` and defines the conventional PCI header, PM capability, USB/SATA-related capability markers, PCIe capability, MSI/MSI-X, SATA, and vendor-specific extended capability fields. The chunk ends at the AER extended capability marker before any AER field macros for `EPF7` are visible.

Major register groups and fields exposed for the complete `EPF5`/`EPF6` blocks include:

- PCI identity and command/status: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code bytes, cache-line size, latency timer, header type, BIST, six BARs, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and grant/latency bytes.
- Capability list records: vendor capability, PM capability, PCIe capability, MSI, MSI-X, SATA capability, vendor-specific extended capability, AER, BAR extended capability, power budget, DPA, ACS, and ARI capability headers with `CAP_ID`, `NEXT_PTR`, and where applicable `CAP_VER`.
- Power management: PM capability and status/control fields such as `POWER_STATE`, `PME_EN`, `DATA_SELECT`, `DATA_SCALE`, `PME_STATUS`, `B2_B3_SUPPORT`, `BUS_PWR_EN`, and `PMI_DATA`.
- PCIe device and link capability/control/status: payload size, read request size, relaxed ordering, extended tags, FLR, link speed/width, ASPM/RCB/common-clock/extended-sync controls, bandwidth management, equalization, Gen2/Gen3 capability/control/status, LTR, OBFF, atomic operation, ARI forwarding, IDO, and TLP prefix controls.
- Interrupt capabilities: MSI enable/multiple-message/64-bit/per-vector masking fields, MSI address/data/mask/pending fields, MSI-X table/PBA BIR and offset fields, MSI-X table size, function mask, and enable.
- Error reporting: AER uncorrectable status/mask/severity fields, correctable status/mask fields, first-error pointer, ECRC generation/check capability and enable bits, multiple header recording capability, TLP prefix log presence, header logs, and TLP prefix logs.
- Resource sizing and power extension fields: BAR1-BAR6 size supported/control fields, power-budget data selection/data/capability fields, DPA substate latency/allocation/status/control fields, ACS capability/control bits, and ARI capability/control bits.
- SATA and vendor-specific capability fields: SATA capability revision, BAR location/offset, IDP index/data, vendor-specific header length/revision/ID, and scratch registers.

## Control Flow

There is no runtime control flow in this chunk. It has no branches, loops, calls, returns, locking, polling, interrupt handling, or error paths.

The implied consuming flow is external:

1. AMDGPU/NBIO code includes this generated shift/mask header together with matching offset/default headers.
2. A caller selects the endpoint-function register address from a companion generated header or register table.
3. For reads, the caller masks the raw register value with a `_MASK` macro and shifts by the matching `__SHIFT` macro.
4. For writes, the caller shifts a field value by `__SHIFT`, constrains it with `_MASK`, and merges it into a register image before using an MMIO, config-space, or indirect BIF access helper defined elsewhere.

This file therefore controls bit placement for hardware register access but does not itself perform access or sequencing.

## State And Data Effects

The chunk defines no mutable software state and has no direct side effects. The represented state is hardware-visible PCI/PCIe configuration and extended-capability state for AMD NBIO 7.0 BIF endpoint functions.

State represented by the visible fields includes:

- PCI configuration identity, class, command, status, BAR, ROM BAR, subsystem, interrupt, and capability-pointer state.
- PCIe device/link negotiated capability and control state: payload, read request, link speed/width, ASPM, common clock, retraining, slot clock, equalization, LTR, OBFF, atomic operations, ARI, IDO, and TLP prefix behavior.
- Power-management state: PM capability/status/control, power-budget table selection/data, DPA capability, substate allocation, DPA status, and DPA control.
- Interrupt-delivery state: MSI/MSI-X capability control, MSI message address/data, mask/pending arrays, MSI-X table/PBA location, MSI-X function mask, and MSI-X enable.
- Error-reporting state: PCI legacy status bits plus AER uncorrectable/correctable status, masks, severity, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- Access-control and routing state: ACS capability/control bits and ARI function-group/next-function fields.
- Vendor/SATA auxiliary state: SATA capability, IDP index/data, vendor-specific extended capability metadata, and scratch registers.

Incorrect definitions here do not alter software state directly, but consumers trust these constants when accessing hardware. A bad shift or mask can silently read the wrong status bit, clear the wrong sticky error, program the wrong link/control field, or expose the wrong resource aperture while still compiling.

## Dependencies

- The surrounding header context, include guard, license, and earlier/later generated definitions are outside this line range.
- The constants are meaningful only with companion NBIO 7.0 generated register-address/default headers, such as `nbio_7_0_offset.h`, `nbio_7_0_default.h`, or related NBIO/BIF register headers in the same generated include tree.
- Runtime users depend on AMDGPU register access helpers and PCIe configuration handling code outside this file. This chunk provides bit positions and masks, not register offsets, access methods, locks, delays, polling rules, or error-clearing sequences.
- The macro naming convention is itself a dependency. Callers and generated helpers may use token pasting or exact names, so the full `BIF_CFG_DEV0_EPF<n>_2_<REGISTER>__<FIELD>` spelling is part of the API.
- Access semantics are external. The masks do not say whether a field is read-only, read/write, write-one-to-clear, sticky status, self-clearing command, reset-dependent, privileged, reserved, or unsafe on a given ASIC stepping.
- The repeated `EPF5` and `EPF6` layouts imply a generated per-function template, but validating identity with `EPF0`-`EPF4` and the remainder of `EPF7` requires adjacent chunks.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Every `__SHIFT` must match the low bit of the corresponding `_MASK`, and every mask width must match the hardware field width.
- Several field names contain words like `MASK`, `STATUS`, `CNTL`, `EN`, and `CLEAR`; consumers must distinguish field purpose from macro suffix. For example, an AER mask-register field named `DLP_ERR_MASK` still has both a shift macro and a raw mask macro.
- AER and PCI status fields are high risk because status, mask, severity, enable, clear, and logging fields are adjacent and visually similar. Read/modify/write code can accidentally clear or hide diagnostic state if it writes back stale status bits.
- MSI/MSI-X fields are interrupt-routing sensitive. Misprogramming message address/data, table/PBA offsets, function mask, or enable bits can break interrupts or route them incorrectly.
- BAR and ROM BAR masks cover address/resource configuration. Using the wrong endpoint-function prefix or BAR control field can size or expose the wrong aperture.
- PCIe link and device control fields can affect link training, ordering, payload sizing, completion timeout, atomic operations, LTR/OBFF, and FLR. Bad masks may surface as intermittent training failures, performance regressions, or reset hangs.
- ACS and ARI fields affect routing, isolation, and function enumeration. Incorrect values are especially risky in multi-function or virtualized configurations.
- Reserved fields are exposed in several registers, especially slot capability/status/control placeholders. Callers should avoid writing arbitrary reserved bits unless generated firmware sequences or hardware documentation explicitly require it.
- The line range is not aligned to complete register groups at either boundary, so local completeness checks must account for a partial first register and a terminal register marker with no following macros.

## Unresolved Cross-Chunk References

- Lines before 109889 contain the register marker and earlier shift/mask definitions for `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA`, including `BASE_POWER`, `DATA_SCALE`, `PM_SUB_STATE`, `PM_STATE`, `TYPE`, and the `POWER_RAIL__SHIFT` definition. This chunk only sees the final `POWER_RAIL_MASK`.
- Earlier chunks contain the rest of `BIF_CFG_DEV0_EPF4_2_*` and likely the complete `EPF0`-`EPF4` generated blocks. They are needed to compare the full endpoint-function template and identify any function-specific exceptions.
- Lines after 112367 contain the actual `BIF_CFG_DEV0_EPF7_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` shift/mask macros and the remainder of the `EPF7` AER, BAR, power-budget, DPA, ACS, and ARI definitions.
- Companion address/default headers are required to map these field masks to offsets and reset values. This chunk alone cannot identify MMIO/config offsets or default hardware values.
- Runtime call sites are outside this chunk. Hardware access ordering for FLR, link retraining, MSI/MSI-X enable, AER clearing, DPA programming, ACS/ARI changes, and BAR sizing must be resolved in AMDGPU NBIO/BIF code and hardware documentation.


### chunk_6fc388108463_0047 lines 112368-114824

# Chunk Research: chunk_6fc388108463_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 112368-114824

## Scope

This chunk is a generated-style C preprocessor register bitfield header slice for AMD NBIO 7.0 PCI configuration space. It contains no functions, types, storage definitions, or executable control flow. Its public surface is a large set of `#define` macros whose names encode:

- the PCI config address block/function, for example `BIF_CFG_DEV0_EPF7_2`, `BIF_CFG_DEV1_EPF0_2`, and `BIF_CFG_DEV1_EPF1_2`;
- the register name, for example `PCIE_UNCORR_ERR_STATUS`, `DEVICE_CNTL`, `MSIX_TABLE`, or `PCIE_ACS_CAP`;
- the field name;
- either `__SHIFT` or `_MASK`.

Consumers include this header to extract, test, compose, or update fields in memory-mapped or PCI configuration registers by pairing each field's shift and mask constants.

## APIs And Macro Groups

The visible API is entirely macro constants. Every field generally has a `<prefix>__<field>__SHIFT` macro and a matching `<prefix>__<field>_MASK` macro. Masks use `L`-suffixed integer literals and represent the field in its already-shifted register position.

The chunk begins in the middle of the `BIF_CFG_DEV0_EPF7_2` PCIe capability layout. Lines 112368-112755 finish the device 0 endpoint/function 7 advanced PCIe capability definitions:

- `PCIE_ADV_ERR_RPT_ENH_CAP_LIST` fields for enhanced capability `CAP_ID`, `CAP_VER`, and `NEXT_PTR`.
- Advanced error reporting status, mask, and severity fields for uncorrectable errors such as DLP, surprise-down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic op egress blocked, and TLP prefix blocked.
- Correctable error status and mask fields for receiver error, bad TLP/DLLP, replay rollover, replay timeout, advisory non-fatal error, internal correctable error, and header-log overflow.
- AER capability/control fields such as first error pointer, ECRC generation/check capability and enable bits, multi-header recording, and TLP prefix log presence.
- Header log and TLP prefix log registers, each exposing a full-width 32-bit payload field.
- PCIe BAR enhanced capability list and BAR1 through BAR6 capability/control fields for supported size, BAR index, total BAR count, and selected BAR size.
- Power budgeting enhanced capability, data select, data, and system allocation fields.
- Dynamic Power Allocation (DPA) enhanced capability fields, DPA capability/status/control fields, and substate power allocation slots 0-7.
- Access Control Services (ACS) enhanced capability, capability, and control fields.
- Alternative Routing-ID Interpretation (ARI) enhanced capability, capability, and control fields.

Lines 112756-113954 define the full visible `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, covering `BIF_CFG_DEV1_EPF0_2`. This address block includes:

- Standard PCI configuration identity and command/status fields: vendor/device IDs, command bits, status bits, revision, class codes, cache line, latency, header type, BIST, base address registers, subsystem adapter IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor-specific capability and adapter ID write fields.
- Power Management Interface capability/list and status/control fields.
- PCIe base capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS`.
- PCIe capability version 2 registers: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot-capability/control/status2 registers.
- MSI and MSI-X capability registers, including message control, 32-bit and 64-bit address/data forms, mask and pending bits, MSI-X table and pending-bit-array BIR/offset fields.
- SATA capability fields, including BAR location/offset and indexed data port fields.
- PCIe vendor-specific enhanced capability fields and virtual-channel enhanced capability/resource fields for VC0 and VC1.
- PCIe AER, header log, TLP prefix log, BAR enhanced capability, power budgeting, and DPA groups matching the same field layout used by the adjacent endpoint blocks.
- Secondary PCIe extended capability fields, link control 3, lane error status, and lane 0-15 equalization control fields.
- ACS, LTR, and ARI enhanced capability blocks.

Lines 113955-114824 start the next visible `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, covering the first part of `BIF_CFG_DEV1_EPF1_2`. This block repeats the same broad shape as endpoint/function 0:

- Standard PCI identity, command/status, class, BAR, ROM, capability pointer, interrupt, and latency fields.
- Vendor, subsystem, PMI, and some USB/SATA-adjacent fields such as `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability, device, and link fields through PCIe v2 link/slot status.
- MSI, MSI-X, SATA, vendor-specific, AER, header log, TLP prefix log, BAR enhanced capability, power budgeting, and DPA fields.
- The chunk ends after the `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP` shift definitions and before that register's mask definitions.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is declarative ordering:

1. Register comments identify the logical register.
2. One or more `__SHIFT` macros define field bit positions.
3. Matching `_MASK` macros define the in-register bit mask for each field.
4. Address block comments separate PCI configuration spaces for different device/function instances.

Downstream code controls behavior by reading a register value, applying the relevant mask and shift, and sometimes writing a modified value back through register access helpers defined outside this file.

## State

The header itself owns no mutable state. It describes hardware state exposed through PCIe/NBIO configuration registers. The state categories visible in this chunk include:

- PCI config identity and enumeration state: vendor IDs, device IDs, class codes, BARs, ROM BAR, capability pointers, and interrupt routing.
- PCI command and status state: memory/I/O enables, bus mastering, parity/error status, capability list presence, and transaction state.
- Power management state: PME enable/status, power state, DPA substate status/control, power budgeting values, and system allocation.
- PCIe link state: link speed/width, training status, equalization status, lane error status, lane equalization presets, ASPM/clock power management, and link bandwidth notification bits.
- Error reporting state: AER uncorrectable/correctable status, masks, severities, header logs, TLP prefix logs, and ECRC controls.
- Interrupt state: MSI/MSI-X enable/control, message address/data, vector masking, pending bits, table offsets, and PBA offsets.
- Isolation/routing state: ACS capability/control bits, LTR latency values, ARI capability/control bits, and virtual-channel controls.

## Dependencies

This chunk depends on the broader generated register-header convention used by AMDGPU ASIC register headers:

- Symbol names must align with address/register definitions in companion offset/header files, likely the corresponding `nbio_7_0_offset.h` or related generated NBIO register definition headers.
- Callers are expected to know register widths and access methods from surrounding AMDGPU/NBIO code; this file provides field masks and shifts only.
- The bit assignments mirror PCI/PCIe capability layouts and AMD-specific NBIO endpoint/function register maps.
- Correct use normally relies on helper macros or idioms outside this chunk, such as extracting `(value & FIELD_MASK) >> FIELD_SHIFT` or composing `(field << FIELD_SHIFT) & FIELD_MASK`.

There are no direct `#include` directives, type references, function calls, or local macro dependencies in this slice.

## Risks And Notes

- Because this is generated-style data, small numeric mistakes in a shift or mask silently corrupt hardware interpretation. The main validation risk is consistency with the ASIC register database and companion offset definitions, not local C logic.
- Repeated register groups across `DEV0_EPF7`, `DEV1_EPF0`, and `DEV1_EPF1` make copy/paste or generation drift hard to spot during review. The same semantic fields often recur under different endpoint/function prefixes.
- The file exposes masks as already-positioned values. Callers must not shift masks again, and field values must be masked after shifting when composing writes.
- Some registers are reserved or full-width payload fields. Consumers should preserve reserved bits on writes unless hardware documentation explicitly allows writing them.
- AER status bits may be write-one-to-clear or otherwise side-effectful at the hardware access layer. This header does not encode access semantics, so write behavior must be verified in the register documentation or caller code.
- The chunk starts and ends at register boundaries only partially: it begins just after the `PCIE_ADV_ERR_RPT_ENH_CAP_LIST` comment from the previous chunk and ends before the `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP` mask macros. Any merged report should avoid treating either partial group as complete based on this chunk alone.

## Unresolved Cross-Chunk References

- The comment for `BIF_CFG_DEV0_EPF7_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` is at line 112367, immediately before this chunk. This chunk contains the field macros but not the opening comment line.
- The preceding `BIF_CFG_DEV0_EPF7_2` standard PCIe, vendor-specific, MSI/MSI-X, SATA, VC, or earlier capability fields are outside this chunk and must be obtained from earlier chunks to describe the complete endpoint/function 7 block.
- The `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP` register is incomplete in this chunk: lines 114817-114824 provide only shift macros, while masks start at line 114825 in the next chunk.
- The remainder of the `BIF_CFG_DEV1_EPF1_2` endpoint/function 1 block, including ACS control and any later LTR/ARI or additional capability registers, continues after this chunk.
- Actual register offsets, address constants, access functions, and any higher-level AMDGPU code paths that consume these macros are outside this header slice.


### chunk_8aecfb61f502_0048 lines 114825-117411

# Chunk Research: chunk_8aecfb61f502_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 114825-117411

## Scope

This chunk is a generated-style NBIO 7.0 register shift/mask header slice. It defines C preprocessor constants for bitfield extraction and update in AMD GPU NBIO, BIF, PCIe, RCC, and GDC register blocks. The range contains 2,103 `#define` lines and 448 comment lines; it has no functions, structs, enums, executable statements, or local include directives.

The chunk starts in the middle of `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP` mask definitions, then covers the end of EPF1 ACS/ARI fields, a large complete `BIF_CFG_DEV1_EPF2_2_*` PCI configuration and PCIe capability field set, PF1 indirect/system/BIF/GDC fields, and a second unprefixed alias set for the same kinds of PF1/RCC endpoint/downstream PCIe fields. It ends at `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN__SHIFT`; the matching mask appears on the next source line outside this chunk.

## APIs And Data Defined

- The public API surface is macro-only: each register field has a `__SHIFT` constant and usually a corresponding `_MASK` constant. Consumers combine these with register read/write helpers to isolate or update bitfields.
- The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Register prefixes encode the decoded address block or function, for example `BIF_CFG_DEV1_EPF2_2_*`, `BIF_BX_PF1_*`, `RCC_EP_DEV0_2_*`, and unprefixed aliases such as `EP_PCIE_TX_CNTL`.
- Lines 114825-114868 finish EPF1 PCIe ACS and ARI capability/control fields: ACS source validation, translation blocking, P2P redirect/egress, direct translated P2P, ARI function group capability/control, and next function number.
- Lines 114871-115786 define `nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` fields for PCI config space and PCIe extended capabilities on device 1 EPF2. Visible groups include vendor/device/class IDs, command/status, BARs, adapter IDs, power management, PCIe capability/device/link controls, MSI/MSI-X, SATA capability, vendor-specific capability, AER uncorrectable/correctable status/mask/severity, AER header/TLP prefix logs, resizable BAR controls, power budget, dynamic power allocation, ACS, and ARI.
- Lines 115787-115968 define PF1 indirect and system decode fields, including `BIF_BX_PF1_MM_INDEX`, `MM_DATA`, `PCIE_INDEX`, SBIOS/BIOS scratch registers, RLC/VCE/UVD interrupt controls, GFX MMIO register CAM address/remap pairs, CAM enable bits, and completion-response programming fields.
- Lines 115969-115976 define `SYSHUB_MMREG_IND0_*` index/data fields for indirect syshub MMREG access.
- Lines 115978-117135 cover RCC strap and endpoint/downstream PCIe field definitions in both prefixed and unprefixed forms. These include strap identity bits, endpoint control/error/interrupt/status fields, LTR control fields, DPA power allocation/state fields, requester ID fields, RX/TX policy bits, downstream hidden-register decode enables, downstream error controls, link-speed straps, and multi-function strap enable.
- Lines 116278-116862 expose PF1 BIF control, reset, interrupt, clock request pad, feature, doorbell, BACO, VDDGFX, HDP flush, ring buffer, GPUIOV size, mailbox, and VM/HV mailbox fields.
- Lines 116865-116924 expose GDC1 fields for SDP port control, SHUB request handling, doorbell ranges for SDMA/IH/MMSCH, ATDMA arbitration, doorbell fence enable, S2A 64-bit doorbell support disable bits, and GDC power-gating reset selection.

## Control Flow

There is no direct runtime control flow in this chunk. The macros affect control flow indirectly when driver code reads a register, masks or shifts a bitfield, branches on the decoded value, or writes a modified field back.

Typical consuming flow:

1. A source file includes `nbio_7_0_sh_mask.h` alongside the matching NBIO offset header.
2. Code reads a register through helpers such as `RREG32_SOC15`, `RREG32_PCIE`, or related NBIO accessors.
3. The field value is decoded with `FIELD_MASK` and `FIELD__SHIFT`, or a bit is cleared/set with the mask.
4. Updated values are written back through `WREG32_SOC15`, `WREG32_PCIE`, or equivalent helpers.

The most visible runtime decisions enabled by this chunk are PCIe power-management policy, LTR behavior, AER error reporting and masking, FLR/reset handling, interrupt generation/acknowledgement, doorbell routing, HDP flush completion polling, mailbox handshakes, and link training/speed configuration.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to access hardware state in NBIO/BIF/RCC/GDC registers. Incorrect constants can alter PCI configuration state, endpoint/downstream PCIe state, interrupt state, doorbell apertures, ring buffer pointers, mailbox validity/ack bits, BACO timing, VDDGFX address windows, and HDP flush request/done state.
- The AER fields in `BIF_CFG_DEV1_EPF2_2_PCIE_UNCORR_ERR_*`, `*_CORR_ERR_*`, `EP_PCIE_ERR_CNTL`, and `PCIE_ERR_CNTL` gate whether errors are recorded, masked, treated as severe, or reported immediately.
- The FLR/reset-related fields (`INITIATE_FLR`, `FLR_CAPABLE`, `FLR_EXTEND_MODE`, `FLR_*_PEND_CHK_DIS`, `FLR_TWICE_EN`, `RESET_ON_VFENABLE_LOW_EN`) are sensitive because they influence function-level reset sequencing and pending-transaction checks.
- Doorbell fields span global and per-engine routing: PF1 doorbell control, interrupt control, global aperture lower/upper pairs, selected-ring GPA aperture base/control, GDC1 doorbell ranges, and doorbell fence support.
- HDP flush state is represented as paired request/done bitmaps for CP0-CP9 and SDMA0-SDMA1. Consumers likely set request bits and poll matching done bits.
- Mailbox fields define four transmit and four receive data dwords plus valid/ack control bits and interrupt enables; the VM/HV mailbox packs small transmit/receive data fields and valid/ack bits into one register.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c` includes this header directly for NBIO 7.0 logic.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c` includes this header as part of SoC15 register support.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h` includes this header for SMU10/powerplay register field constants.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`, supplies the register addresses; this chunk supplies only the bit positions and masks.
- Runtime access depends on AMDGPU register helpers and macro layers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, and generated `reg*`/`mm*` offset names from neighboring headers.
- Similar NBIF/NBIO versions share field names, especially `EP_PCIE_TX_LTR_CNTL` masks used by other NBIO implementations. Cross-version similarity is useful for orientation but is not proof that values are interchangeable.

## Risks And Invariants

- The core invariant is exact bitfield fidelity. A wrong mask or shift can silently set or decode the wrong hardware bit while still compiling.
- Shift/mask pairs must remain synchronized. Most fields in the chunk have both, but the requested line range ends after `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN__SHIFT` and before its mask.
- Some register names appear in both fully prefixed and unprefixed forms. These are likely aliases for different decode paths or generated naming contexts; collapsing them during cleanup would break token-pasting consumers or code that expects one spelling.
- Many fields are write-sensitive control bits rather than passive status bits: error-reporting disables, hidden-register decode enables, reset enables, doorbell aperture controls, interrupt enables, and LTR/PM policy bits require hardware-sequencing awareness outside this header.
- AER and PCIe capability fields mirror PCIe architectural layouts. Local edits that make masks overlap, leave holes incorrectly, or change reserved masks can alter OS-visible PCI capability behavior.
- Full-width masks such as `0xFFFFFFFFL` are intentional for scratch/data/log registers and should not be treated as suspicious.
- Doorbell aperture and selected-ring GPA fields include address/size/mode masks; misuse can expose or block MMIO doorbell ranges for PF/VF paths.
- HDP flush request/done fields are paired by engine bit position. Any mismatch between request and done bit definitions could cause waits to complete too early or time out.

## Unresolved Cross-Chunk References

- Lines before 114825 contain the beginning of `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP`, including its comment and shift definitions; this chunk only sees the final masks.
- Line 117412 contains `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN_MASK`, the mask partner for the final shift defined in this requested range.
- Lines after 117412 continue into `LTR_MSG_INFO_FROM_EP` and `nbio_nbif0_rcc_dev0_BIFPFVFDEC1`, so the downstream RCC/PF/VF decode section is incomplete here.
- Absolute register addresses and base-index choices are outside this chunk in the matching NBIO 7.0 offset header.
- The actual call sites that sequence reset, BACO, doorbell, mailbox, AER, and LTR programming are outside this generated header; this chunk only exposes the field vocabulary they use.


### chunk_22efca3b043a_0049 lines 117412-118975

# Chunk Research: chunk_22efca3b043a_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 117412-118975

## Scope

This chunk is the final slice of the generated NBIO 7.0 shift/mask header. It starts mid-register with the trailing `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN_MASK` definition from the preceding PCIe downport block, covers the complete `LTR_MSG_INFO_FROM_EP` field definition, and then defines bit shifts and masks for several NBIO/RCC/BIF/GDC/SYSHUB address blocks through the file-closing `#endif`.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, executable statements, or runtime branches. The API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, grouped by register comments and address-block comments.

## APIs And Data Defined

- The chunk exposes register-field constants for generated NBIO consumers. Each field normally has a `__SHIFT` value and a matching `_MASK` value, for example `RCC_BUS_CNTL__PMI_IO_DIS__SHIFT` and `RCC_BUS_CNTL__PMI_IO_DIS_MASK`.
- Single-field whole-register definitions appear for scratch, mailbox data, reserved, config size, message data, and timer registers, commonly with shift `0x0` and mask `0xFFFFFFFFL`.
- The first line is only the mask half of `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN`; its shift half is immediately before this chunk.
- The final visible lines close out `SYSHUB_MMREG_IND_NIC400_4_AMIB_0_FN_MOD` and the header include guard with `#endif`.

Major visible register families include:

- RCC PF/VF and root-complex control: SR-IOV invalid access/doorbell error logging, doorbell aperture enable, config memory/reserved fields, IOV function identifier, error interrupt enable, BACO request disable, reset enable, VDM support, peer register ranges, bus control, VGA/config apertures, XDMA aperture bounds, feature-control error handling, bus-number capture/list/autoupdate, host bus number, peer framebuffer offsets, common link PM/LTR control, endpoint requester-ID restore, LTR switch latency, and multi-host arbitration.
- BIF/BX PF registers: indirect MM access disable, PCIe bus behavior, scratch registers, reset enables, config-register MM access, link training, interrupt dummy-read behavior, CLKREQB pad control, BIF feature controls, doorbell behavior and interrupts, framebuffer read/write enable, busy delay, VF transaction-pending bitmaps, BACO control and exit timers, memory type, SMU VDDGFX power status, VDDGFX register compare/stall windows for GFX0-GFX5 and reserved windows, framebuffer compare enables, global doorbell apertures, HDP flush remap addresses, ring-buffer control/base/pointers/writeback address, mailbox index, GPUIOV config sizes, and pad controls.
- BIF PF/VF status and mailbox registers: BME-low DMA status/clear, unsupported atomic-operation logging and clear bits, self-ring GPA aperture base/control, HDP register/memory coherency flush controls, per-engine HDP flush request/done bits for CP0-CP9 and SDMA0-SDMA1, master/slave transaction-pending bits, transmit/receive mailbox data buffers, mailbox valid/ack handshakes, mailbox interrupt enable, and VM/HV compact mailbox data/valid/ack fields.
- GDC block registers: SDP disconnect hysteresis for normal and SOCCLK paths, SHUB non-PF request handling, reserved words, SDMA/IH/MMSCH doorbell ranges, ATDMA WRR arbitration and VC weights, doorbell fence enable, S2A doorbell 64-bit support disable bits, AXI host completion disable, and GDC power-gating reset select.
- RCC BIFDEC2 MSI-X table fields: three graphics MSI-X vector address-low/address-high/message-data/control groups and PBA pending bits for vectors 0-2.
- SYSHUB indirect registers: SOCCLK and SHUBCLK deep-sleep controls for HST CL0-CL7, DMA CL0-CL7, and the SYSHUB clock domain; deep-sleep timers; BGEN bypass/immediate controls; DMA QoS min/max controls; repeated DMA client controls for reset-on-FLR, reset-on-link-reset, static QoS override, and read/write WRR weights; HST client reset controls; SYSHUB clock-gating control, transaction-idle status for PF and VF0-VF15, HP timer, MGCG controls, CPF doorbell reset, scratch register, and client mask disables.
- NIC400 fabric controls: repeated `read_iss_override` and `write_iss_override` masks for NIC400 ASIB/AMIB interfaces across NIC400_0, NIC400_1, NIC400_2, NIC400_4, and NIC400_5.

## Control Flow

There is no direct control flow in this chunk. The definitions are compile-time inputs to driver code that performs MMIO register updates.

The typical consuming flow is:

1. AMDGPU/NBIO code includes this mask header together with the matching NBIO 7.0 offset header.
2. Register helper macros select a register offset from the offset header and combine values using these `__SHIFT` and `_MASK` constants.
3. MMIO read/modify/write helpers clear a field with the mask and insert a shifted value, or test status bits with the mask.
4. Hardware state changes occur in the downstream MMIO access, not in this header.

Because these constants gate how values are packed into hardware registers, a wrong mask or shift can indirectly alter PCIe, SR-IOV, doorbell, reset, BACO, HDP flush, MSI-X, mailbox, power-management, QoS, or SYSHUB clocking control flow in consumers.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants describe mutable hardware state fields for NBIO, BIF, RCC, GDC, and SYSHUB registers.
- Status-style state includes invalid SR-IOV access, doorbell read/access interrupts, BME-low DMA, unsupported atomics, HDP flush completion, transaction pending, mailbox valid/ack, MSI-X pending bits, VDDGFX power-off status, and SYSHUB PF/VF transaction idle bits.
- Control-style state includes interrupt enables/clears, reset enables, BACO entry/exit behavior, aperture enables and bounds, peer framebuffer offsets, bus-number matching, doorbell routing/ranges/fencing, HDP flush request bits, ring-buffer configuration, mailbox interrupt enables, QoS controls, deep-sleep/clock-gating enables, and NIC400 issuing overrides.
- Many repeated fields encode arrays or instances in a single register family, such as peer0-peer3 framebuffer offsets, GFX0-GFX5 VDDGFX ranges, CP0-CP9 HDP flush request/done bits, VF0-VF15 SYSHUB idle bits, and repeated DMA/HST client controls.

## Dependencies

- This file is a generated shift/mask companion to the NBIO 7.0 register offset headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/`.
- Consumers need the matching register offset definitions to know which MMIO address each register name maps to; this chunk only supplies field position and mask constants.
- AMDGPU/NBIO register helpers depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention for token-pasting and field-update macros.
- Runtime users are expected in AMDGPU NBIO, PCIe/BIF, SR-IOV, doorbell, BACO, HDP, MSI-X, mailbox, and power-management code paths rather than in this header.
- Address-block comments identify generated hardware regions: `nbio_nbif0_rcc_dev0_BIFPFVFDEC1`, `nbio_nbif0_rcc_dev0_BIFDEC1`, `nbio_nbif0_bif_bx_pf_BIFDEC1`, `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, `nbio_nbif0_gdc_GDCDEC`, `nbio_nbif0_rcc_dev0_BIFDEC2`, and `syshub_mmreg_ind_syshubind`.

## Risks And Invariants

- Numeric fidelity is the central invariant. A changed shift or mask can compile cleanly but set, clear, or test the wrong hardware bit.
- Shift/mask pairing matters. Most fields have exactly one shift and one mask with consistent names; validators must allow this chunk's opening dangling `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN_MASK` because its shift is outside the line range.
- The final `#endif` is part of the whole-file include guard. Removing or moving it would break the complete header, while treating this chunk as a standalone header would be incorrect because the guard opens earlier.
- Repeated register families are intentionally regular. Copy/paste or generator mistakes in instance numbers, field names, or bit positions can be hard to detect because many registers share identical bit layouts.
- Whole-register masks such as `0xFFFFFFFFL` are intentional for data, scratch, reserved, base, and mailbox payload registers; they should not be assumed to mean unknown field semantics.
- Status-and-clear registers often place status bits in low positions and clear bits in high positions, for example BIF doorbell interrupts and atomic error logging. Consumers must not write status masks as if they were clear masks.
- Some fields have active-low or disable semantics encoded in names such as `*_DIS`, `*_BYPASS_EN`, `*_MASK_DIS`, and `*_IGNORE_*`; direct value interpretation requires preserving those names with the numeric masks.
- Clock and power controls in SYSHUB, BACO, VDDGFX, and GDC blocks are high-risk hardware state. Incorrect masks can affect power transitions, reset behavior, or fabric access.

## Unresolved Cross-Chunk References

- The `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN__SHIFT` definition and the surrounding downport PCIe register block are before line 117412.
- The include guard and file-level license/header context are before this chunk; this chunk only contains the closing `#endif`.
- Field-level consumers are outside this chunk. To determine exact runtime call sites, inspect the AMDGPU NBIO 7.0 implementation files and register helper macros that include this generated header.
- Absolute MMIO register addresses cannot be resolved from this chunk alone; the corresponding NBIO 7.0 offset/header definitions are required.
- Generated-source provenance is not visible here, so hardware reasons for reserved fields, repeated NIC400 instances, and SOCCLK versus SHUBCLK topology must be confirmed from the register database or neighboring generated headers if needed.

