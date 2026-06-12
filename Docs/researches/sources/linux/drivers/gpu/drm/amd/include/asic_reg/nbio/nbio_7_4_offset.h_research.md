# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_394f2e9a89fb_0001: lines 1-2440
- chunk_4df45a683db8_0002: lines 2441-4631

## Synthesized Findings

### chunk_394f2e9a89fb_0001 lines 1-2440

# Chunk Research: chunk_394f2e9a89fb_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`
Line range: 1-2440

## Scope

This chunk is the opening slice of the generated AMD NBIO 7.4 register-offset header. It starts with the AMD MIT-style license, opens the `_nbio_7_4_OFFSET_HEADER` include guard, and defines PCI/PCIe configuration-space offsets for NBIO/NBIF address blocks.

The content is data-only preprocessor API: register-name macros mapped to numeric offsets. There are no C functions, structs, enums, inline helpers, executable statements, or runtime control flow. The visible range contains 2,338 `#define` lines including the include-guard macro.

The visible address blocks are:

- `nbio_pcie0_pswuscfg0_cfgdecp`, a bridge/root-port-style `cfgPSWUSCFG0_*` block at lines 26-233.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, a full endpoint function 0 block at lines 236-587.
- `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, a full endpoint function 1 block at lines 590-941.
- `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, a downstream/switch-style `cfgBIF_CFG_DEV0_SWDS0_*` block at lines 944-1117.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` through `nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp`, virtual-function configuration blocks at lines 1120-2440.

## APIs And Data Defined

The API surface is a flat namespace of C preprocessor constants. Each macro maps an ASIC register/configuration field name to a byte offset within the named address block. All visible blocks state `base address: 0x0`; consumers must combine these offsets with the correct address-space selection, base index, or indirect access path outside this header.

The `cfgPSWUSCFG0_*` block models a PCIe bridge/root-port configuration space. It includes standard PCI config IDs and status/control offsets, bridge window registers, PM capability, PCIe device/link capabilities, MSI, SSID/MSI map, vendor-specific and VC enhanced capabilities, device serial number, AER status/mask/severity/header logs, secondary PCIe capability, ACS, multicast, LTR/ARI, L1 PM substate, ESM, data link feature, 16 GT/s PHY/equalization, and lane margining offsets.

The `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*` blocks model physical endpoint function configuration spaces. They include standard PCI endpoint headers, BAR1-BAR6, ROM BAR, interrupt pins, PM and PCIe capabilities, MSI/MSI-X tables, vendor/VC/AER capabilities, resizable BAR controls, power budget, DPA, secondary PCIe, ACS, ATS, page request, PASID, multicast, LTR/ARI, SR-IOV capability and VF BAR controls, TPH requester, data link feature, 16 GT/s/equalization, lane margining, VF resizable BAR controls, and a GPU IOV vendor-specific region.

The GPU IOV vendor-specific region appears for both EPF0 and EPF1. It defines offsets for SR-IOV shadowing, interrupt enable/status, reset control, HVVM mailbox dwords, context/total framebuffer/offsets, P2P over XGMI enable, per-VF framebuffer registers for VF0 through VF30, and scheduler allocation blocks for UVD, VCE, GFX, and UVD1.

The `cfgBIF_CFG_DEV0_SWDS0_*` block is bridge/downstream-port-shaped rather than full endpoint-shaped. It includes bridge bus/window registers, bridge IRQ control, PM/PCIe link and slot capabilities, MSI, SSID, vendor-specific/VC/AER/secondary/ACS capabilities, data link feature, 16 GT/s PHY/equalization, and lane margining. It does not expose the endpoint-only SR-IOV/PASID/PRI/TPH/GPU IOV blocks visible in EPF0/EPF1.

The `cfgBIF_CFG_DEV0_EPF0_VF<n>_0_*` blocks for VF0 through VF15 repeat a compact virtual-function configuration layout. Each VF block includes standard PCI endpoint identification/header/BAR offsets, adapter/ROM/cap pointer/interrupt offsets, PCIe device/link capability and status offsets, MSI/MSI-X offsets, vendor-specific capability offsets, AER status/mask/severity/header/TLP prefix logs, ATS offsets, and ARI offsets.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is the include guard opened at line 21 and defined at line 22. The closing guard for the first guarded section is outside this chunk.

Runtime behavior is indirect. Driver code includes this header, then passes these offset macros into AMDGPU register access helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32`, `WREG32`, and field helpers paired with `nbio_7_4_sh_mask.h`. The macros determine which NBIO/NBIF hardware configuration-space location those consumers read or write.

