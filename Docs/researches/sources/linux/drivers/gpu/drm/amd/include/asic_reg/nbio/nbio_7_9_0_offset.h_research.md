# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_33582c2c05f2_0001: lines 1-2714
- chunk_9dfaad31a6aa_0002: lines 2715-6016
- chunk_313ea02a2412_0003: lines 6017-9170
- chunk_d36b59bc96bc_0004: lines 9171-10004

## Synthesized Findings

### chunk_33582c2c05f2_0001 lines 1-2714

# Chunk Research: chunk_33582c2c05f2_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`
Line range: 1-2714

## Scope

This chunk is the opening slice of the generated AMD NBIO 7.9.0 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_7_9_0_OFFSET_HEADER` include guard, and defines C preprocessor constants for NBIF/BIF/RCC/GDC/PCIe configuration register offsets plus companion `*_BASE_IDX` base-segment selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover the early NBIF system decoder, RCC downstream/downstream-port/endpoint blocks, PF system and PF/VF-facing BIF registers, NBIO/BIF control registers, RCC straps, MSI-X table offsets, GDC registers, endpoint-function PCIe config space for EPF0 and EPF1, root-complex config space, and the start of a base-indexed EPF0 PCIe config-space register map. The chunk ends inside the repeated `GPUIOV_GFX3SCH` register family at `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFX3SCH_DW7`; its `_BASE_IDX` line and later `GFX3SCH_DW8`/subsequent families are outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named mostly with `reg` or `cfg` prefixes.
- `reg<REGISTER>` constants define register offsets used with SOC15/NBIO register-access helpers. Most have a paired `reg<REGISTER>_BASE_IDX` constant selecting the NBIO base segment.
- `cfg<REGISTER>` constants define byte offsets within PCIe configuration space style layouts. The visible `cfgBIF_CFG_DEV0_EPF0_*`, `cfgBIF_CFG_DEV0_EPF1_*`, and generic `cfgPCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` constants generally do not have local `_BASE_IDX` partners because they are config-space offsets, not SOC15 register-address entries.
- Lines 1-2714 contain 2,626 visible `#define` directives including the include guard. The visible base selector values are `0`, `1`, `2`, `3`, `4`, and `8`; base index `8` dominates the later PCIe config-space `regBIF_CFG_*` definitions, while early NBIF/RCC/GDC blocks use indexes `0` through `4`.
- Several names intentionally share offsets because PCIe configuration registers expose multiple fields in the same DWORD or because generated aliases describe different views of the same register. Examples include endpoint MSI fields around offsets `0x00a8`/`0x00ac`/`0x00b0`, root-complex config fields that share DWORD offsets, and DPA substate allocation aliases in the RCC endpoint block.

Major visible register families include:

- NBIF system decoder and scratch/register access aliases: `regBIF_BX0_PCIE_INDEX`, `DATA`, `INDEX2`, high-index variants, SBIOS/BIOS/driver/firmware scratch registers, BIF interrupt controls for RLC/VCE/UVD, and GFX MMIO register CAM/remap controls.
- RCC downstream/downstream-port/endpoint controls: PCIe reserved/scratch/control/config/RX/bus/cfg/strap registers, link-speed/link-control fields, LTR message reporting, endpoint interrupt/status, DPA capability/control/substate allocation, PME, TX/RX, requester ID, and error controls.
- PF/system BIF control: `regBIF_BX_PF0_MM_INDEX`/`MM_DATA`, RSMU index/data aliases, NBIO reset and interrupt registers, doorbell controls, BIF framebuffer enable, transaction-pending status, BACO timers, memory type controls, GFX address LUTs, function-access controls, HDP remap/flush controls, ATOMIC/SYSTEM/GFX access control, and global RAM-init/control/status registers.
- RCC device and strap registers: RCC status, interrupt status, function/master controls, BIF ring base/size/read/write pointer and watermarks, config window sizing, XDMA range, feature controls, bus/device/function lists, peer framebuffer offsets, link controls, requester-ID restore, and port/function strap registers.
- MSI-X and PF/VF-facing registers: four GFX MSI-X vector entries plus PBA, PF BME/atomic status, self-ring doorbell aperture base/control, HDP coherency flush controls, GPU HDP flush request/done, mailbox transmit/receive/control/interrupt registers, VMHV mailbox, and compute/memory partition capability/status registers.
- GDC registers: A2S/S2A control, tag allocation, SHUB interface control, NGDC clock/power gating, doorbell status, ATDMA miscellaneous control, and power-gating master/slave control registers.
- PCIe config-space constants for EPF0 and EPF1: standard header fields, BARs, power management, PCIe capability registers, MSI/MSI-X, advanced error reporting, TLP prefix logging, BAR enhanced capabilities, power budget, DPA, ACS, PASID, ARI, lane margining, and 32GT link capability/control/status registers.
- GPU IOV vendor-specific config constants: SR-IOV shadow, interrupt enable/status, reset control, HVVM mailbox, context/total-framebuffer/region fields, P2P-over-XGMI enable, VF framebuffer allocations for VF0-VF30, offset registers, UVD scheduling tables, GFX scheduling tables, and engine interrupt enable/status fields.
- Root-complex config-space register constants: type-1 header fields, bus-number and bridge windows, slot/root registers, PCIe capabilities, MSI, SSID, VC, device serial number, advanced error reporting, root error status/source IDs, DPA, ACS, resize BAR, and L1 PM substates.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed through C preprocessor expansion by NBIO implementation code.

