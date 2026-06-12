# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fe4556482698_0001: lines 1-2467
- chunk_e25b240ea3e4_0002: lines 2468-4946
- chunk_7310a486207a_0003: lines 4947-7709
- chunk_abc01421407f_0004: lines 7710-10477
- chunk_cd26a1e196c6_0005: lines 10478-12735
- chunk_96ab0304171e_0006: lines 12736-14663

## Synthesized Findings

### chunk_fe4556482698_0001 lines 1-2467

# Chunk Research: chunk_fe4556482698_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`  
Line range: 1-2467

## Scope And Purpose

This chunk is the opening 1-2467 line segment of the AMD NBIO 2.3 register offset header. It is generated-style C preprocessor data, not executable driver logic. The header publishes numeric offsets for NBIO, BIF/RCC, GDC, MSI-X, and PCI configuration-space registers used by the AMDGPU register access layer.

The file starts with the AMD license and opens the include guard `_nbio_2_3_OFFSET_HEADER` at lines 21-22. The guard is not closed in this chunk. The remainder of this range is macro declarations grouped by generated `addressBlock` comments. Within the requested range there are 2,357 `#define` entries: 630 `mm...` entries, 1,726 `cfg...` entries, and the include-guard macro. The `mm...` register offsets generally come in offset plus `_BASE_IDX` pairs; the chunk contains 315 `_BASE_IDX` definitions using base-index values `0`, `1`, `2`, and `3`.

## Public API Surface

The API exposed by this chunk is entirely preprocessor symbols:

- `mmBIF_BX_PF_MM_INDEX`, `mmBIF_BX_PF_MM_DATA`, and `mmBIF_BX_PF_MM_INDEX_HI` expose the PF MM indirect index/data window at the start of the file.
- `mmSYSHUB_*`, `mmPCIE_INDEX*`, `mmSBIOS_SCRATCH_*`, `mmBIOS_SCRATCH_*`, interrupt-control, and `mmGFX_MMIOREG_CAM_*` macros expose system decode, scratch, interrupt, and GFX MMIO CAM remap registers.
- `mmRCC_BIF_STRAP*`, `mmRCC_DEV0_PORT_STRAP*`, and `mmRCC_DEV0_EPF*STRAP*` expose strap-state offsets for NBIF/RCC device and endpoint-function configuration.
- `mmEP_PCIE_*`, `mmDN_PCIE_*`, and `mmPCIE_*` expose endpoint/downstream PCIe control, interrupt, bus/config, DPA, PME, strap, error, RX, and link-speed registers.
- `mmRCC_DEV0_EPF0_RCC_*` and `mmRCC_*` expose RCC error, BACO, reset, margining, GPUIOV, peer, bus-number, requester-ID, LTR, XDMA, aperture, and link-control registers.
- `mmCC_BIF_BX_*`, `mmBIF_*`, `mmNBIF_GFX_ADDR_LUT_*`, `mmREMAP_HDP_*`, `mmMAILBOX_INDEX`, and related PF mailbox macros expose BIF control, doorbell, HDP flush/coherency, transaction-pending, ring-buffer, GPUIOV sizing, pad-control, and mailbox offsets.
- `mmA2S_*`, `mmS2A_MISC_CNTL`, `mmNGDC_*`, and `mmBIF_*_DOORBELL_RANGE` expose the GDC/A2S/S2A doorbell and power/clock-control surface.
- `mmRCC_DEV0_EPF0_GFXMSIX_VECT[0-3]_*` and `mmRCC_DEV0_EPF0_GFXMSIX_PBA` expose MSI-X vector table and pending-bit-array offsets for EPF0 GFX MSI-X.
- `cfgPSWUSCFG0_0_*` exposes a PCIe upstream switch/configuration-space map, including standard PCI config header fields, PM/PCIe/MSI capabilities, AER, BAR, DPA, ACS, MC, LTR, ARI, L1 PM, ESM, DLF, 16GT PHY, margining, and CCIX/20GT/25GT equalization-related capability offsets.
- `cfgBIF_CFG_DEV0_EPF[0-3]_0_*` exposes repeated PCI configuration-space maps for endpoint functions EPF0 through EPF3. EPF0 and EPF1 include large SR-IOV/GPUIOV and vendor-specific regions; EPF2/EPF3 are smaller function-specific maps with TPH steering-table ranges.
- `cfgBIF_CFG_DEV0_SWDS0_*` exposes the start of a downstream/switch bridge-style PCI config map.
- `cfgBIF_CFG_DEV0_EPF0_VF[0-2]_0_*` exposes the start of repeated virtual-function config-space maps. VF2 is incomplete at the line-2467 boundary.

The paired shift/mask definitions are not in this offset header. Field-level use requires the corresponding NBIO 2.3 shift/mask header and AMDGPU register accessor macros.

## Address-Block Layout

Visible generated address blocks in this chunk are:

- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, base `0x0`, for PF MM indirect access registers.
- `nbio_nbif0_bif_bx_SYSDEC`, base `0x0`, for system/PCIe index-data windows, scratch registers, BIF interrupt controls, and GFX MMIO CAM windows.
- `nbio_nbif0_syshub_mmreg_syshubdec`, base `0x0`, for `mmSYSHUB_INDEX` and `mmSYSHUB_DATA` aliases.
- `nbio_nbif0_rcc_strap_BIFDEC1`, base `0x0`, for RCC/BIF/dev0/EPF strap registers.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`, `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, all base `0x0`, for endpoint, downstream, and downstream-port PCIe control/register groups.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`, base `0x3480`, for EPF0 RCC PF/VF-decode registers.
- `nbio_nbif0_rcc_dev0_BIFDEC1`, base `0x0`, for common RCC device registers.
- `nbio_nbif0_bif_bx_BIFDEC1`, base `0x0`, for common BIF/BX registers.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, base `0x0`, for PF-specific BIF registers and mailbox buffers.
- `nbio_nbif0_gdc_GDCDEC`, base `0x0`, for A2S/S2A/GDC and doorbell-range registers.
- `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`, base `0x0`, for GFX MSI-X vector/PBA offsets.
- `nbio_pcie0_pswuscfg0_cfgdecp`, `nbio_nbif0_bif_cfg_dev0_epf[0-3]_bifcfgdecp`, `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, and `nbio_nbif0_bif_cfg_dev0_epf0_vf[0-2]_bifcfgdecp`, all base `0x0`, for PCI configuration-space offset maps.

The same numeric offset may appear under different macro names when different logical views share a config-space location. Examples include MSI fields where 32-bit and 64-bit capability layouts alias the same offsets, DPA substate macros packed into shared dwords in the `mmPCIE_*` area, and repeated config-space field names across EPF/VF instances.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard opened near the top of the file.

The implicit access pattern is external:

1. AMDGPU code includes this offset header and the matching shift/mask header for NBIO 2.3.
2. Direct MMIO users pass `mm...` offsets and companion `_BASE_IDX` macros into generated register accessor helpers.
3. PCI config-space users pass `cfg...` byte offsets to code that targets a specific device/function/VF configuration aperture.
4. Higher-level driver code decides when to touch these registers for PCIe setup, reset/BACO, doorbell routing, GPU IOV, MSI/MSI-X, AER, mailbox, HDP flush, or link/capability management.

