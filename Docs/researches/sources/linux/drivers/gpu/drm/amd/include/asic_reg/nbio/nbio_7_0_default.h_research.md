# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9b7f397f8047_0001: lines 1-2881
- chunk_7f337e7dfe9a_0002: lines 2882-5826
- chunk_de467892bc55_0003: lines 5827-8714
- chunk_d70a5c4169eb_0004: lines 8715-11694
- chunk_058890c7a73c_0005: lines 11695-14591
- chunk_61e5a4a576f1_0006: lines 14592-14865

## Synthesized Findings

### chunk_9b7f397f8047_0001 lines 1-2881

# Chunk Research: chunk_9b7f397f8047_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`  
Line range: 1-2881

## Scope

This chunk is the opening slice of the generated-style AMD NBIO 7.0 default-register header. It contains the AMD MIT-style license, the `_nbio_7_0_DEFAULT_HEADER` include guard start, and 2,794 visible `#define` constants ending in `_DEFAULT`.

The range is pure preprocessor data. It defines reset/default values for NBIO/NBIF/IOMMU/PCIe configuration-space and related register blocks, grouped by `// addressBlock:` comments. It does not define C functions, structs, enums, storage, inline helpers, or executable code.

The chunk starts at the top of the file and ends inside the `nbio_pcie0_bifplr4_cfgdecp` address block. That block begins at line 2748 and continues beyond this chunk until the next address block, `nbio_pcie0_bifplr5_cfgdecp`, at line 2920.

## APIs And Data Defined

The only exported API surface is macro constants of the form:

- `cfg..._DEFAULT`, for PCI configuration-space style defaults.
- `cfg..._W_DEFAULT`, for writable/shadow/write-view defaults in some blocks.

Visible address blocks in this range:

- `nbio_iohub_nb_nbcfg_nb_cfgdec` at lines 25-74: NB configuration defaults, including vendor/device/command/status fields, adapter ID `0x15d01022`, SMN index/data windows, scratch registers, PCI arbitration, DRAM slot registers, mutexes, and performance counter control.
- `nbio_iohub_iommu_l2_iommul2cfg` at lines 75-122: IOMMU L2 PCI/config defaults, including AMD vendor/device ID values `0x1022/0x15d1`, interrupt pin, capability/MMIO control, poison/DVM control, SMMU ID registers, and AIDR/IIDR defaults.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` at lines 123-372: two root-complex bridge configuration blocks. They cover standard PCI bridge fields, interrupt line/pin, PMI, PCIe capability, link/device status, MSI, SSID/MSI mapping, vendor-specific enhanced capabilities, VC, device serial number, AER, secondary PCIe, lane equalization, and ACS defaults.
- `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec` and `nbio_iohub_nb_pciedummy1_pciedummy_cfgdec` at lines 373-388: small dummy PCIe config blocks with device/vendor, status/command, class/revision, and header-type defaults.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` through `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` at lines 389-1652: endpoint function defaults for device 0 functions 0-7. Function 0 is the richest block, including PCIe capabilities, MSI/MSI-X fields, BAR enhanced capability, power budget, DPA, secondary PCIe, lane equalization, ACS/ATS/page request/PASID/TPH/multicast/LTR/ARI/SR-IOV, and GPU IOV vendor-specific mailbox/context/scheduler fields. Functions 1-7 repeat much of the endpoint pattern; functions 2-7 also include USB/SATA-like fields such as `SBRN`, `FLADJ`, `DBESL_DBESLD`, `SATA_CAP_*`, and `SATA_IDP_*`.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` through `nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` at lines 1653-2059: endpoint function defaults for device 1 functions 0-2. These mirror the endpoint PCIe/MSI/BAR/power/AER/lane/ACS/LTR/ARI style, with device 1 function 0 exposing a broader secondary/lane set than functions 1-2.
- `nbio_pcie0_bifplr0_cfgdecp` through the beginning of `nbio_pcie0_bifplr4_cfgdecp` at lines 2060-2881: PCIe physical/logical root port defaults. Each visible port block includes bridge config fields, PCIe capability, link/device/root status, MSI/SSID, vendor-specific/VC/device serial/AER, root error reporting, TLP prefix logs, secondary PCIe, lane equalization for lanes 0-15, ACS, multicast, L1 PM substate, DPC, RP PIO, and ESM defaults.

## Control Flow

There is no runtime control flow. The only compile-time control structure in this chunk is the include guard:

- `#ifndef _nbio_7_0_DEFAULT_HEADER`
- `#define _nbio_7_0_DEFAULT_HEADER`

No `#if` feature selection, macro-generated loops, or conditional defaults appear in this range. Consumers choose which constants to use through normal C preprocessor inclusion and symbol references.

## State And Data Effects

This chunk has no direct state effects. It allocates no memory, reads no registers, writes no registers, and performs no computation.

The constants indirectly describe hardware state expectations. If consumed by initialization, reset, debug, emulation, or generated register-table code, they can affect interpretation or programming of:

- NB/NBIO identity and SMN access-window defaults.
- IOMMU L2/SMMU capability and MMIO control defaults.
- PCI root-complex bridge and endpoint config-space reset values.
- PCIe link capabilities, link status, lane equalization defaults, and enhanced capability list chaining.
- MSI/MSI-X, AER, ACS, ATS, PASID, SR-IOV, DPA, LTR, ARI, and vendor-specific capability defaults.
- Root-port error handling, RP PIO, DPC, ESM, and L1 PM substate defaults.

The constants are mostly zero, but non-zero values carry important reset-policy information. Examples visible in this chunk include adapter ID `0x15d01022`, IOMMU vendor/device IDs, PCIe capability list pointers such as `0x0000a000` and `0x0000c000`, device control `0x00002810`, link capability `0x00011c03`, link capability 2 `0x0000000e`, link control 2 `0x00000003`, AER severity `0x00440010`, corrected-error masks, lane equalization values such as `0x00007f00`, `0x00007f0f`, and `0x00007f7f`, and root-port AER/PIO masks.

## Dependencies

The header has no `#include` directives in this range. Its practical dependencies are naming and generation contracts:

- Matching NBIO 7.0 offset and shift/mask headers are needed to turn these defaults into addressable register operations. This file supplies values only, not register addresses or bit layouts.
- Consumer code must know whether a symbol belongs to a root-complex block, endpoint function block, dummy PCIe block, IOMMU block, or PCIe root-port block based on the macro prefix and address-block grouping.
- The global macro namespace means this header should only be included in contexts that intentionally target NBIO 7.0 defaults. Short generic names in the EPF0 block, such as `cfgVENDOR_ID_DEFAULT`, `cfgCOMMAND_DEFAULT`, and `cfgPCIE_CAP_DEFAULT`, are especially dependent on not mixing incompatible generated default headers in the same translation unit.

An exact direct include of `nbio_7_0_default.h` was not visible in a quick search of `sources/linux/drivers/gpu/drm/amd`, so usage may be indirect, generated, absent in this snapshot, or outside the searched tree. The macros remain part of the exported ASIC register metadata under `include/asic_reg/nbio`.

## Risks And Invariants