The typical consuming flow is:

1. NBIO 7.9 code includes `nbio_7_9_0_offset.h` and the matching `nbio_7_9_0_sh_mask.h`.
2. Register-access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `WREG32_FIELD15_PREREG`, and `SOC15_REG_OFFSET` receive a symbolic `reg...` macro name.
3. The SOC15/NBIO helper infrastructure combines the selected NBIO instance, the macro's `_BASE_IDX` selector, and the offset value to derive the MMIO address.
4. The computed address is read, written, field-updated, or returned as an offset for later code.

This chunk therefore affects control flow indirectly. Incorrect offsets or base selectors can make later code program the wrong register while preserving compilation, changing NBIO initialization, PCIe indirect register access, framebuffer aperture enablement, HDP flush behavior, interrupt routing, doorbell aperture setup, partition status reporting, or PCIe config-space handling.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to derive hardware MMIO and PCIe configuration addresses.
- Hardware state reached by consumers includes NBIF scratch state, PCIe indirect index/data windows, BIOS/driver/firmware scratch registers, GFX MMIO remapping, RCC link/control/error state, BIF framebuffer access enablement, interrupt control, doorbell apertures, HDP coherency and flush state, BACO timers, GFX address LUTs, BIF ring pointers/watermarks, MSI-X table entries, GDC clock/power controls, PCIe capabilities, GPU IOV virtualization registers, and compute/memory partition capability/status registers.
- `*_BASE_IDX` values are part of the address contract. The same numeric offset can address a different NBIO segment if paired with a different base index.
- The generated naming convention is itself API surface because consumers often use token-pasted symbolic register names and the matching mask/shift macros.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` includes this header with `nbio_7_9_0_sh_mask.h` and uses visible chunk macros such as `regBIF_BX0_BIF_FB_EN`, `regRCC_DEV0_EPF0_RCC_CONFIG_MEMSIZE`, `regBIF_BX0_INTERRUPT_CNTL`, `regBIF_BX0_PCIE_INDEX2`, `regBIF_BX0_PCIE_DATA2`, `regBIF_BX0_PCIE_INDEX2_HI`, `regBIF_BX_PF0_GPU_HDP_FLUSH_REQ`, `regBIF_BX_PF0_GPU_HDP_FLUSH_DONE`, and partition-status/capability registers.
- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` includes this header and the matching mask header for NBIO 7.9 RAS interrupt integration, though the visible functions in that file mainly register interrupt source IDs rather than directly touching many offset macros.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`; this chunk only defines offsets and base selectors, not bit shifts or masks.
- Absolute address construction depends on generated NBIO base data in ASIC/IP offset headers and on AMDGPU SOC15 register helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, and field helpers such as `REG_GET_FIELD`/`REG_SET_FIELD`.
- Interrupt source IDs referenced by NBIO 7.9 users come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`, not from this offset header.
- Neighbor generated NBIO headers, especially other `nbio_7_*_offset.h` variants, are useful comparison points but are separate ASIC contracts; matching names do not guarantee matching offsets or base indexes.

## Risks And Invariants

- Numeric fidelity is the central invariant. This header is a generated hardware map; changing one offset or `_BASE_IDX` can silently redirect MMIO/config accesses.
- Offset and `_BASE_IDX` pairs must stay synchronized for `reg...` macros. A macro can compile with the wrong base selector and still target the wrong NBIO segment.
- The requested range has an expected dangling macro at the end: `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFX3SCH_DW7` appears on line 2714, while its `_BASE_IDX` partner is outside this chunk.
- The include guard opens in this chunk but closes at the end of the full file, so lines 1-2714 are not a standalone complete header.
- Duplicate offsets are sometimes intentional. PCIe config-space field names often share DWORD offsets, and generated aliases may describe separate semantic views of the same location.
- The distinction between `cfg...` byte offsets and `reg...` base-indexed register entries matters. Treating config-space offsets as SOC15 register offsets, or assuming every `cfg...` macro needs `_BASE_IDX`, would be a false validation failure.
- Block prefixes encode hardware topology and access domain. Confusing `BIF_BX0`, `BIF_BX_PF0`, `RCC_DEV0_EPF0`, `RCC_DEV0_EPF0_0`, root-complex `RC0`, endpoint `EPF0`/`EPF1`, or later VF-specific names can compile but address the wrong function, PF/VF scope, or config-space window.
- Manual edits are high risk because later driver code relies on exact token names and the matching sh/mask header. Regeneration from the authoritative register database is safer than local hand adjustment unless a hardware erratum explicitly requires it.