No function, loop, condition, data structure initializer, or include of another header appears in this line range.

## State And Data Model

This chunk encodes hardware address state rather than software state:

- MMIO register identity: `mm...` macros map named NBIO/BIF/RCC/GDC registers to register offsets.
- Register-base selector metadata: each `mm..._BASE_IDX` macro tells the accessor layer which NBIO base segment/table entry to combine with the offset. Visible base-index values are `0`, `1`, `2`, and `3`; most MMIO entries in this chunk use base index `2`.
- PCI configuration-space offsets: `cfg...` macros are byte offsets in config-space layouts, not MMIO register addresses. They use standard PCI/PCIe capability offsets such as vendor/device IDs, command/status, BARs, MSI/MSI-X, PM, PCIe, AER, ACS, ATS, PASID, SR-IOV, ARI, LTR, DPA, TPH, and vendor-specific GPUIOV structures.
- Repeated function/VF surfaces: EPF0, EPF1, EPF2, EPF3, SWDS0, and EPF0 VF0/VF1/VF2 maps repeat many common PCI header and capability offsets with different macro prefixes.
- Virtualization state: visible GPUIOV/SR-IOV-related offsets include VF framebuffer-region entries, HV/VM mailbox dwords, interrupt/reset control, total FB, offsets/regions, VF BARs, VF counts/stride/device ID, and per-engine scheduler dword groups.
- Link and power-management state: DPA, PME, LTR, L1 PM substates, 16GT PHY, lane equalization, ESM, CCIX, margining, and TPH steering-table offsets expose PCIe capability state managed elsewhere.

## Dependencies

This header depends only on the C preprocessor. Functional use depends on:

- The matching `nbio_2_3_sh_mask.h` field definitions for bit shifts and masks.
- AMDGPU register access helpers that understand `mm...` offsets and `_BASE_IDX` values.
- PCI config-space access paths that understand `cfg...` offsets and the selected endpoint, downstream switch, or VF aperture.
- ASIC-specific NBIO base-address tables and generated register include conventions in the AMDGPU driver.
- Sibling NBIO headers for other ASIC revisions, where the same logical register names may have different offsets or may be absent.

## Risks And Sharp Edges

- `mm...` and `cfg...` symbols are different address spaces. Treating a config-space byte offset as an MMIO offset, or vice versa, would access the wrong hardware location.
- `_BASE_IDX` values are part of the generated register API. Dropping or ignoring them can break register access even when the numeric offset macro looks correct.
- Many numeric offsets intentionally repeat. Some repeats are aliases across logical views, while others reflect capability-layout overlap such as MSI 32-bit versus 64-bit message fields. Duplicate values are not by themselves duplicates in the API.
- EPF and VF config maps are highly repetitive but not identical. For example, EPF0/EPF1 include larger SR-IOV/GPUIOV regions, while EPF2/EPF3 emphasize smaller capability and TPH steering-table ranges. Mechanical substitution between prefixes can miss real layout differences.
- The chunk starts the file but does not close the include guard, so any parser treating this as a standalone header fragment must account for later chunks.
- Line 2467 stops inside the `cfgBIF_CFG_DEV0_EPF0_VF2_0_*` config-space block. A merged analysis must not assume the VF2 map is complete from this chunk alone.
- This header gives offsets only. Access width, field semantics, reset values, write-one-to-clear behavior, ordering requirements, and lock/poll timing rules are unresolved without the paired masks and driver implementation.

## Unresolved Cross-Chunk References

- The include guard opened here closes later in the file, outside this chunk.
- The `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` address block is incomplete at line 2467. Later lines continue the VF2 map and likely add additional VF maps.
- Field-level register meaning is outside this offset header and must be resolved through the paired shift/mask header and hardware register documentation.
- Runtime consumers are not visible in this chunk. The driver code that maps base indices, selects PF/EPF/VF config apertures, performs MMIO/config reads/writes, and sequences reset/BACO/doorbell/MSI/GPUIOV operations must be researched elsewhere.
- Whole-file register inventory remains incomplete because later chunks may add more config-space blocks, VF repetitions, aliases, and the final include-guard terminator.


### chunk_e25b240ea3e4_0002 lines 2468-4946

# Chunk Research: chunk_e25b240ea3e4_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 2468-4946

## Scope

This chunk is a generated-style AMD NBIO 2.3 register offset header segment. It exports preprocessor constants only; there are no functions, structs, enums, includes, runtime branches, or executable statements in this line range.

The visible API is a set of symbolic register-offset names used by AMDGPU/NBIO code and generated register helpers. The chunk is dominated by PCI configuration-space offset macros for SR-IOV virtual functions under `DEV0_EPF0`, followed by the beginning of PF/VF MMIO-style register blocks for VF0 and VF1.

Visible definition count in this slice:

- 2,339 total `#define` lines.
- 2,224 `cfgBIF_CFG_DEV0_EPF0_...` PCI configuration-space offset macros.
- 115 `mm...` MMIO/register-window macros, including 57 companion `_BASE_IDX` selectors.

## API Surface

The chunk exposes two macro families:

- `cfgBIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER> 0xNNNN`: PCI configuration-space offsets for a BIF config decode block. These macros do not have visible `_BASE_IDX` companions in this chunk.
- `mmBIF_BX_...` and `mmRCC_...`: MMIO/register-window offsets with companion `..._BASE_IDX` macros. These base indices select the register base aperture used by the AMD register access layer.

Visible address-block coverage:

- Lines 2468-2479: tail of `VF2` PCIe advanced capability defines from the prior `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` block. Only the final AER header-log, TLP-prefix-log, ATS, and ARI capability offsets are visible here.
- Lines 2482-4803: complete repeated `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp` through `nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp` blocks. Each visible VF3-VF30 block has the same 79 PCI config-space macros with VF-specific names and identical offsets.
- Lines 4806-4813: `nbio_nbif0_bif_bx_dev0_epf0_vf0_SYSPFVFDEC`; VF0 indirect MM index/data registers: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`, all with base index `0`.
- Lines 4816-4827: `nbio_nbif0_rcc_dev0_epf0_vf0_BIFPFVFDEC1`; VF0 RCC-side PF/VF registers for error logging, doorbell aperture enable, config memory size/reserved state, and IOV function identifier, all with base index `2`.
- Lines 4830-4875: `nbio_nbif0_bif_bx_dev0_epf0_vf0_BIFPFVFDEC1`; VF0 BIF-side PF/VF state including BME status, atomic error log, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done, BIF transaction pending, address-LUT bypass, and mailbox transmit/receive/control/interrupt registers, all with base index `2`.
- Lines 4878-4913: `nbio_nbif0_rcc_dev0_epf0_vf0_BIFDEC2`; VF0 GFX MSI-X table-like registers for vectors 0-3 and PBA, all with base index `3`.
- Lines 4916-4923: `nbio_nbif0_bif_bx_dev0_epf0_vf1_SYSPFVFDEC`; VF1 indirect MM index/data registers, mirroring the VF0 `SYSPFVFDEC` block with base index `0`.
- Lines 4926-4937: `nbio_nbif0_rcc_dev0_epf0_vf1_BIFPFVFDEC1`; VF1 RCC PF/VF registers mirroring the VF0 RCC subset with base index `2`.
- Lines 4940-4946: start of `nbio_nbif0_bif_bx_dev0_epf0_vf1_BIFPFVFDEC1`; only `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, and the unpaired offset macro for `DOORBELL_SELFRING_GPA_APER_BASE_HIGH` are visible before the chunk boundary.