Typical consuming flow:

1. NBIO, PSP, or SMU code includes `nbio/nbio_7_4_offset.h`, often with `nbio/nbio_7_4_sh_mask.h`.
2. A register access helper combines an ASIC block id, instance, base index, and one of these offset macros.
3. Driver code reads, writes, or patches the selected register/configuration location.
4. Hardware state changes or status is decoded according to the corresponding NBIO register layout.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes itself. Its constants describe hardware-visible configuration state that consumers may manipulate.

Consumer-visible state includes PCI IDs, command/status bits, BAR and ROM aperture registers, interrupt/MSI/MSI-X configuration, PM state, PCIe device/link/link2/link3 controls and status, slot controls, AER error status/masks/severity and logs, ACS/ATS/PASID/PRI/ARI/SR-IOV capability controls, LTR and L1 PM substate controls, ESM controls, DLF/16 GT/s/equalization/lane margining controls, and GPU IOV mailbox/framebuffer/scheduler partitioning registers.

Several offsets intentionally alias because PCI capabilities reinterpret the same location depending on configuration mode. Examples visible in this chunk include MSI address/data layouts where `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` can both be `0x00a8`, and 32-bit versus 64-bit MSI mask/pending/data layouts sharing `0x00ac` or `0x00b0`. These aliases are part of the hardware ABI and should not be treated as duplicate-definition bugs.

Many VF blocks share identical offsets with only the VF number embedded in the macro name. The macro name identifies the target function/register contract; the numeric offset alone is not sufficient to identify which PF/VF config aperture is being addressed.

## Dependencies

This header has no `#include` dependencies in the visible range. It depends only on C preprocessor support for object-like macros.

Visible repository consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/arcturus_ppt.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/aldebaran_ppt.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_6_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_inc.h`.

The paired field-layout header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`. The offset macros in this file provide register locations; the shift/mask header provides field encodings for use with `REG_SET_FIELD`, `REG_GET_FIELD`, and related AMDGPU helpers.

Related NBIF/NBIO generated headers for other generations have similar macro names and layouts, but they are not interchangeable. Some nearby headers use different naming without the `_0` suffix or contain extra fields such as extended MSI data, so cross-generation substitution is unsafe without ASIC validation.

## Risks And Invariants

Exact generated-register-map fidelity is the main invariant. These offsets encode a hardware ABI; changing one numeric value can make driver code read or write the wrong PCIe/NBIO configuration register.

Macro spelling is also ABI-like inside the driver tree. Consumers and generated field helpers rely on precise names, and some names include function, VF number, or `_0` instance suffixes even when offsets repeat.

Offset aliases are expected in PCI config-space capability layouts. Deduplicating aliases mechanically can break 32-bit versus 64-bit MSI interpretations or capability-specific naming used by consumers.

The blocks are highly repetitive, especially EPF0/EPF1 and VF0-VF15. Copy/paste or generator drift is hard to detect by compilation alone because a wrong offset remains a valid integer macro.

Security and virtualization-sensitive registers are exposed as ordinary constants. SR-IOV, VF BARs, GPU IOV mailbox/context/framebuffer partitioning, ATS, PASID, PRI, ARI, ACS, interrupt masking, and P2P-over-XGMI controls affect isolation and device assignment behavior when programmed by higher-level code.

The visible include guard is not closed inside the requested range. This slice alone is not a standalone compilable header even though it ends at a clean block boundary.

