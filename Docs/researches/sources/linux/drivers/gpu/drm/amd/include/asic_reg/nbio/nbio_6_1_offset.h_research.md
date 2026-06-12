# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c0875a664aa1_0001: lines 1-2482
- chunk_26415fa2cdb7_0002: lines 2483-3651

## Synthesized Findings

### chunk_c0875a664aa1_0001 lines 1-2482

# Chunk Research: chunk_c0875a664aa1_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`
Line range: 1-2482

## Scope

This chunk is the opening slice of the generated AMD NBIO 6.1 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_6_1_OFFSET_HEADER` include guard, and exports preprocessor constants for NBIO/PCIe configuration-space and MMIO register offsets.

The range is data-only. It defines no functions, structs, enums, inline helpers, runtime branches, or storage. Its public API is the set of `#define` symbols consumed by AMDGPU driver code and matching register default/shift-mask headers. The chunk contains 2,340 `#define` lines including the include guard and many `_BASE_IDX` companion macros.

## APIs And Register Surface

- Header guard: `_nbio_6_1_OFFSET_HEADER` is opened in this chunk and closes after the requested range.
- PCI configuration-space offset macros:
  - `cfgPSWUSCFG0_*` covers the upstream/root-port style bridge config block, including PCI identity, command/status, bridge windows, PMI, PCIe device/link capability registers, MSI, SSID/MSI-map, VC, AER, secondary PCIe, lane equalization, ACS, multicast, LTR, ARI, L1 PM substate, and ESM offsets.
  - `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*` cover endpoint function 0 and function 1 config spaces. They include BARs, ROM BAR, MSI/MSI-X, PCIe capability groups, AER logs, resize-BAR-style capability offsets, power budget, DPA, ACS, ATS, PRI/page request, PASID, TPH requester, multicast, LTR, ARI, SR-IOV, and AMD GPUIOV vendor-specific mailbox/scheduling/framebuffer registers.
  - `cfgBIF_CFG_DEV0_SWDS0_*` covers the downstream/switch bridge config block, with bridge-window registers, slot controls, MSI, SSID, PCIe/VC/AER/secondary/lane/ACS offsets.
  - `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through `cfgBIF_CFG_DEV0_EPF0_VF15_0_*` repeat a compact virtual-function config-space layout for 16 VFs. Each VF block includes identity, BARs, PCIe capabilities, MSI/MSI-X, vendor-specific, AER, ATS, and ARI offsets.
- MMIO/indirect-access macros:
  - `mmMM_INDEX`, `mmMM_DATA`, and `mmMM_INDEX_HI` define the PF/VF system indirect register aperture.
  - `mmSYSHUB_INDEX_OVLP`, `mmSYSHUB_DATA_OVLP`, `mmPCIE_INDEX`, `mmPCIE_DATA`, `mmPCIE_INDEX2`, and `mmPCIE_DATA2` define system/PCIe indirect index-data windows.
  - `mmSBIOS_SCRATCH_*`, `mmBIOS_SCRATCH_*`, `mmBIF_RLC_INTR_CNTL`, `mmBIF_VCE_INTR_CNTL`, `mmBIF_UVD_INTR_CNTL`, and `mmGFX_MMIOREG_CAM_*` expose scratch, interrupt, and graphics MMIO remap/CAM control offsets.
  - `mmSYSHUB_INDEX` and `mmSYSHUB_DATA` define the syshub indirect pair in the `syshubdec` address block.
  - `mmRCC_*`, `mmEP_PCIE_*`, `mmDN_PCIE_*`, `mmPCIE_*`, and `mmBIF_*` define BIFDEC1/RCC/endpoint/downstream/BIF control offsets, including straps, PCIe control/status, DPA allocation aliases, reset, doorbell, bus-number, peer-FB offset, LTR, BACO, interrupt, and pending-transaction registers.
- `_BASE_IDX` macros pair with MMIO symbols and identify the SOC15-style register base index. In this chunk, base index `0` is used for system/syshub indirect windows, `1` for scratch/BIOS/GFX CAM registers in SYSDEC, and `2` for BIFDEC1/RCC/BIF registers.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard: once `_nbio_6_1_OFFSET_HEADER` is defined, repeated inclusion skips all definitions.

The implied consuming flow is:

1. ASIC-specific AMDGPU code includes this offset header, often with `nbio_6_1_sh_mask.h` and `nbio_6_1_default.h`.
2. Code passes `mm*` symbols and `_BASE_IDX` values into SOC15 register access helpers, or uses `cfg*` symbols as PCI configuration offsets.
3. Shift/mask headers define fields for the raw offsets, while this file supplies only the register locations.

## State Model

This chunk does not store or mutate state. It encodes hardware address/layout state as constants:

- `cfg*` values are byte offsets in PCI configuration space. Mixed 8-bit, 16-bit, and 32-bit register offsets are visible, for example identity bytes around `0x0000`, MSI aliases at `0x00a8`/`0x00ac`, DPA byte-sized substate allocation offsets, and enhanced capabilities above `0x0100`.
- Repeated config-space values across EPF0, EPF1, and VF0-VF15 are intentional because each function has its own config aperture with the same relative layout.
- Some different macro names intentionally share the same numeric offset because they represent alternative register interpretations. Examples include MSI 32-bit/64-bit aliases such as `*_MSI_MSG_ADDR_HI` and `*_MSI_MSG_DATA`, MSI mask/pending aliases, and several packed DPA substate allocation fields.
- `mm*` values are register offsets within named address blocks, with `_BASE_IDX` selecting the access aperture used by SOC15 helpers. The comments identify blocks such as `SYSPFVFDEC[0..767]`, `SYSDEC[0..767]`, `BIFDEC1[13440..14975]`, and `BIFPFVFDEC1[13440..14975]`.
- The chunk ends at `mmBIF_BACO_EXIT_TIME0 0x010c`; its companion base-index macro is on the next line outside the requested range.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `mxgpu_ai.c`, `psp_v3_1.c`, `display/dc/resource/dce120/dce120_resource.c`, and PowerPlay include aggregators `vega10_inc.h` and `vega12_inc.h`.
- The file has no local `#include` directives and depends only on the C preprocessor.
- Correct use depends on sibling generated NBIO 6.1 headers:
  - `nbio_6_1_default.h` supplies reset/default values for many of these symbols.
  - `nbio_6_1_sh_mask.h` supplies field positions and masks.