## Repeated PCI Config Blocks

For each complete VF3-VF30 BIF config block, the macro set models a PCI/PCIe configuration layout for the virtual function:

- Standard PCI header identifiers and class fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, and `BIST`.
- BAR and related config registers: `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt-line/pin, and latency/grant fields.
- PCIe capability registers around offsets `0x0064`-`0x0096`: `PCIE_CAP_LIST`, `PCIE_CAP`, device capability/control/status, link capability/control/status, and the corresponding capability/control/status 2 registers.
- MSI/MSI-X capability registers around offsets `0x00a0`-`0x00c8`: message control, 32-bit and 64-bit message address/data/mask/pending views, MSI-X table, and MSI-X PBA.
- PCIe extended/vendor/error-reporting capability registers around offsets `0x0100`-`0x0194`: vendor-specific extended capability, AER uncorrectable/correctable error status/mask/severity, AER capability control, header logs, and TLP prefix logs.
- ATS and ARI extended capability registers at offsets `0x02b0`-`0x02b6` and `0x0328`-`0x032e`.

The offsets are identical across VF3 through VF30; the VF number is encoded only in the macro name. The first visible block fragment for VF2 uses the same tail offsets as the corresponding tail of the complete VF3-VF30 blocks.

## Control Flow

There is no local C control flow. The only ordering is declarative:

- Address-block comments group generated register names by NBIO decode block and virtual function.
- Within complete PCI config blocks, offsets follow the conventional PCI/PCIe layout rather than a dense numeric sequence.
- Within MMIO blocks, every register offset macro is immediately followed by its `_BASE_IDX` companion, except where this chunk ends at line 4946 before the companion for `mmBIF_BX_DEV0_EPF0_VF1_DOORBELL_SELFRING_GPA_APER_BASE_HIGH`.

Any operational flow is imposed by external consumers that pass these constants to register read/write helpers, PCI config access helpers, SR-IOV setup paths, doorbell setup, mailbox code, interrupt/MSI-X programming, or debug/error handling code.

## State Represented

This chunk describes hardware-visible state, not driver-owned memory state:

- VF PCI identity and enablement state: IDs, command/status, class code, header/BIST, BARs, ROM base, capabilities pointer, and legacy interrupt metadata for VF3-VF30.
- PCIe link/device capability state: device/link capability, control, and status registers for both original and "2" capability generations.
- Interrupt delivery state: MSI and MSI-X capability layouts for each VF config-space block, plus VF0 GFX MSI-X vector/PBA MMIO registers.
- PCIe error and diagnostics state: AER uncorrectable/correctable error status, masks, severity, capability control, header logs, and TLP prefix logs.
- PCIe virtualization/IOMMU-related capabilities: ATS capability/control and ARI capability/control entries in each VF config-space block.
- VF0/VF1 indirect register aperture state: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- VF0/VF1 PF/VF operational state: BME status, atomic error logging, doorbell aperture selection, HDP coherency flush controls, flush request/done state, transaction-pending state, GFX address-LUT bypass, and mailbox transmit/receive/control state.
- VF0/VF1 RCC state: RCC error logging, doorbell aperture enable, config memory sizing/reserved state, and IOV function identity.

## Dependencies

The dependencies are convention-based and external to this chunk:

- Consumers depend on the generated macro names and literal offsets matching the NBIO 2.3 register database. This header does not validate the offsets or provide typed accessors.
- Field-level programming requires companion generated mask/shift headers or PCIe specification knowledge. This chunk gives only register offsets.
- The `cfgBIF...` constants are config-space offsets. They should not be treated as the same address-space class as `mm...` register offsets.
- The `mm..._BASE_IDX` macros are semantically part of the address. VF0/VF1 MMIO consumers must preserve the base index: `SYSPFVFDEC` uses `0`, `BIFPFVFDEC1` uses `2`, and `BIFDEC2` uses `3` in the visible range.
- The address-block comments all show `base address: 0x0`; consumers still need the external AMD register-access infrastructure to interpret base indices and decode spaces.
- Default/reset values are not present here. The same macro names with `_DEFAULT` suffix appear in companion default headers outside this chunk, but they are not defined in this offset slice.

## Risks

- Chunk-boundary incompleteness: the slice begins inside the VF2 config block and ends inside the VF1 BIF PF/VF block. A per-file summary must merge adjacent chunks before claiming complete coverage for those two blocks.
- Unpaired terminal macro: line 4946 exposes `mmBIF_BX_DEV0_EPF0_VF1_DOORBELL_SELFRING_GPA_APER_BASE_HIGH` without its `_BASE_IDX` companion inside this chunk. Parsers that require register/base-index pairs need the next chunk.
- Repetition risk: VF3-VF30 blocks are structurally identical. Manual edits, generated-file diffs, or parser transformations can easily update one VF and miss the corresponding aliases for other VFs.
- Overlapping MSI aliases are intentional in the config layout: for example, `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` share offset `0x00a8`, `MSI_MASK` and `MSI_MSG_DATA_64` share `0x00ac`, and `MSI_MASK_64` and `MSI_PENDING` share `0x00b0`. Tools must not deduplicate by offset alone.
- Sparse offsets are intentional. The PCIe capability blocks skip unused/reserved regions; code generation or validation should preserve literal values rather than infer missing registers.
- Name-derived logic must distinguish `cfgBIF_CFG...` config offsets from `mmBIF_BX...` and `mmRCC...` MMIO offsets. They share VF naming but not access mechanics.
- Base-index changes are operationally significant. Normalizing or dropping `_BASE_IDX` values would redirect MMIO accesses to the wrong NBIO aperture.

## Unresolved Cross-Chunk References

- The full `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` block begins before line 2468. This chunk only sees the final 12 VF2 PCIe/AER/ATS/ARI defines.
- VF1 `nbio_nbif0_bif_bx_dev0_epf0_vf1_BIFPFVFDEC1` continues after line 4946. The rest of the VF1 doorbell, HDP flush, mailbox, and related base-index definitions must be resolved in the next chunk.
- Later chunks likely continue the same PF/VF MMIO pattern for VF1 and additional VFs. This chunk cannot confirm how far that repetition extends.
- Exact call sites and programming sequences for these macros are outside this generated offset header and require cross-file research in AMDGPU NBIO, SR-IOV, mailbox, doorbell, PCI config, interrupt, and register-access code.
- Field masks, shift values, reset defaults, and side-effect semantics are outside this offset-only chunk and must be read from companion generated headers and hardware-facing driver code.


### chunk_7310a486207a_0003 lines 4947-7709

# Chunk Research: chunk_7310a486207a_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 4947-7709

## Scope

This chunk is a generated AMD NBIO 2.3 register offset header slice. It contains preprocessor constants only: register-address macros and matching `*_BASE_IDX` macros for SR-IOV virtual-function NBIF/BIF/RCC address blocks. There are no functions, structs, storage objects, runtime branches, or direct register accesses in this range.

The range contains 2,763 lines: 2,363 `#define` lines, 200 address-block/base-address comment lines, and 200 blank lines. It starts inside the VF1 `BIFPFVFDEC1` block, after the VF1 doorbell self-ring high-register offset definition but at that register's `BASE_IDX`, and it ends inside the VF26 `BIFPFVFDEC1` block at `mmBIF_BX_DEV0_EPF0_VF26_GPU_HDP_FLUSH_DONE_BASE_IDX`.