## Unresolved Cross-Chunk References

Lines after 2440 continue the same source file with additional NBIO/NBIF offset blocks, beginning with `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` at line 2448. Those later sections are outside this report.

The first visible include-guard `#endif` is outside this chunk. Later file structure appears to contain additional generated sections after that guard, so whole-file guard behavior must be analyzed in a later chunk or merged report.

The corresponding bitfield masks and shifts are not in this file; they must be resolved through `nbio_7_4_sh_mask.h`.

Absolute MMIO/SMN addressing, base-index selection, indirect config-space access mechanics, and PF/VF aperture selection are not encoded in this chunk. They are supplied by SOC15/NBIO access helpers, SMN headers, and consuming driver code.

Hardware reset values, legal programming sequences, side effects, and capability enablement policy are not documented here. The header states offsets only; safe sequencing for PCIe link control, SR-IOV, ATS/PASID/PRI, AER, and GPU IOV setup must be inferred from consumers and hardware documentation.


### chunk_4df45a683db8_0002 lines 2441-4631

# Chunk Research: chunk_4df45a683db8_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`
Line range: 2441-4631

## Overview

This chunk is generated AMDGPU NBIO 7.4 register-offset metadata. It contains no functions or executable statements; its public surface is preprocessor constants that map symbolic NBIO/PCIe/BIF/RCC register names to dword or configuration-space offsets, plus a companion `_BASE_IDX` for nearly every `mm*` register. Consumers combine `reg + adev->reg_offset[NBIO_HWIP][instance][reg_BASE_IDX]` through SOC15 register-access macros.

The range starts with the tail of the previous PCI configuration-space block: five `cfgBIF_CFG_DEV0_EPF0_VF15_0_PCIE_*` offsets for ATS and ARI capability/control registers. The main body then defines 942 `mm*` register offsets and 937 `_BASE_IDX` constants across NBIF0/BIF/RCC address blocks. It covers common PF/system registers, host BIOS scratch registers, PCIe endpoint controls, doorbell/MMIO/HDP flush and mailbox state, GDC doorbell ranges, MSI-X tables, and a repeated SR-IOV virtual-function register template for VF0 through VF15.

## APIs