## Unresolved Cross-Chunk References

- The remainder of `nbio_7_9_0_offset.h` after line 2714 contains the missing `_BASE_IDX` for the final visible `GPUIOV_GFX3SCH_DW7` macro, the rest of the GPU IOV GFX scheduling table, additional EPF/VF/root-complex blocks, and the closing `#endif`.
- Field-level semantics for visible registers require `nbio_7_9_0_sh_mask.h`, which is outside this chunk.
- Absolute register addresses cannot be resolved from this chunk alone because the NBIO base segment table and SOC15 helper macro definitions live elsewhere.
- Runtime behavior is implemented outside this generated header, primarily in NBIO 7.9 implementation and RAS integration files plus common AMDGPU register-access infrastructure.
- The generator source or hardware register database explaining gaps, aliasing, base-index choices, and block ordering is not present in this chunk.


### chunk_9dfaad31a6aa_0002 lines 2715-6016

# Chunk Research: chunk_9dfaad31a6aa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`  
Line range: 2715-6016

## Scope

This chunk is a middle slice of the generated NBIO 7.9.0 register-offset header. It contains only C preprocessor `#define` constants and generated address-block comments. The chunk starts inside the `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` macro sequence, defines the full `BIF_CFG_DEV0_EPF1_0` PCI configuration-space block, several RCC and BIF blocks, the full 256-entry MSI-X table-offset block and 8-entry PBA block, and ends inside the `bif_misc` PF/VF base-address sequence.

There are no functions, structs, enums, includes, inline helpers, loops, or runtime branches in this range. The exported surface is 3,254 macros: 1,627 register-offset macros paired one-for-one with 1,627 `_BASE_IDX` macros.

## APIs And Exports

- `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` continues from the previous chunk and covers GPU IOV graphics scheduler dwords for `GFX3SCH` tail through `GFX7SCH`, plus GPUIOV engine A/B interrupt enable and status offsets.
- `regBIF_CFG_DEV0_EPF1_0_*` belongs to `aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` at base address `0x10141000`. It exports PCI config/header offsets for EPF1: vendor/device ID, command/status, BARs, ROM, capabilities, power-management, PCIe, MSI/MSI-X, vendor-specific extended capability, AER, BAR capability controls, power budget, DPA, ACS, PASID, and ARI.
- `regRCC_DEV0_1_*`, `regRCC_EP_DEV0_1_*`, `regRCC_DWN_DEV0_1_*`, and `regRCC_DWNP_DEV0_1_*` belong to RCC port decode blocks under base address `0x10131000`. They expose root-complex/common, endpoint, downstream, and downstream-port PCIe control, status, strap, DPA, requester-ID, LTR, link-speed, and error-control offsets.
- `regRCC_PFC_AMDGFX_RCC_PFC_*` belongs to `aid_nbio_nbif0_rcc_pfc_amdgfx_RCCPFCDEC` at base `0x10134000`. It exports LTR, PME restore, sticky restore, and auxiliary-power control offsets.
- `regPCIEMSIX_VECT0_*` through `regPCIEMSIX_VECT255_*` belong to `aid_nbio_nbif0_pciemsix_0_usb_MSIXTDEC` at base `0x10168000`. Each vector exports four offsets: `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`, running contiguously from `0x1a000` through `0x1a3ff`.
- `regPCIEMSIX_PBA_0` through `regPCIEMSIX_PBA_7` belong to `aid_nbio_nbif0_pciemsix_0_usb_MSIXPDEC` at base `0x10169000`, covering pending-bit-array offsets `0x1a400` through `0x1a407`.
- `regSUM_INDEX`, `regSUM_DATA`, and `regSUM_INDEX_HI` belong to `aid_nbio_nbif0_bif_swus_SUMDEC` at base `0x1013b000`.
- `regRCC_STRAP1_RCC_*` and `regRCC_DEV[0-2]*_STRAP*` belong to `aid_nbio_nbif0_rcc_strap_rcc_strap_internal` at base `0x10100000`. They export port straps, BIF straps, and per-device/per-function strap offsets for DEV0 EPF0-EPF7, DEV1 EPF0-EPF1, and DEV2 EPF0-EPF2.
- `regHARD_RST_CTRL`, `regSELF_SOFT_RST*`, `regBIF_*RST*`, `regBIF_*INTR_*`, `regDEV0_PF*_FLR_RST_CTRL`, `regDEV0_PF*_D3HOTD0_RST_CTRL`, and D-state value macros belong to `aid_nbio_nbif0_bif_rst_bif_rst_regblk` at base `0x10100000`.
- `regREGS_ROM_OFFSET_CTRL`, `regNBIF_STRAP_BIOS_CNTL`, `regDOORBELL0_CTRL_ENTRY_0` through `_20`, and AID/VF/PF base-address macros belong to `aid_nbio_nbif0_bif_misc_bif_misc_regblk` at base `0x10100000`. The visible AID base-address sequence covers VF0-VF7 plus the beginning of PF entries.
- Every register macro has a matching `<name>_BASE_IDX` macro with value `8`, indicating the register base-index selector used by AMDGPU register access helpers.