## APIs And Register Blocks

The API surface is a large set of `mm...` offset macros consumed through AMDGPU SOC15 register helpers, usually alongside `nbio_2_3_sh_mask.h` field definitions and `nbio_2_3_default.h` reset values. Each visible register macro has a companion `*_BASE_IDX` macro selecting the register aperture/base table entry.

The visible address blocks are repeated for virtual functions under `DEV0_EPF0`:

- VF1 tail: the chunk starts at `mmBIF_BX_DEV0_EPF0_VF1_DOORBELL_SELFRING_GPA_APER_BASE_HIGH_BASE_IDX` and covers the rest of VF1's BIF PF/VF decode registers plus VF1's RCC MSI-X block.
- VF2 through VF25: complete repeated groups for `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, BIF `BIFPFVFDEC1`, and RCC `BIFDEC2`.
- VF26 start: complete `SYSPFVFDEC`, complete RCC `BIFPFVFDEC1`, and the beginning of BIF `BIFPFVFDEC1` through `GPU_HDP_FLUSH_DONE`.

For every complete VF2-VF25 group, the chunk exposes:

- System PF/VF decode MMIO index registers: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` at offsets `0x0000`, `0x0001`, and `0x0006`, all with base index `0`.
- RCC PF/VF decode registers: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER` at offsets `0x0085`, `0x00c0`, `0x00c3`, `0x00c4`, and `0x00c5`, all with base index `2`.
- BIF PF/VF decode registers: `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, doorbell self-ring GPA aperture high/low/cntl, HDP register/memory coherency flush controls, `GPU_HDP_FLUSH_REQ`, `GPU_HDP_FLUSH_DONE`, `BIF_TRANS_PENDING`, `NBIF_GFX_ADDR_LUT_BYPASS`, mailbox transmit/receive data words, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX`, all with base index `2`.
- RCC BIFDEC2 MSI-X registers: four MSI-X vectors with address-low, address-high, message-data, and control registers at `0x0400`-`0x040f`, plus the pending-bit array `GFXMSIX_PBA` at `0x0800`, all with base index `3`.

The offsets are intentionally repeated across VF instances. The unique C identifiers encode the VF number, while the address value names the per-function register offset inside that VF's decoded view.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied by code that includes this header and passes the constants to register access helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_NO_KIQ`, `WREG32_NO_KIQ`, and field helpers such as `REG_SET_FIELD`.

The implicit hardware flows represented by the register names are:

- Per-VF MMIO indirect access through `MM_INDEX`, `MM_INDEX_HI`, and `MM_DATA`.
- Per-VF doorbell aperture and self-ring aperture setup through RCC doorbell enable and BIF doorbell GPA aperture registers.
- Per-VF memory-size/configuration/identity reporting through RCC config and IOV identifier registers.
- Per-VF HDP coherency and flush flow through HDP register/memory coherency controls, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`.
- Per-VF PF/VF mailbox flow through transmit words, receive words, mailbox control, interrupt control, and VMHV mailbox registers.
- Per-VF MSI-X interrupt programming through four GFX MSI-X vector address/data/control groups and the pending-bit array.

Ordering constraints, polling loops, access permissions, write-one-to-clear behavior, and host/VF synchronization are not encoded in this generated offset header.

## State

The chunk defines immutable compile-time constants. Runtime state represented by these constants includes:

- Addressing state: per-VF MMIO index/data windows and base-index selection for NBIO register apertures.
- Configuration state: doorbell aperture enablement, doorbell self-ring GPA base/cntl, memory-size/config-reserved registers, BME status, atomic error log, and NBIF GFX address LUT bypass state.
- Coherency/flush state: HDP register and memory coherency flush controls plus GPU HDP flush request/done status bits for engines defined in the sibling shift/mask header.
- Mailbox state: 4 transmit DWORDs, 4 receive DWORDs, valid/ack/control bits, interrupt control, and VM/hypervisor mailbox transport registers.
- Interrupt state: MSI-X vector target address low/high, message data, mask/control, and pending-bit array entries for four GFX MSI-X vectors per VF.

The macros are untyped numeric constants, so all type-safety and semantic checks depend on consumers choosing the matching ASIC generation, address space, register name, and field mask.

## Dependencies

- `nbio_2_3_sh_mask.h` supplies the field names, shifts, and masks for the registers whose offsets appear here. For example, the sibling header defines VF doorbell aperture fields, MSI-X message address/data/mask fields, and VF26 `GPU_HDP_FLUSH_DONE` CP/SDMA bits.
- `nbio_2_3_default.h` supplies reset/default values for the same VF register namespace, including both `mm..._DEFAULT` and `cfg..._DEFAULT` variants.
- Direct includes of `nbio_2_3_offset.h` in visible AMDGPU code include `amdgpu/nbio_v2_3.c`, `amdgpu/mxgpu_nv.c`, `pm/swsmu/smu11/navi10_ppt.c`, `pm/swsmu/smu11/sienna_cichlid_ppt.c`, `display/dc/resource/dcn20/dcn20_resource.c`, and `display/dc/resource/dcn303/dcn303_resource.c`.
- `nbio_v2_3.c` uses the same generated offset namespace for NBIO programming and uses the VF0 HDP memory coherency flush offset as the SR-IOV VF MMIO remap base; this chunk contains the analogous VF1-VF26 offset pattern.
- `mxgpu_nv.c` uses NBIO mailbox offsets and no-KIQ register access for PF/VF mailbox handshakes, which are the same mailbox concepts exposed repeatedly in the per-VF blocks here.
- Generated register families outside this chunk, including PF/VF0 and later VF blocks, are needed to understand the complete SR-IOV register map.

## Risks

- The chunk boundaries split register groups. VF1's `DOORBELL_SELFRING_GPA_APER_BASE_HIGH` offset is just before the chunk, while this chunk begins with its `BASE_IDX`; VF26's BIF block continues after the chunk.
- The offset values repeat for every VF, so a typo in the VF number or address-block prefix can silently target the wrong virtual function while still using a plausible offset.
- The macros do not encode access domain. Some offsets belong to base index `0`, some to base index `2`, and MSI-X registers to base index `3`; using the right offset with the wrong base index would access a different register aperture.
- Mailbox, HDP flush, MSI-X, and doorbell registers have synchronization and side-effect semantics that are not visible in this header. Incorrect polling, acknowledgement, masking, or clear ordering can create SR-IOV host/VF communication bugs.
- Manual edits are risky because offset, default, and shift/mask generated headers must stay synchronized across all repeated VF instances.
- The per-VF blocks may be sparse by design at the chunk edges. Counting repeated macros without accounting for boundary splits can make VF1 and VF26 look inconsistent even when the complete file is consistent.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of VF1, including VF1 `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, and the initial VF1 BIF `BIFPFVFDEC1` definitions through `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`.
- The following chunk contains the rest of VF26's BIF `BIFPFVFDEC1` block after `GPU_HDP_FLUSH_DONE`, plus VF26 mailbox/trans-pending/LUT entries, VF26 MSI-X entries, and subsequent VF blocks.
- VF0 is outside this chunk. It is important because `nbio_v2_3_set_reg_remap()` references `mmBIF_BX_DEV0_EPF0_VF0_HDP_MEM_COHERENCY_FLUSH_CNTL` as the VF MMIO remap offset, and the VF1-VF26 definitions here mirror that pattern.
- The field-level meanings for all registers in this chunk must be resolved in `nbio_2_3_sh_mask.h`; this offset header only gives register addresses and base indices.
- Runtime sequencing for SR-IOV mailbox handshakes, HDP flush handling, MSI-X programming, doorbell aperture setup, and VF access restrictions must be resolved in the AMDGPU NBIO/MxGPU code and firmware/host interface, not in this generated header.