- Runtime access depends on AMDGPU/SOC15 register helpers and PCI config access paths outside this header. This chunk alone cannot say whether a symbol is read through MMIO, indirect index/data, firmware table logic, or PCI config-space helpers.
- Similar symbols exist in other ASIC-version headers such as `nbio_2_3_offset.h`, `nbio_7_0_offset.h`, `nbio_7_4_offset.h`, and `nbif_6_1_offset.h`; consumers must include the header matching the selected IP version.

## Risks And Invariants

- The main invariant is generated register-map fidelity. Changing a numeric offset, macro name, or `_BASE_IDX` can silently redirect hardware programming to the wrong register.
- Repeated VF blocks are highly regular but should not be deduplicated manually; the generated symbol names are the compatibility contract for existing driver code and token-pasting helpers.
- Shared numeric offsets are not necessarily duplicate bugs. Many PCI capability layouts intentionally alias fields depending on MSI width, packed byte fields, or endpoint versus bridge interpretation.
- `cfg*` and `mm*` namespaces represent different access paths. A value that looks numerically valid in one namespace can be wrong if used with the other access mechanism.
- Virtualization-sensitive registers are prominent: SR-IOV, GPUIOV, ATS, PASID, PRI/page request, doorbell aperture, VF framebuffer allocation, HVVM mailbox, reset control, requester-ID restore, and peer-FB offset macros affect isolation, enumeration, and reset behavior.
- Power/link-management registers such as DPA allocation, LTR, L1 PM substate, lane equalization, clock request, BACO, and PCIe speed/control offsets are sequencing-sensitive in consumers, but sequencing rules are not represented here.
- The chunk boundary splits a register/base-index pair at `mmBIF_BACO_EXIT_TIME0`, so any mechanical completeness check over this chunk alone will see that symbol without its `_BASE_IDX` companion.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is outside this chunk.
- `mmBIF_BACO_EXIT_TIME0_BASE_IDX` starts at line 2483, just after the requested range. Later lines continue the `nbio_nbif_bif_bx_pf_BIFDEC1` block with more BACO timers, memory/power status, HDP flush, GPUIOV, mailbox, LUT, pad, and related BIF control offsets.
- This range provides offsets only. Field meanings require the NBIO 6.1 shift/mask header, and reset values require the NBIO 6.1 default header.
- The chunk shows generated address-block comments but not the SOC15 base-address tables that turn `_BASE_IDX` plus offset into an absolute MMIO address.
- Consumer-side control flow is outside the chunk, so this report cannot determine which of the many generated offsets are actively used on Vega10/Vega12 paths versus retained as generated reference data.