- The include guard does not close in this chunk; the matching `#endif` is later in the file. This range alone is not a complete standalone header.
- The chunk boundary splits `nbio_pcie0_bifplr4_cfgdecp`. Any complete inventory for BIFPLR4 requires the next chunk.
- Default-value macros must stay synchronized with the matching register offset and field-definition headers. A value assigned to the wrong generated name can silently program the wrong config-space behavior if consumed by reset or emulation code.
- The generic `cfg...` names in the first endpoint-function block have high collision risk compared with prefixed names such as `cfgBIF_CFG_DEV0_EPF1_0_...` or `cfgBIFPLR0_0_...`.
- Many PCIe enhanced-capability list defaults encode capability IDs, next pointers, or version bits in one 32-bit literal. Manual edits can corrupt capability chaining even when the literal still looks plausible.
- Repeated blocks for device/function/root-port instances are intentionally similar but not always identical. For example, root-complex, endpoint, and BIFPLR blocks use different MSI defaults, AER masks, VC status defaults, and lane equalization defaults. Bulk replacement across blocks would be risky.
- Most defaults are `0x00000000`; this makes meaningful non-zero reset values easy to miss during review.

## Unresolved Cross-Chunk References

- `nbio_pcie0_bifplr4_cfgdecp` continues after line 2881, including the rest of the BIFPLR4 PCIe multicast/L1 PM/DPC/RP PIO/ESM defaults before `nbio_pcie0_bifplr5_cfgdecp` begins at line 2920.
- Later chunks define additional BIFPLR ports, DBGU/GDC/SYSHUB/RCC/BIF/RAS/IOMMU MMIO/IOAPIC blocks, repeated NBIO groups, MSI-X tables/PBA blocks, PCIe directory blocks, shadow/devind/indirect config blocks, and the eventual include-guard close.
- The matching address/offset header and shift/mask header are outside this chunk, so this report cannot map a default macro to an MMIO or config-space address by itself.
- Actual reset sequencing, runtime register writes, and readback validation are not present here; those semantics must be resolved from consumers or generated register tooling.


### chunk_7f337e7dfe9a_0002 lines 2882-5826

# Chunk Research: chunk_7f337e7dfe9a_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`  
Line range: 2882-5826

## Scope

This chunk is a generated AMD NBIO 7.0 register-default header segment. It contains 2,789 C preprocessor `#define` constants, all following the `<register>_DEFAULT` pattern with 32-bit hexadecimal reset/default values. There are no functions, structs, enums, includes, declarations, executable statements, or field mask/shift definitions in this line range.

The chunk starts in the tail of the `cfgBIFPLR4_0` PCIe port-layer configuration block, covering multicast, L1 PM substate, DPC, root-port PIO, and ESM defaults that began in the previous chunk. It then covers full default blocks for `cfgBIFPLR5_0` and `cfgBIFPLR6_0`, debug MM ports, GDC, SYSHUB direct registers, SION QoS/timing registers, GDC reset/RAS, IOMMU L2 MMIO, IOAPIC MMIO/index windows, NBIF root-complex and endpoint PCI configuration spaces, RCC/BIF control blocks, power-function-controller restore blocks, reset/RAS blocks, and endpoint functions EPF0 through part of EPF7. The chunk ends at `smnBIF_CFG_DEV0_EPF7_1_MSIX_MSG_CNTL_DEFAULT`, so the rest of EPF7 continues after this range.

## APIs And Register Surface

The exported API is a macro namespace of hardware reset/default values. Consumers pair these defaults with register address macros from companion NBIO headers and, where needed, bitfield masks/shifts from sibling generated headers.

Major visible macro families include:

- `cfgBIFPLR4_0`, `cfgBIFPLR5_0`, and `cfgBIFPLR6_0`: PCIe port-layer config-space defaults for standard PCI headers, bridge fields, power management, PCIe capabilities, MSI/SSID, vendor-specific and virtual-channel extended capabilities, device serial number, advanced error reporting, secondary PCIe, lane equalization for lanes 0-15, ACS, multicast, L1 PM substate, DPC, root-port PIO, and ESM.
- `mmport_[a-d]_*`: DBGU MM port address/data low/high defaults.
- `smnGDC0_*`, `smnSYSHUB_MMREG_DIRECT_*`, and `smnSION_*`: GDC SDP/doorbell/misc controls, SYSHUB deep-sleep/clock-gating/QoS/NIC400 controls, and SION client read/write/request burst target and time-slot defaults.
- `smnIOMMU_L2MMIO0_*`: IOMMU device-table, command, event, PPR, GA log, MSI, MARC, queue head/tail pointer, status, autoreply, overflow, and performance-counter bank defaults.
- `smnIOAPIC*` and `smnREDIRECTION_TABLE_ENTRY_*`: IOAPIC index/data, IRQ assertion/EOI, ID/version/arbitration, and 32 redirection table entry low/high defaults.
- `smnBIF_CFG_DEV0_RC1_*` and `smnBIF_CFG_DEV1_RC1_*`: root-complex PCI/PCIe config defaults, including bridge windows, PCIe link/device capabilities, MSI, AER, secondary PCIe, lane equalization, ACS, and multicast.
- `smnBIF_BX_PF0_*`, `smnRCC_*`, `smnSHADOW_*`, `smnSUC_*`, `smnBIFC_*`, `smnNBIF_*`, and `smnSMN_*`: PF MMIO index/data windows, BIOS/SBIOS scratch registers, interrupt controls, graphics MMIO CAM/remap windows, RCC endpoint/downstream port controls, DPA/LTR/PME defaults, shadow bridge registers, miscellaneous BIF/NBIF/SMN controls, power-gating controls, performance counters, GMI completion-buffer controls, and doorbell/global aperture defaults.
- `smnRCC_PFC_*`: repeated power-function-controller restore defaults for AMDGFX, AMDGFXAZ, PSP, USB3 ports, ACP, AZ, MP2, SATA, and GBE ports.
- `smnHARD_RST_CTRL`, `smnRSMU_SOFT_RST_CTRL`, `smnDEV*_PF*_FLR_RST_CTRL`, `smnDEV*_PF*_D3HOTD0_RST_CTRL`, and related BIF reset/interrupt/D-state defaults.
- `smnBIF_RAS_*`: BIF RAS leaf and IOHUB interrupt-control defaults.
- `smnBIF_CFG_DEV0_EPF0_2_*`, `EPF1_1_*`, and `EPF2_1_*` through visible `EPF7_1_*`: endpoint-function PCI/PCIe config defaults, including BARs, PM, PCIe device/link, MSI/MSI-X, SATA capability placeholders, vendor-specific/AER/BAR/power-budget/DPA/ACS/ARI capabilities, with EPF0 and EPF1 also exposing richer SR-IOV, ATS, PASID, PRI, TPH, multicast, and LTR defaults.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows generated address-block order:

1. Finish the `cfgBIFPLR4_0` PCIe capability defaults inherited from the previous chunk.
2. Emit two parallel PCIe port-layer blocks for `cfgBIFPLR5_0` and `cfgBIFPLR6_0`.
3. Move through NBIO infrastructure blocks: DBGU, GDC, SYSHUB, SION, GDC reset/RAS, IOMMU, and IOAPIC.
4. Emit root-complex PCI config defaults for device 0 and device 1.
5. Emit PF/system/RCC/BIF control, shadow, miscellaneous, PFC, reset, and RAS defaults.
6. Emit endpoint-function PCI config defaults from EPF0 through the visible prefix of EPF7.

Runtime code supplies behavior by including this header, selecting a register address elsewhere, and using the `_DEFAULT` literal as reset metadata, initialization data, comparison data, or documentation of hardware reset state.