These macros are include-time constants only. Consumers refer to them by name after including this header; there is no object-code symbol linkage.

## Control Flow

This chunk has no executable control flow. The compile-time structure is a linear stream of generated definitions:

1. Continue the EPF0 GPUIOV vendor-specific capability sequence from an earlier chunk.
2. Emit complete EPF1 PCI config-space offsets.
3. Switch through RCC control/endpoint/downstream/PFC address blocks using generated `// addressBlock:` comments.
4. Emit a large regular MSI-X table sequence, then its PBA block.
5. Emit SUM, RCC strap, BIF reset, and BIF miscellaneous blocks.
6. End mid-sequence in the PF base-address portion of `bif_misc`.

Ordering has no runtime semantics in C, but it is important for generated-header review. The vector table and AID/VF/PF address groups rely on stable contiguous numeric patterns that make generator drift visible in diffs.

## State And Data Model

The state modeled here is NBIO register address metadata, not mutable driver state. Each register contributes two preprocessor values:

- `reg...` macro: a register offset literal such as `0x10400`, `0x1a000`, or `0xcdc4`.
- `reg..._BASE_IDX` macro: the base-index selector, consistently `8` throughout this chunk.

Important data patterns visible in the chunk:

- Several PCI config-space register names intentionally share the same dword offset because they represent fields within the same PCI configuration dword. Examples include EPF1 `VENDOR_ID` and `DEVICE_ID` at `0x10400`, `COMMAND` and `STATUS` at `0x10401`, class-code fields at `0x10402`, MSI 32-bit/64-bit aliases around `0x1042a` through `0x1042d`, and DPA substate allocations packed into `0x10498` and `0x10499`.
- MSI-X table offsets are fully regular: vector `N` starts at `0x1a000 + 4*N`, with dwords ordered `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, `CONTROL`.
- MSI-X PBA offsets are contiguous at `0x1a400` through `0x1a407`.
- RCC strap offsets are sparse by design. Some strap numbers are absent from visible sequences, for example EPF strap lists often skip selected strap indices while preserving the hardware address numbering.
- BIF reset/control offsets cluster around `0xe000` through `0xe230`, separating reset controls, interrupt status, interrupt masks, PF FLR reset, PF D-state values, D3HOTD0 reset controls, and port D-state value.
- BIF miscellaneous doorbell entries run contiguously from `regDOORBELL0_CTRL_ENTRY_0` at `0xcd00` through `_20` at `0xcd14`.
- The visible VF base-address table repeats a 16-dword layout per VF from VF0 through VF7: AID0-AID3 base addresses, AID0-AID3 XCC0/XCC1 base addresses, then AID0 NBIF/ATHUB/IH/HDP base addresses. PF base-address entries begin at `0xcdc0` and continue beyond this chunk.

## Dependencies

This chunk depends on the rest of `nbio_7_9_0_offset.h` for:

- The include guard and file-level comments, which are outside this line range.
- Earlier EPF0 and GPUIOV definitions that establish the beginning of the sequence continued at line 2715.
- Later `bif_misc` PF base-address macros that complete the sequence started near the end of this chunk.
- The generated naming convention shared by the surrounding NBIO 7.9.0 offset header.

External consumers typically pair these offset macros with AMDGPU register access macros and with matching mask/shift headers in the same ASIC register tree. This chunk itself has no local include directives and no direct C dependencies beyond the preprocessor.

## Risks And Fragility

- This file is almost certainly generated from hardware register specifications. Manual edits to offsets or base-index values can silently point driver accesses at the wrong NBIO register.
- Packed PCI config dword aliases are easy to mistake for duplicate-definition errors. Shared offsets are expected for fields within the same dword and should be checked against matching mask/shift definitions before changing.
- The MSI-X vector table is highly repetitive. A one-off skipped vector, reordered dword, or incorrect offset would break interrupt table programming while remaining syntactically valid C.
- The `_BASE_IDX` value is uniformly `8` in this chunk. Any isolated change to a base-index macro would be suspicious and should be validated against the generated address-space map.
- Address-block comments do not affect compilation, but they carry the only visible grouping metadata. Moving definitions across block comments can mislead reviewers and downstream generated-report tooling.
- RCC strap sequences are sparse and not safely inferable from arithmetic alone. Missing strap numbers may be intentional hardware holes rather than omissions.
- The chunk boundaries split macro pairs/sequences: line 2715 is only the `_BASE_IDX` partner for a register macro defined at line 2714, and line 6016 defines a register whose `_BASE_IDX` partner appears at line 6017. Chunk merge logic must preserve both sides.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to interpret the complete `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` block and to pair `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFX3SCH_DW7` at line 2714 with its `_BASE_IDX` at line 2715.
- The following chunk is needed to complete the `regAID*_PF_BASE_ADDR` and related PF/XCC base-address sequence; this chunk ends at `regAID1_XCC0_PF_BASE_ADDR` without its `_BASE_IDX`.
- Matching `nbio_7_9_0_sh_mask.h` definitions are needed to understand field-level meaning for packed offsets such as EPF1 PCI config fields, DPA substate allocation dwords, RCC straps, reset controls, and interrupt status/mask registers.
- Driver usage sites are outside this generated header. The behavioral impact of any specific macro depends on AMDGPU NBIO, PCIe, SR-IOV, reset, MSI-X, and doorbell setup code that includes this file.
- This report intentionally does not update checklist or merged per-file report state.


### chunk_313ea02a2412_0003 lines 6017-9170

# Chunk Research: chunk_313ea02a2412_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`
Line range: 6017-9170