- `cfgBIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_CAP`, `cfgBIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_CNTL`, `cfgBIF_CFG_DEV0_EPF0_VF15_0_PCIE_ARI_ENH_CAP_LIST`, `cfgBIF_CFG_DEV0_EPF0_VF15_0_PCIE_ARI_CAP`, and `cfgBIF_CFG_DEV0_EPF0_VF15_0_PCIE_ARI_CNTL` expose PCI configuration-space offsets for VF15 ATS and ARI structures. These are byte-style config offsets, not SOC15 MMIO offsets.
- `mmMM_INDEX`, `mmMM_DATA`, and `mmMM_INDEX_HI` define the indirect MMIO index/data aperture for the PF system PF/VF decoder. The VF equivalents are repeated as `mmBIF_BX_DEV0_EPF0_VF<n>_MM_INDEX`, `_MM_DATA`, and `_MM_INDEX_HI`.
- `mmSYSHUB_INDEX_OVLP`/`mmSYSHUB_DATA_OVLP`, `mmPCIE_INDEX`/`mmPCIE_DATA`, and `mmPCIE_INDEX2`/`mmPCIE_DATA2` expose indirect access ports in the SYSDEC block. `nbio_v7_4_get_pcie_index_offset()` and `nbio_v7_4_get_pcie_data_offset()` use `mmPCIE_INDEX2` and `mmPCIE_DATA2`.
- `mmSBIOS_SCRATCH_0..3` and `mmBIOS_SCRATCH_0..15` define firmware/driver scratch registers. Display and ATOM BIOS code use the generic `mmBIOS_SCRATCH_*` convention across ASIC families.
- `mmBIF_RLC_INTR_CNTL`, `mmBIF_VCE_INTR_CNTL`, `mmBIF_UVD_INTR_CNTL`, `mmINTERRUPT_CNTL`, and `mmINTERRUPT_CNTL2` provide interrupt-control offsets. NBIO v7.4 code writes `mmINTERRUPT_CNTL2` with `adev->dummy_page_addr >> 8` and updates fields in `mmINTERRUPT_CNTL`.
- `mmGFX_MMIOREG_CAM_ADDR0..7`, `mmGFX_MMIOREG_CAM_REMAP_ADDR0..7`, and related CAM completion controls expose GFX MMIO remap/CAM windows.
- `mmRCC_BIF_STRAP0` and `mmRCC_DEV0_EPF0_STRAP0` expose strap registers. Power-management code checks `mmRCC_BIF_STRAP0` for BACO/MACO platform support; NBIO v7.4 uses `mmRCC_DEV0_EPF0_STRAP0` for revision ID except for Aldebaran-specific local overrides.
- `mmEP_PCIE_*` and `mmPCIE_F[0|1]_DPA_*` define endpoint PCIe control/status, interrupt, PME, requester ID, error, RX/TX, DPA, atomic, and latency-tolerance controls.
- `mmDN_DEV0_*` and `mmRCC_DEV0_*` define downstream/root-complex control registers including reset, VDM support, bus numbering, config apertures, peer FB offsets, LTR, and arbitration state.
- `mmRCC_ERR_LOG`, `mmRCC_DOORBELL_APER_EN`, `mmRCC_CONFIG_MEMSIZE`, `mmRCC_CONFIG_RESERVED`, and guarded `mmRCC_IOV_FUNC_IDENTIFIER` define PF/VF-visible RCC state. NBIO v7.4 reads `mmRCC_CONFIG_MEMSIZE` for reported VRAM size and writes `mmRCC_DOORBELL_APER_EN` through field macros.
- `mmBIF_*` in the BIFDEC1 block define BIF scratch, reset, feature, doorbell, framebuffer, BACO, address-LUT, HDP remap, ring-buffer, mailbox, GPUIOV size, and pad-control registers.
- `mmBIF_BME_STATUS`, `mmBIF_ATOMIC_ERR_LOG`, `mmDOORBELL_SELFRING_GPA_APER_*`, `mmHDP_*_COHERENCY_FLUSH_CNTL`, `mmGPU_HDP_FLUSH_REQ`, `mmGPU_HDP_FLUSH_DONE`, `mmBIF_TRANS_PENDING`, `mmNBIF_GFX_ADDR_LUT_BYPASS`, and `mmMAILBOX_*` define PF-scoped operational state. NBIO v7.4 returns the HDP flush request/done offsets from `mmGPU_HDP_FLUSH_REQ` and `mmGPU_HDP_FLUSH_DONE`, and programs self-ring doorbell apertures through the `mmDOORBELL_SELFRING_GPA_APER_*` constants.
- `mmNGDC_*`, `mmBIF_SDMA0_DOORBELL_RANGE`, `mmBIF_SDMA1_DOORBELL_RANGE`, `mmBIF_IH_DOORBELL_RANGE`, `mmBIF_MMSCH0_DOORBELL_RANGE`, `mmBIF_ACV_DOORBELL_RANGE`, `mmBIF_DOORBELL_FENCE_CNTL`, and `mmS2A_MISC_CNTL` define the GDC doorbell/control slice. NBIO v7.4 programs SDMA, IH, and MMSCH/VCN doorbell ranges from these offsets.
- `mmGFXMSIX_VECT0..2_*` and `mmGFXMSIX_PBA` define the PF MSI-X table/PBA region. Each VF block repeats equivalent `mmRCC_DEV0_EPF0_VF<n>_GFXMSIX_*` names.
- For each `n` from 0 through 15, the chunk defines a VF template:
  - `mmBIF_BX_DEV0_EPF0_VF<n>_MM_*` indirect aperture registers.
  - `mmRCC_DEV0_EPF0_VF<n>_RCC_*` error, doorbell aperture, memory-size, reserved, and IOV function-identifier registers.
  - `mmBIF_BX_DEV0_EPF0_VF<n>_*` BME, atomic error, doorbell self-ring, HDP coherency/flush, transaction-pending, address-LUT bypass, mailbox, and VM/HV mailbox registers.
  - `mmRCC_DEV0_EPF0_VF<n>_GFXMSIX_*` MSI-X vector/PBA registers.