## State And Invariants

- This chunk defines no mutable software state. It encodes expected hardware reset/default register contents.
- Most defaults are `0x00000000`, but nonzero values identify meaningful reset state for PCIe capabilities, link capability/status, MSI capability presence, AER masks/severity, lane equalization, SYSHUB QoS/clock controls, IOMMU upper base defaults, IOAPIC redirection masking, reset control, DPA power allocation, BACO timers, VDDGFX aperture windows, doorbell apertures, and BIF/NBIF power controls.
- Repeated blocks are intentional hardware instances, not duplicate dead code. Examples include port layers 5/6, IOAPIC redirection entries 0-31, IOMMU counter banks and slots, root complexes dev0/dev1, PFC restore blocks by function, reset controls by device/PF, and endpoint functions EPF0-EPF7.
- PCI/PCIe config defaults follow capability-list layouts. Values such as `PCIE_CAP_LIST_DEFAULT`, `PCIE_CAP_DEFAULT`, `LINK_CAP_DEFAULT`, `LINK_STATUS_DEFAULT`, `LINK_CAP2_DEFAULT`, `LINK_CNTL2_DEFAULT`, `MSI_CAP_LIST_DEFAULT`, and extended capability list defaults encode visible config-space topology and should stay synchronized with the matching address and field metadata.
- Reset and power-management defaults are operationally sensitive. FLR/D3hot-D0 reset controls, hard/soft reset controls, interrupt masks, BACO exit timers, PME restore data, DPA substate power allocation, and LTR controls represent hardware sequencing assumptions even though this header has no executable code.
- IOMMU defaults include queue bases, event/PPR/GA log bases, status, MARC translation windows, MSI registers, and counter selectors. The macro values alone do not document enable bits, queue sizes, memory units, or ordering requirements.

## Dependencies

- The rest of `nbio_7_0_default.h` provides the include guard, preceding defaults, and later defaults outside this chunk.
- Companion generated NBIO 7.0 headers are needed to make these defaults actionable: address/offset definitions in `nbio_7_0_d.h`-style headers and bitfield layouts in `nbio_7_0_sh_mask.h`-style headers.
- AMDGPU NBIO, PCIe, IOMMU, reset, RAS, power-management, SR-IOV, and doorbell code are the likely runtime consumers. This chunk does not identify the call sites.
- Semantic meaning depends on AMD NBIO 7.0 register metadata and PCI/PCIe/IOMMU specifications. The header names expose register identity and default values but not access permissions, write-one-to-clear behavior, latch behavior, reset domains, firmware ownership, or valid programming sequences.

## Risks

- Manual edits are high risk because these macros are generated hardware ABI data. A changed default can silently alter reset comparison, initialization, firmware handoff, virtualization, PCIe capability presentation, IOMMU setup, interrupt routing, or power/reset behavior.
- The chunk starts mid-block in `cfgBIFPLR4_0`; earlier standard PCIe and capability defaults for that port layer are outside the range.
- The chunk ends mid-block in `smnBIF_CFG_DEV0_EPF7_1`; later MSI-X table/PBA, SATA, vendor-specific, AER, BAR, power-budget, DPA, ACS, and ARI defaults for EPF7 are outside the range.
- Many macros differ only by small instance identifiers such as `RC1`, `EPF0_2`, `EPF1_1`, `EPF2_1`, device number, PF number, lane number, counter bank, or port name. Mechanical renaming or deduplication can easily bind a default to the wrong hardware function.
- Defaults for side-effect-prone registers do not describe whether software should write them directly. Reset controls, interrupt masks/status, queue pointers, IOAPIC redirection entries, MSI registers, IOMMU bases, and power-gating controls need downstream sequencing rules.
- Nonzero capability-list and extended-capability-list defaults encode linked PCIe capability structures. A mismatch with address offsets or companion field definitions can produce invalid config-space enumeration even if the C code compiles.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete the `cfgBIFPLR4_0` port-layer block and the file-level context before line 2882.
- Next chunk: required to complete `smnBIF_CFG_DEV0_EPF7_1` after `MSIX_MSG_CNTL_DEFAULT` and to cover any following NBIO defaults.
- Companion headers: required for register addresses, offsets, masks, shifts, and any enum-like field values.
- Runtime users: not visible in this default header. Inspection of AMDGPU NBIO/IOMMU/PCIe/RAS/reset/SR-IOV code is needed to determine which defaults are used for initialization, reset verification, firmware table generation, or documentation only.
- Hardware documentation: needed for access attributes, reset-domain ownership, clock/power sequencing, field units, and valid nonzero encodings in blocks such as IOMMU, RCC/DPA/LTR, IOAPIC, FLR/D3hot-D0 reset, and PCIe extended capabilities.


### chunk_de467892bc55_0003 lines 5827-8714

# Chunk Research: chunk_de467892bc55_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`
Line range: 5827-8714

## Scope

This chunk is a generated AMD NBIO 7.0 default-register header slice. It exposes C preprocessor constants only: each visible API is a `#define smn..._DEFAULT <hex-value>` macro giving the reset/default value for an NBIO, PCIe configuration, MSI-X, or PCIe port register. There are no functions, structs, enums, branches, loops, or runtime statements in this range.