## Scope And Role

This chunk is a middle slice of an AMDGPU NBIO 7.9.0 register-offset header. It contains only preprocessor constants: register/config-space offset macros and their companion `_BASE_IDX` macros. There are no C functions, structs, enums, includes, or executable control flow in this range.

The chunk exports part of the header's public macro API for code that programs NBIO, BIF, RCC, GDC, IOHUB, IOMMU L2, RAS, PCIe root-complex config space, and SR-IOV VF config/register windows. Consumers are expected to include the whole header and use these names with AMDGPU register access helpers that combine a symbolic register offset with the matching base index.

## API Surface

The visible API is a dense set of `#define` constants. In this chunk there are 2,954 `#define` lines: 1,894 value macros and 1,060 `_BASE_IDX` companion macros. Most value macros use the `reg...` namespace for MMIO/SMN-style registers; PCI configuration-space offsets use `cfg...`, mainly `cfgBIF_CFG_DEV0_*`.

The chunk starts inside a previous address-block table with AID PF base-address and BIFC doorbell/NBIO control definitions, including:

- `regAID1_XCC1_PF_BASE_ADDR` through `regAID3_XCC1_PF_BASE_ADDR`
- `regNBIF_RRMT_CNTL`
- `regBIFC_DOORBELL_ACCESS_EN_PF` and `regBIFC_DOORBELL_ACCESS_EN_VF0` through `VF7`
- BIFC/NBIF control, performance counter, PASID, power-gating, SDP, virtual-wire, timeout-detection, and A2S registers from offsets around `0xe800` through `0xeb05`

After that partial opening, the chunk contains complete or mostly complete address blocks:

- RCC downstream/downstream-port/endpoint/device BIFDEC1 blocks at base `0x10120000`, with `regRCC_DWN_*`, `regRCC_DWNP_*`, `regRCC_EP_*`, and `regRCC_DEV0_*` offsets for PCIe control, straps, DPA power allocation, LTR, requester ID, peer address ranges, bus numbering, and link/common control.
- BIF BX system and PF/VF decode blocks at base `0x10120000`, with `regBIF_BX1_*`, `regBIF_DOORBELL_*`, `regBIF_BUSNUM_*`, `regBIF_VF_RB_*`, `regBIF_OUTSTANDING_*`, `regBIF_SBIOS_SCRATCH_*`, and mailbox/HDCP/interrupt/pending-control style registers.
- RCC strap block `aid_nbio_nbif0_rcc_strap_BIFDEC1:1`, including strap, fuse, bifunction, BAR, interrupt, DPA, speed, and PCIe capability-adjacent macros.
- GDC/SION/GDC reset/security blocks, including `regS2A_*`, `regGDC1_*`, `regHST_SION_*`, `regGDC_RST_*`, and related control/status macros.
- Syshub direct MMREG and IOHUB NB config/misc/RAS config blocks, including NB memory aperture/top-of-DRAM, CAM, DMA-drop logs, trap request/response windows, trap matchers `TRAP0` through `TRAP15`, parity/RAS status and action controls, poison/syncflood/NMI/APML controls, and PCIe port A-G/NBIF1 event macros.
- Device-indirect and root-bridge indirect config windows, with one steering-control macro per `PCIE0devindcfg0` through `PCIE0devindcfg6`, `NBIF1devindcfg0`, `intSBdevindcfg0`, and three RC SMN index/data macros per `PCIE0rcbdg_indcfg0` through `PCIE0rcbdg_indcfg6` plus `NBIF1rcbdg_indcfg0`.
- IOMMU L2A and L2B-indexed config blocks, with `regL2_*`, `regL2A_*`, `regL2B_*`, and `regPPR_CONTROL` offsets for performance counters, cache/TLB controls, credit controls, page-size controls, power/clock gating, ECO, and error-rule controls.
- PCI config-space tables for `cfgBIF_CFG_DEV0_RC_*` and `cfgBIF_CFG_DEV0_EPF0_VF0_*` through `VF7_*`, covering standard PCI header offsets, PCIe capability offsets, MSI/MSI-X, vendor-specific extended capability, AER status/mask/severity/header-log/TLP-prefix-log fields, ATS, and ARI.
- VF0 BIF/RCC per-function register blocks at the end of the chunk, including `regBIF_BX_DEV0_EPF0_VF0_*` mailbox, HDP flush, doorbell aperture, BME/atomic error, MM_INDEX/MM_DATA, and RCC config/memsize/function identifier macros.