### chunk_abc01421407f_0004 lines 7710-10477

# Chunk Research: chunk_abc01421407f_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 7710-10477

## Scope

This chunk is a generated AMD NBIO 2.3 register-offset header segment. It contains only C preprocessor constants and address-block comments. There are no functions, structs, enums, local includes, runtime branches, or executable statements.

The range starts in the middle of the `nbio_nbif0_bif_bx_dev0_epf0_vf26_BIFPFVFDEC1` macro group, then covers the rest of the memory-mapped `mm...` virtual-function register groups for VF26 through VF30. It then switches to `cfg...` absolute config-space aliases for VF0 through VF30, followed by a large PCIe switch/upstream config block, PF indexed access aliases, SUM index/data aliases, and the beginning of the SWDS1 device config block. The chunk ends inside `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, so the SWDS1 block is incomplete in this range.

## APIs and Definitions

The public API surface is a set of generated macros consumed by AMDGPU register access code:

- `mm...` macros define NBIO register offsets relative to an address block.
- `mm..._BASE_IDX` macros define the base-aperture selector used with the corresponding `mm...` offset.
- `cfg...` macros define absolute config-space addresses and do not carry `*_BASE_IDX` companions in this visible section.
- Address-block comments document generated hardware decode groups and base addresses, but they are not C-visible symbols.

This chunk contains 2,188 `#define` lines: 1,970 register/address macros and 218 `*_BASE_IDX` macros.

Major visible `mm...` families:

- Tail of `mmBIF_BX_DEV0_EPF0_VF26_*` from `BIF_TRANS_PENDING` through mailbox and VMHV mailbox registers, with base index `2`.
- `mmRCC_DEV0_EPF0_VF26_GFXMSIX_*` MSI-X vector registers and PBA, with base index `3`.
- Full `mmBIF_BX_DEV0_EPF0_VF27` through `VF30` groups for `SYSPFVFDEC`, `RCC ... BIFPFVFDEC1`, `BIF_BX ... BIFPFVFDEC1`, and `RCC ... BIFDEC2`.
- The repeated VF27-VF30 register shape includes indirect MM index/data selectors, RCC error/config/IOV identifiers, BIF bus-master and atomic error status, doorbell GPA aperture controls, HDP coherency flush controls, GPU HDP flush request/done registers, transaction-pending status, GFX address-LUT bypass, mailbox transmit/receive DW0-DW3, mailbox interrupt/control registers, VMHV mailbox, four GFX MSI-X vectors, and the MSI-X PBA.

Major visible `cfg...` families:

- `cfgBIF_BX_DEV0_EPF0_VF0` through `VF30` repeat the same VF register model as the `mm...` section but as absolute config addresses. The VF base addresses advance by `0x80000`, from `0xd0000000` for VF0 through `0xd0f00000` for VF30.
- `cfgRCC_DEV0_EPF0_VF0` through `VF30` provide absolute config addresses for each VF's RCC error/config identifiers and GFX MSI-X vector/PBA registers.
- `cfgPSWUSCFG0_1_*` maps a PCIe config space at base `0xfffe00000000`, including standard PCI header fields, bridge windows, capability pointers, PMI, PCIe capability and link/device control/status registers, MSI fields, vendor-specific capability, VC resources, serial number, AER status/masks/logs, secondary PCIe capability, lane equalization, ACS, multicast, LTR, ARI, L1 PM substate, ESM, DLF, 16 GT link/equalization state, margining controls, CCIX, and ESM lane equalization entries for 20 GT and 25 GT.
- `cfgBIF_BX_PF0_MM_INDEX`, `cfgBIF_BX_PF0_MM_DATA`, and `cfgBIF_BX_PF0_MM_INDEX_HI` expose PF indexed access aliases.
- `cfgSUM_INDEX` and `cfgSUM_DATA` expose SUM indexed access aliases at base `0x100000`.
- `cfgBIF_CFG_DEV0_SWDS1_*` begins a SWDS1 bridge/device config block at base `0xfffe10100000`; visible entries cover standard header fields through `DEVICE_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and select symbolic macro names at compile time. The effective access flow for `mm...` entries is:

1. Driver code or a register-list macro names a register such as `mmBIF_BX_DEV0_EPF0_VF27_GPU_HDP_FLUSH_REQ`.
2. Token-pasting or table construction also selects the companion `mm..._BASE_IDX`.
3. AMDGPU register access helpers combine the offset and base index with SoC base-address data to produce the final MMIO address.
4. The caller performs the actual read, write, poll, or update elsewhere.

For `cfg...` entries, this chunk already provides absolute config-space-style addresses. Driver code can use these constants as stable symbolic addresses for PCIe/NBIO config access paths. Bad constants here alter downstream control flow indirectly by causing later reads, writes, or polls to target the wrong hardware register.

## State and Data Effects

- The chunk itself has no mutable state and performs no I/O.
- The macros are compile-time data describing NBIO virtual-function, PCIe, doorbell, HDP flush, mailbox, MSI-X, and config-space register identity.
- The `mm..._BASE_IDX` values are part of address state. Visible base index `0` is used for VF `MM_INDEX`/`MM_DATA`/`MM_INDEX_HI`, base index `2` for BIFPFVFDEC1-style BIF/RCC registers, and base index `3` for GFX MSI-X/PBA registers.
- The `cfg...` VF addresses encode a visible stride pattern: VF0 starts at `0xd0000000`, each subsequent VF advances by `0x80000`, and per-register offsets are preserved within that VF aperture.
- Consumer state affected by these definitions includes SR-IOV virtual-function identification, doorbell aperture enablement and address windows, HDP coherency flush synchronization, transaction-drain checks, VM/hypervisor mailbox traffic, MSI-X vector programming, PCIe link/error/capability reporting, and bridge/device configuration.

## Dependencies

- This header depends on the generated AMD ASIC register naming contract. Consumers expect exact `mm`/`cfg` prefixes, VF instance tokens, and `_BASE_IDX` suffixes for token-pasting register-table macros.
- Field-level interpretation depends on the sibling NBIO 2.3 mask/shift header, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`, and on hardware register documentation not present in this offset-only chunk.
- `mm...` absolute address resolution depends on generated NBIO base-address tables and AMDGPU MMIO/config accessor helpers outside this file.
- The VF mailbox, VMHV, doorbell, HDP flush, BIF transaction, and MSI-X definitions are meaningful only in the broader AMDGPU NBIO, PCIe, virtualization/SR-IOV, interrupt, and memory coherency paths.
- The `cfgPSWUSCFG0_1_*` block follows standard PCI/PCIe capability layouts, so users of these macros also depend on PCIe config-space semantics and any AMD-specific extension handling.