The requested range starts in the tail of `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, whose address-block comment and earlier default macros are before line 5827. It ends inside `nbio_pcie0_bifp3_pciedir_p`; the remainder of BIFP3 and later BIFP instances continue after line 8714.

## Macro API Surface

The exported macro surface is organized by generated hardware block prefixes:

- Lines 5827-5887: tail of `smnBIF_CFG_DEV0_EPF7_1_*_DEFAULT`, covering MSI-X, SATA IDP, PCIe vendor-specific, AER, BAR, power-budget, DPA, ACS, and ARI capability defaults.
- Lines 5890-6296: `smnBIF_CFG_DEV1_EPF0_1_*`, `smnBIF_CFG_DEV1_EPF1_1_*`, and `smnBIF_CFG_DEV1_EPF2_1_*` endpoint-function configuration-space defaults.
- Lines 6297-7213: MSI-X table decoder defaults for AMDGFX, PSP, USB3_0, USB3_1, MP2, GBE0, and GBE1, using `smnPCIEMSIX_<IP>_MSIX_TBL_*_DEFAULT`.
- Lines 7214-7241: MSI-X pending-bit-array decoder defaults for those same IPs, using `smnPCIEMSIX_<IP>_MSIX_PBA_*_DEFAULT`.
- Lines 7242-8445: PCIe root-port/link configuration-space defaults for `smnBIFPLR0_*_DEFAULT` through `smnBIFPLR6_*_DEFAULT`.
- Lines 8446-8714: PCIe port/link-control defaults for `smnBIFP0_*_DEFAULT` through the first part of `smnBIFP3_*_DEFAULT`.

Most values are `0x00000000`, but the nonzero defaults encode PCI capability-list links, PCIe device/link capabilities, MSI message-control defaults, AER severity/masks, BAR control defaults, MSI-X vector-control masking, lane equalization defaults, and PCIe link-control tuning values.

## Address Blocks Covered

Address-block comments in this chunk divide the constants into these generated register-map regions:

- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, `epf1`, and `epf2`: endpoint PCI configuration defaults for device 1 functions 0-2. EPF0 has the widest visible surface, including VC, AER, secondary PCIe capability, 16 lane equalization registers, ACS, LTR, and ARI. EPF1 and EPF2 are shorter and omit several of the extended capability groups visible on EPF0.
- `nbio_nbif0_pciemsix_*_MSIXTDEC`: MSI-X table-entry decoder defaults for seven IP blocks. Each table decoder exposes repeated vectors with address low/high, message data, and vector control defaults. Vector-control defaults are mostly `0x00007f7f`, implying masked or reserved default vector-control bytes in packed table registers.
- `nbio_nbif0_pciemsix_*_MSIXPDEC`: compact MSI-X PBA decoder defaults with one low/high pair per IP, all zero in this chunk.
- `nbio_pcie0_bifplr0_cfgdecp` through `bifplr6`: seven repeated PCIe logical root-port configuration-space blocks. Each block includes bridge identity/class fields, bus/window registers, MSI, SSID/MSI-map, PCIe vendor-specific and VC capabilities, device serial number, AER/root error reporting, TLP prefix logs, secondary PCIe capability, per-lane equalization for lanes 0-15, ACS, LTR, DPC, L1 PM substates, and PCIe link margining capability/status/control defaults.
- `nbio_pcie0_bifp0_pciedir_p` through partial `bifp3`: PCIe port-direction/link-layer control defaults for transmit, replay, credits, flow control, error injection, RX, link controller, CDR, lane control, L1 PM substates, HPGI, BCH ECC, and TXCLK performance counter controls. BIFP3 is incomplete at the chunk boundary.

## Control Flow

There is no executable control flow. The effective behavior is compile-time substitution:

1. A consumer includes `nbio_7_0_default.h`.
2. Consumer code references one or more `smn..._DEFAULT` macros by exact generated name.
3. The compiler substitutes the literal reset/default value.
4. Runtime code may use that value for comparison, initialization, reset sequencing, power-management register programming, or hardware-state assumptions.

The header itself does not decide whether defaults are written to hardware; that behavior lives in consumers such as `amdgpu/nbio_v7_0.c`, `amdgpu/soc15.c`, and `pm/powerplay/hwmgr/smu10_inc.h`, which include this file.

## State Represented

The constants describe expected default state for several hardware-visible areas:

- PCI endpoint-function state: vendor/device/class fields, BARs, interrupt pins, MSI/MSI-X descriptors, PCIe capabilities, AER status/mask/severity/logs, ACS/ARI/LTR/DPA capability registers, and optional SATA capability/IDP registers for some functions.
- MSI-X state: per-IP MSI-X table entries, with address/data defaults cleared and vector-control defaults repeated across packed entries; PBA defaults are all zero.
- PCIe root-port state: bridge bus numbering and memory/IO windows, power-management capabilities, root/slot/link/device capabilities, MSI mapping, VC resource controls, error reporting, secondary PCIe lane equalization, L1 PM substates, DPC, and link margining controls/status.
- PCIe physical/link-direction state: TX/RX credits, replay and ACK latency controls, link training and width/speed controls, CDR/equalization coefficients, link-management masks, lane controls, L1 substates, HPGI, BCH ECC, and performance counting.

The file is stateless C text, but these values are part of the driver's model of hardware reset or default configuration state for NBIO 7.0 ASICs.

## Dependencies

Direct dependencies are convention-based:

- Register offsets for the same logical names live in `nbio_7_0_offset.h`; for example, BIFPLR offset macros use `cfgBIFPLR*_0_*` names while this file supplies matching `smnBIFPLR*_*_DEFAULT` values.
- Field-level bit definitions live in `nbio_7_0_sh_mask.h`; default constants here are whole-register values and do not define field masks or shifts.
- SMN address mappings live in `nbio_7_0_smn.h` and other sibling NBIO generated headers.
- Consumers include this header from AMDGPU and power-management code, notably `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- Correct use depends on exact generated names; token-pasted or hand-written macro references will fail at compile time if a `_DEFAULT` macro is renamed, omitted, or moved to a different ASIC-version header.

## Risks

- The chunk boundaries are not semantic. The first visible macro belongs to a DEV0 EPF7 block started before line 5827, and the last visible macro stops midway through BIFP3 link-controller defaults.
- The repeated blocks are highly regular but not perfectly identical. EPF0 has extra capability groups compared with EPF1/EPF2, USB3 contributes two MSI-X table/PBA instances, and BIFP3 is only partial in this chunk.
- Many nonzero values are capability-list pointers or packed bitfields. Changing a value without consulting the matching offset and sh/mask headers can silently corrupt PCIe capability-chain layout, error-reporting behavior, MSI/MSI-X masking, or link-training defaults.
- The BIFPLR0-BIFPLR6 families duplicate long PCIe root-port capability sets. A one-instance edit can create inconsistent behavior across ports unless intentionally ASIC-specific.
- Generated headers are brittle under manual edits. Any update must stay synchronized with `nbio_7_0_offset.h`, `nbio_7_0_sh_mask.h`, hardware register XML/source data, and downstream code that expects NBIO 7.0 names.
- Defaults are not access permissions. Several macros name status, log, error-injection, or captured-state registers whose runtime write/read semantics are determined by hardware and driver accessors outside this file.

## Unresolved Cross-Chunk References

- Previous chunk: owns the start of `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, including identity, BAR, PCIe capability, and MSI defaults before the line-5827 `MSIX_TABLE` tail.
- Next chunk: owns the remainder of `nbio_pcie0_bifp3_pciedir_p`, plus subsequent BIFP port-direction blocks after `smnBIFP3_PCIE_LC_STATE2_DEFAULT`.
- Companion generated headers: the offsets, masks, shifts, and SMN addresses needed to interpret these defaults are outside this chunk in `nbio_7_0_offset.h`, `nbio_7_0_sh_mask.h`, and `nbio_7_0_smn.h`.
- Runtime consumers: this chunk does not show how defaults are used. Inclusion sites in AMDGPU NBIO, SOC15, and SMU10 power-management code determine whether a macro is used for reset programming, comparison, or register-table construction.


### chunk_d70a5c4169eb_0004 lines 8715-11694

# Chunk Research: chunk_d70a5c4169eb_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`
Line range: 8715-11694

## Scope

This chunk is a generated NBIO 7.0 register-default header segment. It contains only C preprocessor `#define` constants and generated `// addressBlock:` comments. There are no C functions, structs, enums, assignments, loops, conditionals, inline helpers, or include-guard directives visible in this range.

The range starts in the middle of `nbio_pcie0_bifp3_pciedir_p`, after the first 43 `smnBIFP3_*` defaults were defined in the previous chunk, then covers complete PCIe port, NB, IOMMU, IOAPIC, RAS, PSP-RAS, IOAGR, SST, shadow, and root-port config-default blocks. It ends inside `nbio_pcie0_bifplr3_cfgdecp`, at `smnBIFPLR3_2_ROOT_CNTL_DEFAULT`; the rest of the `BIFPLR3_2` capability defaults continue after this chunk.

## APIs And Data Defined

The public API surface is 2,776 compile-time register-default macros of the form `<register>_DEFAULT <hex-value>`. These are default values only; register addresses, offsets, field masks, and shifts are provided by sibling generated headers.

Major groups in this line range include:

- Continuation of `smnBIFP3_PCIE_*` link-control defaults, including LC state, link-management, strap, L1 PM substate, BCH ECC, HPGI, and performance counter defaults.
- Complete `smnBIFP4_*`, `smnBIFP5_*`, and `smnBIFP6_*` port-directory templates. Each has 72 defaults covering PCIe port control, TX/RX counters and credits, flow control, error injection, NAK/LTR capture, link control/training/width/speed, CDR/lane/equalization controls, link-management masks, straps, L1 PM substate, BCH ECC, HPGI, HCNT, and TXCLK performance count.
- `smnPCIE_*`, `smnSWRST_*`, `smnCPM_*`, `smnRSMU_*`, `smnLNC*`, and SMU/PG control defaults under `nbio_pcie0_pciedir`. This block provides common PCIe controller, reset, power-management, link counter, performance, PRBS, and SMU-facing defaults.
- Two `nbio_iohub_nb_nbcfg_nb_cfgdec` groups, with `smnNB_NBCFG_*` and later `smnNB_NBCFG2_*` names for northbridge config registers, SMN index/data windows, PCI arbitration, memory/DRAM window registers, and performance count controls.
- Shadow config blocks for IOMMU, PCIE0 shadow 0-6, and NBIF1 shadow 0-1. These define small repeated config-header, BAR, sub-bus, IO/memory base-limit, and bridge-control defaults.
- A large `nbio_iohub_nb_misc_misc_cfgdec` block covering NB/IOHC misc config, refclock, peer-to-peer, bus numbering, DRAM/MMIO windows, IOHC glue clock gating, programmable bridge remap, interrupt/NMI/SMI/SCI/GIC controls, AER, CAM, VDM, stall controls, gateway/control registers, MSI-X, GPUIOV, HDP flush, RCC/BIF PF fields, BACO, VDDGFX, scratch, and debug/performance defaults.
- RAS and PSP-RAS config blocks defining leaf, bridge, parity, poison, correctable/uncorrectable counter, memory-control, CAKE, NBIF, SHUB, poison-status, RAS-control, and PSP-facing RAS defaults.
- Device-indirect, dummy, IOMMU indirect, IOAPIC indirect, and PCIe root-complex bridge indirect config blocks. These are mostly compact index/data/header templates.
- IOMMU L2, L2 index, L2B shadow, L2B PSP, L1 PCIE0, L1 IOAGR, L1 shadow, L1 PSP, L2A, L2A shadow, SMMU MMIO, and L2 MMIO blocks. These include PCI config identity/capability defaults, SMMU ID registers, control words, command queues, event/error queues, TLB controls, fault logging, interrupt controls, L1/L2 performance counters, privilege/security controls, clock gating, stall controls, and PSP/shadow views.
- IOAPIC config and shadow defaults, including ID/version/arbitration, interrupt table windows, EOI, index/data, configuration, and IRQ-pin assertion registers.
- `smnIOAGR_*` IOAGR config defaults for configuration headers, command/status, interrupt routing, MSI/MSI-X, memory ranges, PCIe capabilities, AER, lane equalization, ACS, multicast, DPC/RP-PIO, and ESM-like extension blocks.
- SST0 and SST1 core config defaults for PCI header, BAR, subsystem ID, base address, feature, and MSI capability registers.
- `smnBIFPLR0_2_*`, `smnBIFPLR1_2_*`, and `smnBIFPLR2_2_*` complete root-port/link-register config templates, plus the first 40 `smnBIFPLR3_2_*` defaults. The complete templates cover PCI/PCIe bridge header fields, PM/MSI/SSID, vendor-specific capability, VC, serial number, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, DPC, RP-PIO, and ESM defaults.

Most values are zero: 2,245 of the 2,776 defines in this range are `0x00000000`. The 531 non-zero defaults are the meaningful reset-contract values for capability-list topology, link capabilities/status, bridge windows, controller/reset controls, error masks/severity, clock gating, QoS, IOMMU/SMMU identity/control fields, IOAPIC versioning, lane equalization, and virtualization/doorbell/HDP behavior.

Representative non-zero defaults include:

- PCIe port/link values such as `PCIEP_PORT_CNTL` `0x00010009`, `PCIE_TX_CNTL` `0x00508000`, `PCIE_TX_REQUEST_NUM_CNTL` `0x02000000`, `PCIE_TX_REPLAY` `0x00900003`, `PCIE_TX_CREDITS_FCU_THRESHOLD` `0x03330333`, `PCIE_FC_P` `0x00000208`, `PCIE_FC_NP` `0x00000202`, `PCIE_ERR_CNTL` `0x00000500`, `PCIE_RX_CNTL` `0x01084000`, `PCIE_LC_CNTL` `0x40010030`, `PCIE_LC_TRAINING_CNTL` `0x94009880`, `PCIE_LC_LINK_WIDTH_CNTL` `0xda800006`, `PCIE_LC_N_FTS_CNTL` `0x00ff820c`, and `PCIE_LC_SPEED_CNTL` `0x04400100`.
- Common PCIe-controller and reset values such as `smnPCIE_CNTL_DEFAULT` `0x80e31000`, `smnPCIE_CONFIG_CNTL_DEFAULT` `0x0800010f`, `smnPCIE_CNTL2_DEFAULT` `0x0e000109`, `smnPCIE_LC_PM_CNTL_DEFAULT` `0x76543210`, `smnSWRST_GENERAL_CONTROL_DEFAULT` `0x02001002`, `smnSWRST_CONTROL_0_DEFAULT` `0x5600ff00`, `smnSWRST_CONTROL_1_DEFAULT` `0xc220ffff`, and `smnCPM_CONTROL_DEFAULT` `0x0080da00`.
- NB/IOHC defaults such as `smnIOHC_REFCLK_MODE_DEFAULT` `0x00000002`, `smnCFG_IOHC_PCI_DEFAULT` `0x00000001`, `smnSB_LOCATION_DEFAULT` `0x00020001`, `smnIOHC_GLUE_CG_LCLK_CTRL_0_DEFAULT` `0xffc00100`, programmable bridge remap values `0x00000009` through `0x00000042`, and `smnIOHC_INTR_CNTL_DEFAULT` `0x0000ff00`.
- IOMMU/SMMU values such as vendor/device IDs `0x00001022` and `0x000015d1`, `IOMMU_CAP_MISC` `0x00003000`, `IOMMU_CONTROL_W` `0x00002b01`, `IOMMU_MMIO_CONTROL0_W` `0x62201ada`, SMMU ID registers like `0x2d4f7fbf`, `0x0e739c10`, and `0x00000075`, plus repeated L1/L2 queue, control, and performance defaults.
- Root-port config defaults such as `INTERRUPT_LINE` `0x000000ff`, `PCIE_CAP_LIST` `0x0000a000`, `PCIE_CAP` `0x00000002`, `DEVICE_CNTL` `0x00002810`, `LINK_CAP` `0x00011c03`, `LINK_STATUS` `0x00000001`, `LINK_CAP2` `0x0000000e`, `LINK_CNTL2` `0x00000003`, `MSI_CAP_LIST` `0x0000c000`, VC resource defaults `0x000000fe` and `0x00000002`, AER masks/severity, and lane equalization defaults `0x00007f7f`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, grouped by `addressBlock` comments.

The practical consumer flow is indirect:

1. AMDGPU/NBIO code includes `nbio_7_0_default.h` alongside matching offset, mask, and SMN address headers.
2. Runtime code or generated tables select a `*_DEFAULT` macro for a register's expected reset value or initialization baseline.
3. Separate register-access code uses companion address and field metadata to read, compare, program, restore, or debug NBIO hardware state.