## Control Flow

There is no runtime control flow in this header. The effective control flow is macro expansion at compile time:

1. A driver includes `nbio_7_4_offset.h`.
2. Code passes one of these constants to access helpers such as `SOC15_REG_OFFSET(NBIO, 0, reg)`, `RREG32_SOC15(NBIO, 0, reg)`, `WREG32_SOC15(NBIO, 0, reg, value)`, or display-side `NBIO_BASE(mm..._BASE_IDX) + mm...`.
3. `soc15_common.h` expands the access to `adev->reg_offset[NBIO_HWIP][inst][reg_BASE_IDX] + reg`.
4. The resulting absolute MMIO offset is read, written, returned to other subsystems, or embedded into ring/firmware programming sequences.

Runtime behavior is therefore controlled by consumers, not by this file. Visible in-tree NBIO v7.4 consumers use these offsets to enable/disable framebuffer access, expose memory size, configure doorbell apertures/ranges, set interrupt dummy-read policy, return HDP flush and PCIe indirect-access offsets, clear BACO dummy mode on selected IP versions, and inspect strap state for power features.

The VF0-VF15 blocks are not loops in C, but they encode a repeated hardware schema. Any consumer that builds VF-specific register names must select the fully expanded symbol for a given VF; this chunk does not provide arithmetic helpers for deriving the VF name or base.

## State

- The header itself stores no mutable state. All state is in hardware registers addressed by these constants.
- `_BASE_IDX` values are part of the address contract. In this chunk, SYS/PF indirect registers use segment 0, scratch and many SYSDEC registers use segment 1, most RCC/BIF/GDC/PF/VF operational registers use segment 2, and MSI-X table/PBA registers use segment 3.
- The base segment values are supplied outside this file by per-ASIC IP offset tables loaded into `adev->reg_offset[NBIO_HWIP][instance]` or by display `NBIO_BASE__INST0_SEG*` macros. The offset constants in this chunk are relative to those base segments.
- Hardware state exposed by the chunk includes firmware scratch registers, PCIe index/data windows, straps, endpoint control and error registers, memory-size/config apertures, doorbell apertures and ranges, interrupt controls, framebuffer enable, BACO state, HDP flush/coherency controls, ring-buffer and mailbox registers, GPUIOV config sizes, pad controls, and MSI-X state.
- PF and VF names often share the same relative offset values. Isolation depends on the hardware decoder and selected symbol/base path, not on unique offset numbers alone.

## Dependencies

- `soc15_common.h` defines `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and related helpers that require each `reg` token to have a matching `reg_BASE_IDX` token. Missing or wrong `_BASE_IDX` values break address calculation even when the numeric register offset is correct.
- `nbio_7_4_sh_mask.h` supplies field masks and shifts for many registers in this chunk, such as `RCC_DEV0_EPF0_STRAP0`, `BIF_FB_EN`, `RCC_DOORBELL_APER_EN`, `DOORBELL_SELFRING_GPA_APER_CNTL`, `BIF_*_DOORBELL_RANGE`, `INTERRUPT_CNTL`, `BACO_CNTL`, and `GPU_HDP_FLUSH_DONE`.
- `nbio_v7_4.c` is a primary consumer. It includes this header and programs `mmREMAP_HDP_*`, `mmRCC_DEV0_EPF0_STRAP0`, `mmBIF_FB_EN`, `mmRCC_CONFIG_MEMSIZE`, `mmBIF_SDMA0_DOORBELL_RANGE`, `mmBIF_MMSCH0_DOORBELL_RANGE`, `mmRCC_DOORBELL_APER_EN`, `mmDOORBELL_SELFRING_GPA_APER_*`, `mmBIF_IH_DOORBELL_RANGE`, `mmINTERRUPT_CNTL*`, `mmGPU_HDP_FLUSH_*`, `mmPCIE_INDEX2`, `mmPCIE_DATA2`, and `mmBACO_CNTL`.
- PM files such as Arcturus/Navi/Sienna powerplay code include or share these NBIO offset names to read strap state, especially `mmRCC_BIF_STRAP0`.
- PSP and display-resource files include this header to keep their register tables and firmware interactions aligned with NBIO 7.4 offsets, even when the exact symbols used are selected through macros elsewhere.
- The first five `cfgBIF_*` names depend on the preceding chunk for their complete address-block context. They are PCI config-space offsets and do not have `_BASE_IDX` companions.
- The guarded `#ifndef mmRCC_IOV_FUNC_IDENTIFIER` depends on possible earlier definitions from other included headers, preventing a duplicate macro definition while still providing the NBIO 7.4 offset when absent.