## Risks and Invariants

- Exact generated-register-map fidelity is the main invariant. A one-value drift can silently redirect hardware access while still compiling.
- `mm...` register macros and their `mm..._BASE_IDX` companions must stay paired. Missing or mismatched companions break token-pasting consumers or calculate addresses from the wrong aperture.
- The chunk starts mid-block at VF26, so local pair/block completeness checks must account for prior lines that contain the earlier VF26 BIFPFVFDEC1 definitions.
- The chunk ends mid-block in `cfgBIF_CFG_DEV0_SWDS1_*`, so local analysis cannot confirm the full SWDS1 capability list or the block terminator.
- Repeated VF blocks are deliberately regular. Mechanical deduplication or renaming would break the public macro API even when numeric offsets appear identical across VFs.
- Some config values intentionally share offsets or use byte/word-aligned PCI config addresses, for example adjacent PCI header fields and MSI fields. Duplicate or non-4-byte-aligned addresses are not automatically errors in config space.
- The VF stride pattern is critical for `cfg...` entries. A wrong base on one VF would make all otherwise-correct per-register offsets target the wrong virtual function.
- PCIe capability ordering and offsets in `cfgPSWUSCFG0_1_*` should be treated as an ASIC contract; reordering comments is harmless, but changing names or values can break capability discovery, error handling, lane equalization, margining, or CCIX-related paths.

## Unresolved Cross-Chunk References

- Prior chunk: the beginning of `mmBIF_BX_DEV0_EPF0_VF26_BIFPFVFDEC1`, including VF26 BME status, atomic error, doorbell aperture, and HDP flush definitions before line 7710.
- Next chunk: the remainder of `cfgBIF_CFG_DEV0_SWDS1_*` after `cfgBIF_CFG_DEV0_SWDS1_DEVICE_CNTL2`, plus any later NBIO 2.3 config blocks and the file closing guard.
- External mask/shift headers are required to identify bit fields, reset values, and safe read/modify/write behavior for the registers named here.
- Driver call sites that use these macros are outside the chunk, so the exact runtime paths for VF mailbox handling, HDP flush polling, doorbell setup, MSI-X setup, and PCIe capability management cannot be proven from this range alone.
- The generator input for this register map is not visible, so gaps, aliases, and block ordering must be reconciled against the generated source database or adjacent chunks during the final per-file merge.


### chunk_cd26a1e196c6_0005 lines 10478-12735

# Chunk Research: chunk_cd26a1e196c6_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 10478-12735

## Scope

This chunk is a generated-style AMDGPU NBIO 2.3 register-offset header segment. It contains only C preprocessor `#define` constants mapping PCIe/NBIO configuration-space register names to absolute register addresses. There are no functions, types, inline helpers, branches, loops, or runtime data structures in this range.

The chunk contains 2,190 visible `#define` entries. It starts in the middle of the `cfgBIF_CFG_DEV0_SWDS1_*` register list, then defines complete or partial address blocks for device 0 endpoint functions `EPF0` through `EPF3`, followed by SR-IOV virtual-function configuration blocks `EPF0_VF0` through the beginning of `EPF0_VF12`.

## APIs and Exposed Constants

The public API is the macro namespace exported by this header. Consumers include AMDGPU register-access code that needs exact NBIO/BIF PCI configuration register addresses.

The first visible group is the tail of the `cfgBIF_CFG_DEV0_SWDS1_*` block at addresses around `0xfffe10100082` through `0xfffe10100486`. It covers:

- PCIe capability 2 registers such as `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_*2`.
- MSI register offsets including `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, and data aliases where `MSI_MSG_DATA` shares the high-address slot and `MSI_MSG_DATA_64` follows it.
- SSID, vendor-specific, VC, device-serial-number, advanced-error-reporting, secondary PCIe, ACS, data-link-feature, 16GT PHY, equalization, and margining capability offsets.
- Per-lane PCIe equalization and margining control/status offsets for lanes 0-15.

The chunk then defines physical endpoint-function blocks:

- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, base `0xfffe10200000`, through `cfgBIF_CFG_DEV0_EPF0_1_*`.
- `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, base `0xfffe10201000`, through `cfgBIF_CFG_DEV0_EPF1_1_*`.
- `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, base `0xfffe10202000`, through `cfgBIF_CFG_DEV0_EPF2_1_*`.
- `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, base `0xfffe10203000`, through `cfgBIF_CFG_DEV0_EPF3_1_*`.

`EPF0` and `EPF1` expose broad PCIe endpoint configuration coverage: standard PCI config header registers, BARs, ROM BAR, capability pointers, power-management capability, PCIe capability, MSI/MSI-X, vendor-specific enhanced capability, virtual-channel capability, device serial number, AER, BAR enhanced capability, power budget, DPA, secondary PCIe, lane equalization, ACS, ATS, page request, PASID, multicast, LTR, SR-IOV, TPH requester, DLF, 16GT PHY/equalization, margining, VF resizable BARs, and GPU IOV vendor-specific mailbox/context/framebuffer/scheduler registers.

`EPF2` and `EPF3` are smaller endpoint-function blocks. They include standard config header, PM/PCIe/MSI/MSI-X, SATA-specific capability and IDP registers, vendor-specific capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, and TPH requester entries. They also define `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63`.

The final major group is SR-IOV virtual-function config-space definitions for `EPF0_VF0` through `EPF0_VF11`, plus the first part of `EPF0_VF12`. Each complete VF block uses a 0x1000 stride:

- `VF0` base `0xfffe10300000`
- `VF1` base `0xfffe10301000`
- `VF2` base `0xfffe10302000`
- `VF3` base `0xfffe10303000`
- `VF4` base `0xfffe10304000`
- `VF5` base `0xfffe10305000`
- `VF6` base `0xfffe10306000`
- `VF7` base `0xfffe10307000`
- `VF8` base `0xfffe10308000`
- `VF9` base `0xfffe10309000`
- `VF10` base `0xfffe1030a000`
- `VF11` base `0xfffe1030b000`
- `VF12` base `0xfffe1030c000`, visible only through `DEVICE_STATUS` at line 12735.

The complete VF blocks define standard PCI config header fields, PCIe capability fields, MSI/MSI-X offsets, vendor-specific enhanced capability offsets, AER status/mask/severity/header/TLP-prefix logs, ATS capability/control, and ARI capability/control. The VF blocks are intentionally narrower than the PF blocks and omit PF-only capability families such as SR-IOV control and GPU IOV per-VF framebuffer allocation registers.

## Control Flow

There is no executable control flow in this chunk. The only semantics are preprocessor symbol replacement: each macro name expands to a numeric hardware register address.

There are no conditional compilation directives in the visible range. Address-block comments group the macros for humans and generated-code tooling, but they do not affect compilation.

## State and Data Model

This chunk models hardware configuration state as immutable compile-time address constants. The software state is not stored here; downstream code reads or writes the hardware registers represented by these addresses.

The address layout is regular:

- `SWDS1` visible addresses sit under the `0xfffe10100000` region.
- Physical endpoint functions `EPF0` through `EPF3` sit under `0xfffe10200000`, with each function separated by `0x1000`.
- `EPF0` virtual functions sit under `0xfffe10300000`, with each VF also separated by `0x1000`.
- Register offsets within each PF/VF block generally mirror PCI configuration-space offsets, such as `0x00` for vendor ID, `0x04` for command/status, `0x10` and later for BARs, `0x64` and later for PCIe capability entries, `0xa0` and later for MSI, and `0x150` and later for AER.

Some names intentionally alias the same address to represent PCI capability layout variants. Examples visible in PF and VF blocks include `MSI_MSG_ADDR_HI` sharing an address with `MSI_MSG_DATA`, and `MSI_MASK_64` sharing an address with `MSI_PENDING`. Consumers must select the alias that matches the configured MSI mode and access width.

## Dependencies

This file depends on the AMDGPU generated register-header naming scheme and on matching NBIO 2.3 hardware documentation. It supplies register offsets only; field masks and shifts are expected from companion `_sh_mask.h` headers or nearby generated files.

Runtime consumers are expected to pair these constants with AMDGPU register access helpers and with hardware discovery code that decides which endpoint function or virtual function exists on the ASIC. The chunk itself does not validate function presence, VF count, supported capabilities, access size, or privilege level.

The `cfgBIF_CFG_DEV0_*` prefixes tie these constants to device 0 NBIO/BIF configuration-space decoding. Reusing the same offset suffixes for a different device, NBIO instance, or ASIC generation requires cross-checking against the corresponding generated header.

## Risks

The main risk is silent hardware misconfiguration if a caller uses a constant from the wrong function, VF, capability family, or ASIC version. These are untyped raw macros, so the compiler cannot distinguish `EPF0`, `EPF1`, `EPF0_VF0`, or `SWDS1` addresses.

The PF blocks expose sensitive virtualization and PCIe control areas, including SR-IOV, PASID, ATS, ARI, ACS, MSI/MSI-X, BAR sizing, GPU IOV mailbox/context/framebuffer allocation, and scheduler-related vendor-specific registers. Incorrect writes can affect interrupt delivery, DMA translation, function isolation, framebuffer partitioning, PCIe link behavior, or error reporting.

The duplicated alias addresses around MSI layout are normal for PCI config space but risky for generic tooling that assumes one macro name per address. Any automated documentation, validation, or register dump decoder should preserve aliases rather than treating them as duplicate-definition mistakes.

The visible VF sequence and GPU IOV `VF*_FB` definitions imply a larger virtualization model than this chunk fully shows. Callers must not infer the total VF count solely from the lines visible here because `EPF0` contains `VF0_FB` through `VF30_FB`, while the visible VF config blocks only reach the start of `VF12`.

## Unresolved Cross-Chunk References

The chunk starts mid-block at line 10478 with `cfgBIF_CFG_DEV0_SWDS1_DEVICE_STATUS2`; the `SWDS1` address-block comment, base address, and earlier standard PCI/PCIe config offsets are outside this range.

The `EPF0_VF12` block begins at line 12703 but is cut off at line 12735 after `cfgBIF_CFG_DEV0_EPF0_VF12_1_DEVICE_STATUS`. Its remaining link, MSI/MSI-X, vendor-specific, AER, ATS, and ARI offsets are expected in the following chunk.

Earlier and later chunks are needed to determine whether additional `EPF0_VF*` blocks exist beyond `VF12`, and whether the visible `EPF0` GPU IOV framebuffer entries through `VF30_FB` correspond to all supported virtual functions on this ASIC.

No direct users of these macros are visible in this header slice. Driver source files that program NBIO PCIe config space, SR-IOV, GPU IOV, interrupt setup, link management, error reporting, or ATS/PASID/ARI configuration must be inspected separately to establish runtime behavior.


### chunk_96ab0304171e_0006 lines 12736-14663

# Chunk Research: chunk_96ab0304171e_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 12736-14663

## Scope

This chunk is the final slice of the generated NBIO 2.3 register-offset header. It starts inside the `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp` PCIe configuration-space block and continues through complete VF13-VF30 config blocks, shadow PCI bridge config registers, system/indirect MMIO aliases, RCC strap and PCIe control registers, BIF doorbell/mailbox/HDP flush registers, GDC bridge registers, graphics MSI-X table registers, and the file's closing `#endif`.

The range is data-only preprocessor content. It contains no functions, structs, enums, executable statements, or inline logic. Its API surface is 1,798 visible `#define` constants mapping generated register names to absolute config/MMIO addresses.

## APIs And Data Defined