The repeated port, shadow, device-indirect, IOMMU, SST, and root-port groups imply loops or table-driven consumers outside this header. This chunk itself does not encode any iteration over BIF ports, root ports, queues, lanes, vectors, or IOMMU instances.

## State And Data Effects

This chunk has no mutable C state and performs no hardware reads or writes. It affects compilation by adding macro names to the translation unit's preprocessor namespace.

The hardware state modeled by these constants includes:

- PCIe port and controller reset state, including link training, link width/speed, low-power substates, straps, PRBS counters, performance counters, reset control, and SMU/power-management interaction points.
- NB/IOHC global configuration state, including bus numbering, memory windows, interrupt controls, remap controls, clock gating, fabric/glue controls, HDP flush, VDDGFX/BACO, mailbox-like windows, scratch/debug registers, and performance counters.
- PCIe/IOMMU/IOAPIC shadow and indirect access windows, including index/data pairs and bridge/header defaults.
- IOMMU/SMMU state across L1, L2, shadow, PSP, MMIO, and IOAGR-facing blocks, including identities, capability fields, command/event/error queue controls, TLB and fault logs, interrupt controls, security/privilege controls, and performance/stall controls.
- RAS and PSP-RAS state for poison, parity, leaf/cake/NBIF/SHUB, correctable/uncorrectable counters, and PSP-visible RAS control/status.
- Root-port PCIe configuration-space state for BIFPLR0-3, including bridge headers, PCIe/MSI/SSID/vendor/VC/AER/secondary/ACS/MC/L1 PM/DPC/RP-PIO/ESM capability defaults.

Changing these macros would not mutate hardware at include time, but it can change later driver behavior wherever a consumer uses defaults for programming, reset restore, register comparison, diagnostic dumps, or generated table construction.

## Dependencies

- Direct include users visible in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- Matching generated headers in the same directory provide the missing metadata: `nbio_7_0_offset.h`, `nbio_7_0_sh_mask.h`, and `nbio_7_0_smn.h`.
- Prefixes are part of the generated API contract. `smn*` names indicate SMN-addressed/generated NBIO symbols in this chunk; field-level access requires matching masks/shifts elsewhere.
- The address-block comments are not compiled, but they are useful generated metadata for grouping defaults by hardware block and for aligning this default header with the corresponding offset/mask/SMN headers.
- Runtime dependencies, including AMDGPU register access helpers, NBIO 7.0 initialization/reset code, PCIe link-management code, IOMMU code, RAS handlers, and power-management code, are outside this header.

## Risks And Invariants

- Numeric fidelity is the main invariant. These values are hardware reset/default contracts for NBIO 7.0; incorrect manual changes can silently alter PCIe link setup, IOMMU/SMMU behavior, RAS/error handling, reset sequencing, interrupt routing, clock gating, or root-port config topology.
- Macro spelling is API. Generated consumers or token-pasting logic may depend on exact names such as `smnBIFP6_PCIE_LC_CNTL7_DEFAULT`, `smnIOMMU_L1SHDW_IOAGR_*`, or `smnBIFPLR2_2_PCIE_LANE_15_EQUALIZATION_CNTL_DEFAULT`.
- Repetition does not imply interchangeability. BIFP4-6 look template-identical, BIFPLR0-2 are complete repeated templates, and many IOMMU/L1/L2/shadow groups have similar names, but values and block order must remain aligned with the hardware register database.
- Zero defaults are meaningful reset-state data. Treating zero-valued macros as absent would lose valid register defaults for status, counters, logs, masks, BARs, windows, and shadow registers.
- Capability-list and enhanced-capability-list defaults encode PCIe config-space topology. Changing one list pointer or capability default can make the generated root-port capability chain inconsistent with companion offset and mask headers.
- The chunk boundaries are incomplete at both ends. Analysis of this range alone cannot validate the full `BIFP3` port template or the full `BIFPLR3_2` root-port template.
- The duplicate address-block names later in the chunk, such as another `nbio_iohub_nb_nbcfg_nb_cfgdec` and `nbio_iohub_iommu_l2_iommul2cfg`, represent distinct generated macro-name families with `_2`-style names, not accidental duplicate definitions in this range.

## Unresolved Cross-Chunk References

- Lines before 8715 define the start of `nbio_pcie0_bifp3_pciedir_p`, including `smnBIFP3_PCIEP_RESERVED_DEFAULT` through `smnBIFP3_PCIE_LC_STATE2_DEFAULT`.
- Lines after 11694 define the remainder of `nbio_pcie0_bifplr3_cfgdecp`, including root status/capability, PCIe capability 2, MSI/SSID, vendor-specific, VC, AER, secondary PCIe, lane equalization, ACS, MC, L1 PM, DPC, RP-PIO, and ESM defaults.
- The include guard opening, file license, earlier NBIO 7.0 macro families, and final closing `#endif` are outside this requested range.
- Field meanings for non-zero constants require `nbio_7_0_sh_mask.h`; address resolution requires `nbio_7_0_offset.h` and `nbio_7_0_smn.h`.
- Actual runtime code paths that decide which defaults are written, restored, checked, or ignored are outside this generated header.
- The upstream hardware register database or generator that produced these defaults is not visible here, so the authoritative reason for individual opaque constants, block ordering, and repeated template differences remains external.


### chunk_058890c7a73c_0005 lines 11695-14591

# Chunk Research: chunk_058890c7a73c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`  
Line range: 11695-14591

## Scope

This chunk is a generated AMD NBIO 7.0 register-default header region. It contains 2,801 C preprocessor `#define` constants ending in `_DEFAULT`, with no functions, types, data objects, includes, or executable statements. The constants provide reset/default values for PCIe configuration-space blocks, root-complex and endpoint functions, RCC blocks, BIF PF/VF control blocks, GDC, SYSDEC, SYSHUB, strap, and MMIO index/data aliases.

The chunk begins inside an already-open `smnBIFPLR3_2` PCIe root-port block and ends inside an `mmEP_PCIE` endpoint block, so both boundaries depend on adjacent chunks for full block context.

## Visible Address Blocks

- Partial incoming `smnBIFPLR3_2_*` root-port defaults are visible from line 11695 until the next block marker at line 11826.
- `nbio_pcie0_bifplr4_cfgdecp` and `nbio_pcie0_bifplr5_cfgdecp` define complete `smnBIFPLR4_2_*` and `smnBIFPLR5_2_*` root-port PCIe configuration defaults.
- `nbio_pcie0_bifplr6_cfgdecp` defines `smnBIFPLR6_2_*` root-port PCIe defaults, followed by a small `nbio_iohub_nb_pciedummy1_pciedummy_cfgdec` dummy config block.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` define root-complex PCIe config defaults for `smnBIF_CFG_DEV0_RC2_*` and `smnBIF_CFG_DEV1_RC2_*`.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` through `dev0_epf7` define endpoint-function config defaults. EPF0 and EPF1 are longer than EPF2-EPF7 because they include ATS, Page Request, PASID, TPH requester, multicast, LTR, SR-IOV, and GPU IOV vendor-specific shadow/mailbox/framebuffer/scheduler defaults.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` through `dev1_epf2` define additional endpoint-function defaults for device 1.
- The lower portion contains `smnBIF_BX_PF1_*`, `smnGDC1_*`, `smnRCC_*`, and matching unprefixed `mm*` default aliases for SYS, SYSHUB, strap, and endpoint PCIe registers.

## APIs And Constants

The exported surface is a preprocessor macro API. Consumers can use symbolic constants such as `smnBIFPLR4_2_DEVICE_CNTL_DEFAULT`, `smnBIF_CFG_DEV0_EPF0_3_PCIE_SRIOV_SYSTEM_PAGE_SIZE_DEFAULT`, `smnBIF_BX_PF1_BX_RESET_EN_DEFAULT`, or `mmEP_PCIE_CNTL_DEFAULT` when initializing, comparing, documenting, or generating register reset values.

The naming convention encodes:

- Address space/prefix: `smn` for SMN-addressed constants, `mm` for MMIO-style constants.
- Logical block: for example `BIFPLR`, `BIF_CFG_DEV*_RC`, `BIF_CFG_DEV*_EPF*`, `RCC_EP`, `BIF_BX_PF`, `GDC`, `SYSHUB`.
- Register name: for example `DEVICE_CNTL`, `LINK_STATUS`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_DPA_STATUS`, `BIF_DOORBELL_GBLAPER1_LOWER`.
- Suffix: `_DEFAULT` marks the literal reset/default value.