The final visible address block, `aid_nbio_nbif0_rcc_dev0_epf0_vf0_BIFDEC2`, begins at line 9168 and only exposes `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO` within this chunk. Its remaining vector/PBA definitions continue in the next chunk.

## Control Flow

There is no runtime control flow. The only sequencing is declarative:

1. Address-block comments name the hardware decode region and usually state a base address.
2. Each hardware register/config field is emitted as a value macro.
3. Most `reg...` value macros are followed immediately by `<name>_BASE_IDX`, identifying the register-access base index used by generated AMDGPU access macros.
4. `cfg...` PCI config-space macros mostly do not have `_BASE_IDX` companions because they are plain config offsets within a PCI function's config space.

Ordering still matters for human and generated-code maintenance. Blocks group related registers and repeated VF/port tables appear in monotonic order. Consumers should not infer behavior from order, but table generators and review tooling may rely on these blocks staying coherent.

## State And Data Model

This header fragment models hardware state as symbolic offsets, not software-owned state. The important data relationships are:

- Register access base index `8` dominates most NBIO/RCC/BIF/IOHUB definitions in this chunk. Other visible base indices include `0`, `1`, `2`, `4`, and `5`, matching different register aperture families inherited from the full header's generated address map.
- The same offset can intentionally have multiple names where a hardware register overlays multiple capability fields. Examples in this chunk include DPA and PME fields around RCC EP offsets `0x8d6a`-`0x8d72`, and PCI MSI fields such as `MSI_MSG_ADDR_HI`/`MSI_MSG_DATA`, `MSI_MASK`/`MSI_MSG_DATA_64`, and `MSI_MASK_64`/`MSI_PENDING`.
- PCI config tables for VF0 through VF7 are structurally identical. The macro prefix selects a virtual function, while the offset values remain the same within each function's config-space view.
- RAS and trap blocks encode repeated numbered resources: `TRAP0` through `TRAP15`, `TRAP_REQUEST_DATA0` through `DATA15`, `TRAP_RESPONSE_DATA0` through `DATA15`, and PCIe port event groups for ports A-G plus NBIF1 port A.
- Several block comments show large external base addresses such as `0x13b10000`, `0x13b20000`, `0x13b31000`, `0x15700000`, and `0x13f01000`, while the macros themselves expose encoded offsets such as `0xe84000`, `0xe88000`, `0xe8c403`, `0x1580000`, and `0xf80448`.

## Dependencies

This chunk has no direct source-level dependencies other than the enclosing header guard and the rest of the generated header. Practical dependencies are external:

- AMDGPU NBIO/BIF/RCC code includes this header to obtain symbolic offsets for ASIC version 7.9.0.
- Register access helpers in the driver depend on `_BASE_IDX` values being paired correctly with `reg...` offsets.
- PCIe/SR-IOV paths depend on the `cfgBIF_CFG_DEV0_RC_*` and `cfgBIF_CFG_DEV0_EPF0_VF*_ *` offsets matching the hardware PCI config layout.
- RAS, IOMMU, interrupt, power-management, doorbell, mailbox, trap, and performance-monitoring code may depend on subsets of these macros by name.

The bitfield masks/shifts are not in this offset header. They are usually supplied by a matching `_sh_mask.h` generated header or by local driver code. Correct use therefore requires combining this file with the matching mask header and the driver's ASIC-specific register-access conventions.

## Risks

- Because this is generated hardware-address data, a wrong constant can cause register accesses to hit the wrong hardware block. That risk is high for overlapping names because duplicate offsets are sometimes intentional and sometimes could hide generator mistakes.
- The chunk boundary cuts through tables at both ends. The starting AID/BIFC block began before line 6017, and the final VF0 GFXMSIX block continues after line 9170. A merged report should not treat either as complete based only on this chunk.
- The VF0-VF7 config-space tables are repetitive. Manual edits are error-prone: one missing or shifted offset in a single VF table would be easy to miss by visual review.
- `cfg...` MSI aliases deliberately reuse offsets for 32-bit and 64-bit MSI layouts. Consumers must choose the right symbolic name for the active capability encoding instead of assuming every macro maps to a unique storage location.
- The address-block `aid_nbio_nbif0_rcc_strap_BIFDEC1:1` contains a colon suffix. Any tooling that parses address-block names using simple identifier assumptions may mishandle this block name.
- Some names use mixed prefix conventions such as `regPCIE0PortA...`, `regParity...`, `regErrEvent...`, and `cfgIRQ_BRIDGE_CNTL`. Consumers that generate lookup tables from prefixes should not assume all register macros start with a small fixed set of subsystem prefixes.

## Unresolved Cross-Chunk References