- The main public API is `#define` constants named mostly with `cfg` prefixes. Unlike earlier `mm...` offset macros in this file, this tail chunk uses absolute config/MMIO-style addresses such as `0xfffe1030c070`, `0xfffe30000004`, and `0x30303870`.
- Lines 12736-12783 finish the VF12 PCIe configuration block. Because the chunk begins mid-block, only the VF12 capability and extended-capability tail is visible: link capability/control/status, PCIe capability 2 registers, MSI/MSI-X registers, vendor-specific capability registers, advanced error reporting, ATS, and ARI.
- Lines 12786-14277 define complete PCIe config-space views for VF13 through VF30. Each complete VF block has 79 macros and advances by `0x1000` in base address, from `0xfffe1030d000` for VF13 through `0xfffe1031e000` for VF30.
- Each complete VF block follows the same register layout: standard PCI config header fields, BARs, ROM/capability/interrupt fields, PCIe capability registers, MSI and MSI-X capability registers, vendor-specific capability registers, AER status/mask/severity/header-log registers, TLP prefix log registers, ATS capability/control, and ARI capability/control.
- The MSI capability aliases intentionally map different names to the same address depending on 32-bit versus 64-bit interpretation. For example, each VF has `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at the same address, `MSI_MASK` and `MSI_MSG_DATA_64` at the same address, and `MSI_MASK_64` and `MSI_PENDING` at the same address.
- Lines 14280-14294 define the `nbio_nbif0_rcc_shadow_reg_shadowdec` bridge-shadow registers at `0xfffe30000000`, including command, BAR, bus/latency, IO/memory/prefetchable windows, bridge control/IRQ, and SUC index/data registers.
- Lines 14297-14360 define config-address aliases for PF MM index/data access, SYSDEC indirect access, BIOS scratch registers, BIF interrupt controls, GFX MMIO register CAM mappings, and duplicated SYSHUB index/data aliases.
- Lines 14363-14402 define RCC strap registers for BIF, DEV0 port straps, EPF0 straps, and EPF1 straps.
- Lines 14404-14465 define endpoint and downstream PCIe control/status registers, including EP/DN scratch, control, interrupt, RX/TX, bus/config, LTR, DPA substate allocation bytes, PME, requester ID, error control, link speed, and strap registers.
- Lines 14468-14516 define RCC PF/VF and device-level registers for error logging, doorbell aperture enable, config memory size/reserved fields, IOV function identity, reset, BACO, VDM, margining, GPUIOV, peer ranges, bus/config aperture sizing, XDMA, feature controls, bus numbering, host bus capture, peer FB offsets, devfunc lists, link control, requester-ID restore, LTR switch control, and MH arbitration.
- Lines 14519-14583 define BIF BX registers for straps, MM indirect access, bus control, scratch, reset, interrupts, clock request pads, doorbell control/interrupts, FB enable, transaction-pending status, BACO timers, memory type, GFX address LUT entries, HDP flush remap controls, BIF ring buffer state, mailbox index, MP1 interrupt control, GPUIOV config sizes, and pad controls.
- Lines 14586-14609 define PF-only BIF registers for BME status, atomic error log, doorbell self-ring GPA aperture, HDP coherency flush, GPU HDP flush request/done, PF transaction-pending status, LUT bypass, and mailbox transmit/receive/control/interrupt/VMHV registers.
- Lines 14612-14640 define GDC/A2S/S2A and NGDC registers for A2S controls, completion-buffer and tag allocation, SDP port control, SHUB interface control, MGCG, doorbell ranges for SDMA/IH/MMSCH/ACV, doorbell fence control, and NGDC power-gating master/slave controls.
- Lines 14643-14661 define four graphics MSI-X vector entries, each with low/high address, message data, and control registers, plus the GFX MSI-X pending-bit array at `0x30343000`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time token substitution by C preprocessor consumers.

Typical consumption is:

1. AMDGPU/NBIO code includes `nbio_2_3_offset.h` and a matching mask/shift header.
2. Register-access macros or tables reference names such as `cfgRCC_BUS_CNTL`, `cfgBIF_DOORBELL_CNTL`, or `cfgBIF_CFG_DEV0_EPF0_VF20_1_PCIE_AER...`.
3. MMIO/config access helpers use the numeric address directly or combine it with access-method knowledge for config, indirect, or PF/VF-specific register spaces.
4. Hardware state changes happen in the consumer code, not here.

The repeated VF layout creates an implicit indexing pattern for SR-IOV virtual functions, but this header does not provide loops or computed macros. Consumers must choose the exact VF-specific macro name or use generated tables elsewhere.

## State And Data Effects

- This chunk has no mutable software state and performs no hardware reads or writes.
- The constants describe hardware-address state. Consumers can affect PCIe VF config state, MSI/MSI-X programming, AER/ATS/ARI capability handling, RCC straps/configuration, doorbells, HDP flush state, mailbox state, peer/host bus addressing, GPUIOV sizing, BACO/reset controls, GDC doorbell routing, and graphics MSI-X vectors.
- Duplicate numeric addresses are part of the hardware contract in several places, especially MSI 32-bit/64-bit overlays and SYSHUB index/data aliases. A duplicate-value scan is not sufficient to identify errors.
- The file closes at line 14663. This chunk is syntactically complete with respect to the include guard close, but it is not semantically standalone because it begins in the middle of VF12's address block.

## Dependencies

- The chunk depends on the generated ASIC register database for NBIO 2.3; there is no local derivation of these numbers.
- Consumers depend on exact macro spelling. Token-pasting patterns and register tables generally cannot tolerate renames, changed suffix ordering, or instance-number drift.
- Field meanings are external to this offset header and are normally supplied by the matching NBIO 2.3 mask/shift header and by PCI/PCIe architectural definitions for config-space fields.
- Runtime access semantics depend on AMDGPU register helpers that know whether a value is MMIO, indirect-index/data, config-space, PF-only, VF-specific, or shadow-register backed.
- Earlier chunks of this same file define the include guard, the preceding MMIO/config blocks, complete VF0-VF11 blocks, and the beginning of VF12.

## Risks And Invariants

- Register-map fidelity is the central invariant. A single wrong address can redirect register access to unrelated hardware, which is especially risky for reset, BACO, doorbell, HDP flush, mailbox, and MSI-X programming registers.
- VF blocks are highly regular but not computed. Copy/paste or generator drift in one VF block would compile successfully while only breaking that virtual function.
- The requested range starts at VF12 `LINK_CAP`, so any per-VF completeness check must treat VF12 as a cross-chunk continuation rather than a malformed local block.
- Complete VF13-VF30 blocks should retain the same 79-register shape and `0x1000` base stride. Any missing, extra, or non-strided entry is suspicious unless justified by the hardware database.
- MSI aliasing must be preserved. The same address intentionally has multiple macro names for 32-bit and 64-bit MSI layouts.
- Some addresses are byte/word-granular within PCI config space, not only 32-bit-aligned MMIO registers. Consumers must use access widths appropriate to the field.
- PF-only BIF and RCC registers share the `0x30300000` base-address family with broader BIF/GDC blocks. Access control and virtualization context matter; using PF-only registers from a VF path would be a behavioral bug even though the macro is globally visible.
- The generated file ends here. Any manual edit must preserve the final `#endif` for `_nbio_2_3_OFFSET_HEADER`.

## Unresolved Cross-Chunk References

- The first part of `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp`, including VF12's standard config header and BAR/capability-pointer fields, is in the previous chunk.
- VF0-VF11 and earlier BIF/RCC/NBIO register families are outside this chunk, so this report cannot confirm full-file consistency of all SR-IOV VF blocks.
- The matching NBIO 2.3 mask/shift header is outside this chunk; bit-level meanings and access-width requirements cannot be verified from these offsets alone.
- Consumer call sites that program these registers are outside this header, so this chunk does not reveal which macros are actively used by Linux for this ASIC.
- The source generator and authoritative register database are not present in this chunk, so reserved gaps, aliases, and block ordering are treated as generated hardware-contract details rather than locally provable design choices.