Notable visible default patterns include:

- Root-port blocks commonly use PCIe capability defaults such as `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `DEVICE_CNTL_DEFAULT 0x00002810`, `LINK_CAP_DEFAULT 0x00011c03`, `LINK_CAP2_DEFAULT 0x0000000e`, and `LINK_CNTL2_DEFAULT 0x00000003`.
- Root-complex blocks use `PCIE_CAP_DEFAULT 0x00000042`, `LINK_STATUS_DEFAULT 0x00002001`, MSI message control `0x00000080`, VC0 resource status `0x00000000`, and AER capability list `0x20020000`.
- Endpoint-function blocks use endpoint-like defaults such as `DEVICE_CAP_DEFAULT 0x10000000`, `LINK_STATUS_DEFAULT 0x00000001`, MSI control `0x00000080`, BAR enhanced capability list `0x24000000`, BAR1 control `0x00000020`, DPA status `0x00000100`, ACS enhanced capability list `0x2b000000`, and ARI enhanced capability list `0x33000000`.
- DPA power allocation defaults appear both in config-space endpoint blocks as zeroes and in RCC/MMIO endpoint blocks as descending values `0x000000fa`, `0x000000c8`, `0x00000096`, `0x00000064`, `0x0000004b`, `0x00000032`, `0x00000019`, `0x0000000a`.
- BIF PF defaults include non-zero reset, BACO timing, VDDGFX aperture, doorbell aperture, HDP flush remap, GPUIOV config size, and pad-control defaults.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in the header. That order groups macros by generated `addressBlock` comments, which is significant for human review and for any generator or validation script that expects block adjacency.

The effective "flow" for a consumer is compile-time name substitution: a C file or another header includes this file, references a `_DEFAULT` macro, and the preprocessor replaces the macro with the literal hexadecimal value.

## State

No mutable state is declared. The chunk models hardware reset/default state as immutable compile-time constants. The state domains represented here include:

- PCI and PCIe configuration identity, command/status, bridge, BAR, capability-list, MSI/MSI-X, AER, VC, ACS, ARI, ATS, PASID, Page Request, TPH, LTR, SR-IOV, and vendor-specific registers.
- Root-complex, endpoint-function, root-port, dummy-device, RCC upstream/downstream, BIF PF/VF, GDC, SYSDEC, SYSHUB, and MMIO-index/data default values.
- Firmware/BIOS scratch defaults and graphics MMIO register CAM/remap defaults.
- Doorbell, HDP flush, mailbox, BACO, VDDGFX aperture, pad-control, and GPUIOV sizing defaults.

Most defaults are zero. The non-zero values are the operationally important entries because they encode reset enables, default capability links, PCIe link state, interrupt-line sentinel values, BAR controls, DPA allocation tables, bus-control defaults, and hardware aperture/remap defaults.

## Dependencies

The direct dependency is the C preprocessor. This chunk does not include other headers or refer to C symbols, but its macro names depend on the generated AMD ASIC register naming scheme used across the surrounding NBIO header set.

Likely consumers, inferred from the path and macro form, are AMDGPU NBIO/PCIe initialization, debug, register dump, or generated register-table code that needs reset/default values matching `nbio_7_0` register definitions. Exact consumers are outside this chunk.

The constants are also implicitly coupled to companion address and bitfield-mask headers for the same ASIC generation. This file gives default values only; it does not define register offsets, field shifts, masks, or access methods.

## Risks

- Generated-header drift is the main risk. A wrong literal compiles cleanly but can misdocument or misinitialize PCIe/NBIO behavior.
- Boundary splitting risk is present because the chunk starts inside `smnBIFPLR3_2` and ends inside `mmEP_PCIE` defaults. A per-file merge must preserve adjacent chunk context to avoid treating partial blocks as complete.
- Many repeated endpoint blocks differ by small values and capability coverage. Mechanical edits can accidentally copy a root-port, root-complex, or endpoint default into the wrong block while preserving valid C syntax.
- Several important non-zero defaults are easy to miss among zero-heavy data: link capability/status values, MSI control, AER masks/severities, BAR controls, DPA status/allocation, `BIF_BX_PF1_BX_RESET_EN_DEFAULT`, VDDGFX apertures, doorbell apertures, HDP remap flush controls, and pad controls.
- Duplicate logical blocks appear in both `smn...` and `mm...` forms. A consumer must choose the correct address space; these are not interchangeable even when register names and values look parallel.
- There is no type checking or field-level validation in the header. Any mismatch between macro names, default values, and companion register offsets/masks would only be caught by hardware tests, generated-data validation, or careful review.

## Unresolved Cross-Chunk References

- The start of the `smnBIFPLR3_2_*` block is in the previous chunk. This report sees only the tail beginning at `ROOT_CAP_DEFAULT`.
- Earlier `BIFPLR` root-port blocks and the beginning of `BIFPLR3_2` are outside this chunk, so the full root-port sequence and any generator pattern before line 11695 must be reconciled elsewhere.
- The file-level include guard, license, generation provenance, and any initial comments are outside this chunk.
- The chunk ends at `mmPCIE_F0_DPA_SUBSTATE_PWR_ALLOC_1_DEFAULT`; the rest of the `nbio_nbif0_rcc_ep_dev0_BIFDEC1` MMIO endpoint defaults continue in a later chunk.
- Companion headers defining addresses, offsets, masks, and shifts for these default macros are outside this chunk.
- Actual driver code that reads these macros or writes the corresponding registers is outside this chunk, so usage assumptions remain inferred from naming and path only.


### chunk_61e5a4a576f1_0006 lines 14592-14865

# Chunk Research: chunk_61e5a4a576f1_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`
Line range: 14592-14865

## Scope

This chunk is the closing segment of `nbio_7_0_default.h`. It contains preprocessor constants for NBIO 7.0 register reset/default values and the file-closing `#endif`. There are no C functions, structs, runtime branches, or executable statements in this range.

The first lines are a continuation of a PCIe endpoint/function register block that begins before line 14592. The remaining content is organized by generated `// addressBlock:` comments for NBIF/RCC/BIF/GDC/SYSHUB register domains.

## APIs and Exposed Definitions