- Lines before 6017 contain the file prologue and the beginning of the address map, including the block that defines AID/VF base-address macros immediately preceding the first visible line here. The first visible macro, `regAID1_XCC0_PF_BASE_ADDR_BASE_IDX`, is the `_BASE_IDX` companion for a value macro outside this chunk.
- The opening BIFC/NBIO register sequence likely belongs to an address block whose comment appears in the previous chunk; this chunk alone does not identify that block's base address.
- The final `aid_nbio_nbif0_rcc_dev0_epf0_vf0_BIFDEC2` block is incomplete in this chunk. Later lines define the rest of the GFXMSIX vector address/data/control and PBA macros.
- Matching bitfield mask/shift definitions are outside this file or in another generated header and are required to understand individual register fields beyond their offsets.
- Runtime call sites that consume these symbols are outside this chunk; this report can identify exported macro names and hardware domains but not which driver paths actively read or write each register.


### chunk_d36b59bc96bc_0004 lines 9171-10004

# Chunk Research: chunk_d36b59bc96bc_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`
Line range: 9171-10004

## Scope

This chunk is the final slice of the generated NBIO 7.9.0 register-offset header. It starts inside the `aid_nbio_nbif0_rcc_dev0_epf0_vf0_BIFDEC2` block, at the `BASE_IDX` macro for `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO`, and ends with the file's closing `#endif` for `_nbio_7_9_0_OFFSET_HEADER`.

The range is C preprocessor data only. It defines register offset macros and companion `*_BASE_IDX` segment selector macros for NBIO/NBIF virtual-function register blocks. There are no structs, functions, enums, inline helpers, or executable statements.

Visible register coverage includes the tail of VF0 RCC GFX MSI-X registers, then complete repeated blocks for VF1 through VF7:

- BIF PF/VF decode registers for BME status, atomic error logging, doorbell self-ring GPA aperture, HDP coherency flush/invalidate controls, GPU HDP flush request/done, transaction pending, optional graphics address LUT bypass, and PF/VF mailbox buffers.
- System PF/VF decode registers `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC PF/VF decode registers for RCC error logging, doorbell aperture enable, configured memory size, reserved configuration, and IOV function identifier.
- RCC BIFDEC2 GFX MSI-X table registers for vectors 0-3 and the pending-bit array.

The chunk contains 719 `#define` lines: 359 offset-style macros and 360 `*_BASE_IDX` macros. The one-extra base-index macro is expected because the requested line range begins at line 9171, while the matching VF0 `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO` offset macro is on line 9170 outside this chunk.

## APIs And Data Defined

The macro API surface follows the generated AMD register naming convention:

- `regBIF_BX_DEV0_EPF0_VF<n>_<REGISTER>` gives the register offset for BIF/NBIF PF/VF and system decode registers.
- `regRCC_DEV0_EPF0_VF<n>_<REGISTER>` gives the register offset for RCC PF/VF and GFX MSI-X registers.
- `reg..._BASE_IDX` gives the base-address segment selector to combine with the offset through SOC15/NBIO register access helpers.

The repeated VF1-VF7 BIF PF/VF decode shape is:

- Status/error and aperture registers: `BIF_BME_STATUS` at `0x00eb`, `BIF_ATOMIC_ERR_LOG` at `0x00ec`, `DOORBELL_SELFRING_GPA_APER_BASE_HIGH/LOW` at `0x00f3/0x00f4`, and `DOORBELL_SELFRING_GPA_APER_CNTL` at `0x00f5`.
- HDP coherency controls: `HDP_REG_COHERENCY_FLUSH_CNTL` at `0x00f6`, `HDP_MEM_COHERENCY_FLUSH_CNTL` at `0x00f7`, flush-only at `0x00f9`, invalidate-only at `0x00fa`, `GPU_HDP_FLUSH_REQ` at `0x0106`, and `GPU_HDP_FLUSH_DONE` at `0x0107`.
- Transaction and address mapping state: `BIF_TRANS_PENDING` at `0x0108` and `NBIF_GFX_ADDR_LUT_BYPASS` at `0x0112`.
- Mailbox registers: transmit dwords `0x0136`-`0x0139`, receive dwords `0x013a`-`0x013d`, `MAILBOX_CONTROL` at `0x013e`, `MAILBOX_INT_CNTL` at `0x013f`, and `BIF_VMHV_MAILBOX` at `0x0140`.

The repeated VF1-VF7 system decode shape is `MM_INDEX` at `0x0000`, `MM_DATA` at `0x0001`, and `MM_INDEX_HI` at `0x0006`.

The repeated VF1-VF7 RCC PF/VF shape is `RCC_ERR_LOG` at `0x0085`, `RCC_DOORBELL_APER_EN` at `0x00c0`, `RCC_CONFIG_MEMSIZE` at `0x00c3`, `RCC_CONFIG_RESERVED` at `0x00c4`, and `RCC_IOV_FUNC_IDENTIFIER` at `0x00c5`.

The repeated RCC GFX MSI-X BIFDEC2 shape, visible for the tail of VF0 and complete for VF1-VF7, is four vectors with `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` at `0x0400`-`0x040f`, plus `GFXMSIX_PBA` at `0x0800`.

Base-index values are part of the API contract:

- BIF PF/VF decode and RCC PF/VF decode registers use base index `2`.
- System decode `MM_INDEX`/`MM_DATA`/`MM_INDEX_HI` registers use base index `0`.
- RCC GFX MSI-X registers in this NBIO 7.9.0 header use base index `4`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by other C files.

The indirect consuming flow is:

1. A driver source includes `nbio/nbio_7_9_0_offset.h` and usually the paired `nbio/nbio_7_9_0_sh_mask.h`.
2. Register access macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_EXT`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET` paste or pass a symbolic register macro.
3. The SOC15 register-address layer combines the register offset with its generated base-index value and the selected NBIO instance.
4. The resulting address is used for NBIO MMIO reads/writes, interrupt setup, doorbell setup, HDP flush remapping, or SR-IOV virtual-function register access.

This chunk affects control flow only indirectly: an incorrect offset or base index can make later register access read or write the wrong NBIO register, which can alter VF mailbox handling, HDP coherency flushing, doorbell programming, MSI-X delivery, memory-size reporting, or error handling.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state locations.

State represented by the visible macros includes:

- Per-VF PCIe/NBIO status and error state through BME status, atomic error log, transaction-pending, and RCC error log registers.
- Doorbell and self-ring aperture state through BIF and RCC doorbell aperture registers.
- HDP coherency state through register/memory flush and invalidate controls, including request/done handshakes.
- PF/VF mailbox state through transmit/receive message buffers and interrupt/control registers.
- Indexed MMIO access state through `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- GFX MSI-X state through vector address/data/control entries and the pending-bit array.

Consumers in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` use this generated header for NBIO 7.9.0 register programming. One visible direct use of the PF/VF register family is `nbio_v7_9_set_reg_remap()`, which derives the remapped MMIO offset from `regBIF_BX_DEV0_EPF0_VF0_HDP_MEM_COHERENCY_FLUSH_CNTL` when running as SR-IOV VF or with larger page sizes. The RAS manager source also includes this header but the visible RAS functions in that file mostly register interrupt IDs rather than directly touching this chunk's VF macros.

## Dependencies

- Direct source consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`.
- The paired bitfield header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`; it defines masks and shifts for fields inside many registers whose offsets are declared here.
- Register access depends on AMDGPU SOC15 helpers and NBIO IP plumbing, including `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_EXT`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET`.
- Absolute addresses depend on generated NBIO base-address tables selected by the `*_BASE_IDX` values. This header only exposes offsets and segment indexes, not the segment base values.
- Interrupt source IDs used by nearby NBIO code come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`.
- Related generated NBIF headers, such as `include/asic_reg/nbif/nbif_6_3_1_offset.h`, contain similar VF register layouts but may differ in base-index values. They should not be treated as interchangeable with this NBIO 7.9.0 map.

## Risks And Invariants

- The primary invariant is exact generated hardware-map fidelity. Numeric offsets and base indexes must match the ASIC register database.
- Offset/base-index pairs must remain paired. This chunk begins with `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO_BASE_IDX`, whose offset macro is immediately before the chunk at line 9170. A chunk-local pairing check must account for that boundary.
- VF1-VF7 blocks are intentionally repetitive. Copy/paste or regeneration errors that mix a `VF<n>` prefix with a different VF block would compile but target the wrong virtual-function register.
- The same offsets repeat across VFs by design because each block is selected by naming and base-address routing, not by unique per-VF literal offsets in this header.
- Base index `4` for NBIO 7.9.0 GFX MSI-X registers is notable. Similar NBIF headers may use different values, so cross-family comparisons must not automatically normalize it.
- The file closes at line 10004. Removing or moving the closing `#endif` would break the include guard for the entire generated header, not just this chunk.
- These macros are token-pasting API names as well as data. Renaming, changing prefix order, or changing suffixes can break consumers even if the numeric values remain unchanged.
- Field-level semantics cannot be inferred from the offset header alone. Correct writes also require matching masks, shifts, reset values, and hardware sequencing from the paired mask header and driver code.

## Unresolved Cross-Chunk References

- The offset macro paired with the first line of this chunk, `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO`, is on line 9170 in the previous chunk.
- The opening license and include guard for `_nbio_7_9_0_OFFSET_HEADER` are at the start of the file, outside this chunk; this chunk only contains the final `#endif`.
- Full VF0 BIF/RCC context is in previous chunks. This chunk includes only the tail of VF0 GFX MSI-X data.
- Consumers that access VF1-VF7-specific macros directly were not visible in the immediate NBIO 7.9.0 source snippets checked; many of these definitions may be generated for completeness, firmware-facing flows, SR-IOV paths, or out-of-tree/conditional users.
- The paired `nbio_7_9_0_sh_mask.h` file is required to understand bitfields for these registers.
- Absolute register addresses cannot be resolved without the SOC15/NBIO base-address data selected by base indexes `0`, `2`, and `4`.
- The generator or authoritative ASIC register database is not present in this chunk, so the hardware reason for gaps such as the missing `0x00f8` in the HDP sequence remains external.