## Risks

- The chunk starts mid-block. The `cfgBIF_CFG_DEV0_EPF0_VF15_0_PCIE_*` definitions at lines 2441-2445 are only the tail of a larger config-space VF15 block, so local readers cannot infer all surrounding capabilities from this range alone.
- Register offsets and `_BASE_IDX` values are hardware ABI. A one-digit offset error can make the driver read or write a different register, which is especially risky for reset, interrupt, BACO, doorbell, HDP flush, and mailbox controls.
- `_BASE_IDX` mistakes are as dangerous as offset mistakes. For example, many relative offsets are small and repeated across decoders; using segment 0 or 3 when segment 2 is required can target an unrelated aperture.
- PF and VF register templates reuse identical relative offsets. Software that chooses a PF symbol where a VF symbol is required, or vice versa, can cross privilege/isolation boundaries in SR-IOV paths.
- Doorbell and HDP registers are stateful synchronization points. Bad offsets for `mmBIF_*_DOORBELL_RANGE`, `mmDOORBELL_SELFRING_GPA_APER_*`, `mmGPU_HDP_FLUSH_REQ`, or `mmGPU_HDP_FLUSH_DONE` can cause queue submission failures, stale CPU/GPU memory visibility, interrupt loss, or writes to unintended MMIO.
- The chunk includes chip-family common names, but `nbio_v7_4.c` also contains local Aldebaran overrides for some offsets. Consumers must honor those runtime ASIC-specific branches rather than assuming every NBIO 7.4-family part uses the generic symbol here.
- The generated register names are not type-safe. Config-space `cfg*` offsets, MMIO `mm*` offsets, and SMN constants from separate headers can all be plain integers; mixing access methods may compile but address the wrong bus or aperture.
- Several names are generic (`mmMAILBOX_*`, `mmBACO_CNTL`, `mmINTERRUPT_CNTL`) and rely on include ordering and prefix conventions to avoid collisions with other ASIC register headers.
- The VF blocks are mechanically repetitive. Manual edits or partial regeneration can easily make one VF differ from the others in ways that are not obvious in code review.

## Unresolved Cross-Chunk References

- The complete PCI configuration-space context before line 2441 is outside this chunk, including the start of the VF15 config block and neighboring capability offsets.
- Lines after 4631 are outside this chunk; the final `#endif` and any later generated content or include-guard closure must be checked in adjacent chunks.
- Field semantics are mostly not present here. Bit-level behavior lives in `nbio_7_4_sh_mask.h`, local masks in `nbio_v7_4.c`, and hardware documentation.
- Absolute base addresses are not defined here. They come from per-ASIC IP offset headers and initialization code that populates `adev->reg_offset[NBIO_HWIP]`.
- Higher-level runtime policies for SR-IOV VF access, mailbox protocol, BACO transitions, HDP flush sequencing, and doorbell programming are in driver code outside this header.
- The guarded `mmRCC_IOV_FUNC_IDENTIFIER` suggests possible duplicate definitions from other chunks or headers; the exact include-order cases are not visible in this slice.