The public surface is a collection of `#define` macros ending in `_DEFAULT`. Consumers include AMDGPU NBIO/PCIe code that needs symbolic reset/default register values paired with register address and bitfield headers.

Visible macro groups:

- PCIe endpoint/function defaults at lines 14592-14604, including DPA substate power allocations, PME control, endpoint PCIe TX/RX/error control, and link speed control defaults.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` at lines 14607-14614, defining downstream PCIe control, config, RX, bus, scratch, and reserved defaults.
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` at lines 14617-14623, defining downstream-port PCIe error/RX/link/strap/LTR message defaults.
- `nbio_nbif0_rcc_dev0_BIFPFVFDEC1` at lines 14626-14631, defining RCC PF/VF-visible defaults for error log, doorbell aperture enable, config memory size, reserved config, and IOV function identifier.
- `nbio_nbif0_rcc_dev0_BIFDEC1` at lines 14634-14666, defining RCC reset, BACO, peer register ranges, bus/config aperture, XDMA, bus number capture/listing, peer FB offsets, link control, requester-ID restore, LTR, and arbitration defaults.
- `nbio_nbif0_bif_bx_pf_BIFDEC1` at lines 14669-14735, defining BIF/BX PF defaults for indirect access, bus control, scratch, reset, interrupts, pad control, doorbell/FB enablement, pending transaction status, BACO exit timers, VDDGFX ranges, global doorbell apertures, HDP flush remap registers, ring-buffer registers, mailbox index, GPUIOV config sizes, and pad controls.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1` at lines 14738-14759, defining PF/VF-visible BIF status, atomic error, doorbell self-ring aperture, HDP coherency flush, GPU HDP flush request/done, transaction pending, mailbox message buffers, mailbox control/interrupt, and VMHV mailbox defaults.
- `nbio_nbif0_gdc_GDCDEC` at lines 14762-14775, defining GDC/doorbell/ATDMA/S2A/power-gating defaults.
- `nbio_nbif0_rcc_dev0_BIFDEC2` at lines 14778-14791, defining GFX MSI-X vector address/data/control defaults and PBA default.
- `syshub_mmreg_ind_syshubind` at lines 14794-14863, defining indexed SYSHUB defaults for SOCCLK/SHUBCLK dynamic scaling controls, DMA QoS and client controls, host client controls, clock-gating, idle/timer/scratch/mask registers, and NIC400 function-modifier registers.

Notable non-zero defaults in this chunk include:

- PCIe error control defaults of `0x00000500` for endpoint/downstream-port error control.
- Endpoint PCIe RX control default `0x01000000`.
- Downstream PCIe bus control default `0x00000080`.
- RCC reset enable `0x00008000`, peer register ranges `0xffff0000`, and common link control `0x00400000`.
- BX reset enable `0x00010003`, CLKREQB pad control `0x000008e0`, busy delay counter `0x0000003f`, BACO exit timers from `0x00000100` through `0x00000500`, VDDGFX aperture lower/upper ranges, doorbell global aperture ranges, HDP flush remap values `0x0000385c` and `0x00003858`, GPUIOV config sizes `0x00000008`, and final pad controls.
- Doorbell self-ring aperture control `0x00000100`.
- GDC SDP port controls `0x0000000f` and ATDMA misc control `0x04040001`.
- MSI-X vector control defaults `0x00000001`, likely meaning vectors reset masked or disabled depending on the associated bit definitions in companion headers.
- SYSHUB QoS defaults `0x0000001e`, DMA client control defaults `0x20200000`, clock-gating control `0x00082000`, HP timer `0x00000100`, MGCG controls `0x00000080`, and scratch default `0x00000040`.

## Control Flow

There is no runtime control flow. The only control-like construct is the terminating preprocessor `#endif` at line 14865, closing a guard or conditional region opened earlier in the file.

Compilation behavior is controlled entirely by inclusion of this header and macro expansion in dependent C sources. Register programming order, conditional ASIC handling, and masking are implemented outside this chunk.

## State and Data Model

The state represented here is hardware reset/default state for NBIO 7.0 register blocks. Each macro maps a register symbol to a 32-bit default literal.

State domains visible in the chunk:

- PCIe endpoint/downstream link state, PME, LTR, DPA power allocation, error, TX, RX, and speed/link controls.
- RCC state for reset, BACO, peer apertures, XDMA, requester IDs, bus numbering, FB offsets, and multi-host arbitration.
- BIF/BX PF state for resets, interrupts, doorbells, frame-buffer aperture enablement, BACO timing, VDDGFX apertures, HDP flush remapping, ring-buffer/mailbox state, GPUIOV sizing, and pad controls.
- PF/VF-visible BIF state for mailbox payloads, coherency flush, transaction pending, and doorbell self-ring aperture.
- GDC state for SDP ports, doorbell ranges, ATDMA, S2A, and power-gating controls.
- RCC MSI-X table/PBA defaults for GFX interrupt vectors.
- SYSHUB indexed register state for dynamic scaling, QoS, client controls, clock gating, idle/timing, and NIC400 bus fabric function modifiers.

Most defaults are zero, which implies disabled, unconfigured, empty, or reset state for many features. Non-zero values encode hardware policy defaults and should not be inferred without matching bitfield definitions.

## Dependencies

This chunk depends on companion generated register headers for meaning:

- Address headers provide the register addresses corresponding to these `mm...` and `ix...` symbols.
- Shift/mask headers provide bit interpretation for non-zero default literals.
- Consumers in AMDGPU NBIO/BIF/PCIe initialization code decide which defaults are actually written, read back, compared, or ignored.
- The `addressBlock` comments are generator metadata and rely on the broader generated register database for exact address-space layout.

The `mm` prefix indicates memory-mapped register defaults, while the `ix` prefix in the SYSHUB section indicates indirect/indexed register defaults. Correct use requires access through the matching direct or indirect register access path.

## Risks and Edge Cases

- This header defines generic macro names such as `mmPCIE_ERR_CNTL_DEFAULT`, `mmPCIE_RX_CNTL_DEFAULT`, `mmBUS_CNTL_DEFAULT`, and `mmINTERRUPT_CNTL_DEFAULT`. If multiple ASIC default headers are included together without namespacing discipline, macro collisions or redefinition warnings are possible.
- The range starts mid-block, so the owning `addressBlock` for lines 14592-14604 is outside this chunk. A merged report must resolve that context before assigning those endpoint PCIe defaults to a specific generated block.
- Non-zero defaults are opaque without masks. Misreading values like MSI-X vector control `0x00000001`, SYSHUB client controls `0x20200000`, VDDGFX aperture bounds, and pad controls could cause incorrect behavioral conclusions.
- Some defaults describe aperture/range bounds, for example VDDGFX and doorbell aperture lower/upper values. Treating them as simple scalar feature flags would be wrong.
- Line 14865 closes the header guard or conditional opened outside this chunk. Removing or moving this line would affect the whole generated header, but this chunk alone does not show the matching opener.

## Unresolved Cross-Chunk References

- The initial PCIe endpoint/function block begins before line 14592; the previous chunk should identify its `addressBlock` and earlier defaults.
- The header guard or conditional opened before this range is closed by line 14865; earlier chunks should name the guard macro.
- Companion address and shift/mask headers are required to decode these default literals into fields.
- Runtime users of these macros are outside this chunk. Cross-file research is needed to identify whether AMDGPU initialization writes these defaults directly, uses them for reset validation, or only exposes them as generated constants.