### chunk_26415fa2cdb7_0002 lines 2483-3651

# Chunk Research: chunk_26415fa2cdb7_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`
Line range: 2483-3651

## Scope

This chunk is the final slice of the generated NBIO 6.1 register-offset header. It starts mid-address-block with the base-index companion for `mmBIF_BACO_EXIT_TIME0`, continues through NBIF/BIF, GDC, RCC MSI-X, SR-IOV PF/VF register-map definitions, and ends with the closing `#endif` after the visible SYSHUB indirect register offsets.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. The visible API is a set of `#define` constants that consumers pass to NBIO/SOC15 register-address helpers.

## APIs And Data Defined

- The chunk contains 1,012 visible `#define` directives: 535 offset or indirect-address macros and 477 `*_BASE_IDX` macros.
- `mm...` macros define NBIO MMIO register offsets, usually paired with `mm..._BASE_IDX` values that select the NBIO base segment. Visible base indexes are mostly `2`, with `0` for VF indirect MM index/data registers and `3` for RCC MSI-X table/PBA registers.
- `ixSYSHUB_MMREG_IND_...` macros define indirect SYSHUB register addresses and do not have `*_BASE_IDX` companions in this chunk.
- The chunk begins with the tail of the preceding NBIF/BIF block: BACO exit timers, memory type control, SMU/BIF VDDGFX status and aperture lower/upper pairs, global doorbell aperture registers, HDP remap flush controls, BIF ring-buffer registers, mailbox index, GPU IOV config sizes, and BIF pad controls.
- `nbio_nbif_bif_bx_pf_BIFPFVFDEC1` defines PF0 BIF status, atomic error log, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done, BIF transaction pending, mailbox transmit/receive buffers, mailbox control, mailbox interrupt control, and VM/HV mailbox offsets.
- `nbio_nbif_gdc_GDCDEC[14976..15487]` defines GDC/SHUB controls and doorbell ranges for SDMA0, SDMA1, IH, MMSCH0, plus doorbell fence and S2A misc control.
- `nbio_nbif_rcc_pf_0_BIFDEC2` defines RCC PF0 GFX MSI-X vector 0-2 address/data/control registers and the MSI-X pending-bit array.
- VF0 through VF15 repeat two register-map shapes: `SYSPFVFDEC` exposes `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`; `BIFPFVFDEC1` exposes the same BIF status, doorbell self-ring, HDP flush/coherency, transaction-pending, and mailbox register set as the PF-facing block, with the VF number encoded in the macro name.
- `syshub_mmreg_ind_syshubind` defines indirect SYSHUB SOCCLK/SHUBCLK controls, DMA/HST client QoS and client-limit controls, clock-gating and idle/timer/scratch registers, plus NIC400 fabric function-modifier offsets.

## Control Flow

There is no runtime control flow in this header chunk. Control flow is affected indirectly when driver code expands these constants into register addresses.

The typical consuming flow is:

1. NBIO, power-management, PSP, or SR-IOV code includes `nbio_6_1_offset.h` and the matching `nbio_6_1_sh_mask.h`.
2. A macro such as `SOC15_REG_OFFSET(NBIO, 0, mmREGISTER)` combines `mmREGISTER_BASE_IDX` with `mmREGISTER` through the device's `adev->reg_offset` table.
3. The computed offset is passed to MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_NO_KIQ`, or `WREG32_NO_KIQ`.
4. The companion mask/shift header supplies field-level access through helpers such as `REG_SET_FIELD` and `WREG32_FIELD15`.

Visible consumers include `amdgpu/nbio_v6_1.c`, which uses these definitions for HDP remap, SDMA/IH doorbell ranges, PF self-ring doorbell aperture programming, interrupt setup, and VF0 HDP flush remap selection. `amdgpu/mxgpu_ai.c` uses the PF mailbox macros for SR-IOV mailbox messaging, ACK IRQ enablement, and reset/access handshakes.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time address data for NBIO 6.1 hardware state.
- Hardware state reached by consumers includes BACO exit timing, VDDGFX aperture/status registers, doorbell apertures and ranges, HDP coherency/flush paths, BIF ring-buffer and transaction-pending state, PF/VF mailboxes, MSI-X state, GDC/SHUB controls, and SYSHUB/NIC400 fabric controls.
- Repeated PF/VF mailbox and HDP flush definitions are part of the SR-IOV ABI between PF, VF, and host/guest mailbox code. Incorrect offsets can break guest access arbitration, FLR/reset notification, or host/VF message exchange.
- The `*_BASE_IDX` values are part of the address contract. A correct numeric offset paired with the wrong base index can still address the wrong MMIO segment.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes this header with `nbio_6_1_default.h`, `nbio_6_1_sh_mask.h`, and `nbio_6_1_smn.h` for NBIO 6.1 register programming.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c` includes this header and the matching mask header for SR-IOV mailbox access on AI-era GPUs.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v3_1.c`, `pm/powerplay/hwmgr/vega10_inc.h`, and `pm/powerplay/hwmgr/vega12_inc.h` also include this offset header.
- Field semantics depend on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`; this chunk only defines offsets and base selectors.
- Reset/default-value comparisons depend on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`, which contains matching default macros for the PF/VF register families.
- Absolute address construction depends on SOC15 infrastructure, especially `SOC15_REG_OFFSET` in `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, and on the device-specific NBIO base-offset table.

## Risks And Invariants

- Numeric fidelity is the central invariant. These generated values are hardware register contracts; changing one offset or base index can silently redirect MMIO while preserving compilation.
- Token-pasting and register helper macros require exact macro names. Prefixes such as `mmBIF_BX_DEV0_EPF0_VF<n>_...`, suffixes such as `_BASE_IDX`, and instance numbers are part of the API.
- This requested range starts with `mmBIF_BACO_EXIT_TIME0_BASE_IDX` without the matching offset macro, which appears just before the chunk. A chunk-local pair checker must treat that as an expected cross-chunk continuation.
- `ixSYSHUB_MMREG_IND_...` symbols intentionally lack `*_BASE_IDX` companions because they are indirect register addresses, not normal SOC15 `mm` offsets.
- PF0 and VF0-VF15 BIFPFVFDEC1 blocks repeat identical offset values under different symbolic names. Duplicate offsets are expected aliases across functions/virtual functions, not automatic errors.
- `nbio_nbif_rcc_dev0_epf0_vf0_BIFPFVFDEC1` appears as an address-block comment with no local macros before the BIF VF0 block. Validators should not assume every address-block comment introduces definitions in the same chunk.
- Doorbell range and mailbox registers have synchronization-sensitive consumers. Wrong offsets or masks can affect interrupt delivery, queue doorbells, host/VF messaging, and reset paths.
- The header closes at line 3651. Any merged report should account for earlier chunks that opened the include guard and defined the preceding NBIO blocks.

## Unresolved Cross-Chunk References

- The matching `mmBIF_BACO_EXIT_TIME0` offset is outside this chunk just before line 2483.
- Earlier chunks define the include guard, licensing header, many preceding NBIO/RCC/BIF register blocks, PCIe index/data registers, BIOS scratch registers, and other offsets used by the same consumers.
- Field-level meanings for every visible register require `nbio_6_1_sh_mask.h`; offsets alone do not describe bit layouts.
- The generated register database or script that explains reserved gaps, block ordering, aliases, and base-index choices is not visible in this chunk.
- Runtime behavior is implemented outside this header in NBIO, PSP, SR-IOV, PowerPlay, and SOC15 access code; this chunk supplies only address constants to those paths.

