# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_da0b2f7f81a1_0001: lines 1-2493
- chunk_34793cee890e_0002: lines 2494-4955
- chunk_2e435035aff4_0003: lines 4956-7390
- chunk_49c8db5e4a92_0004: lines 7391-10029
- chunk_b79aa7540ef8_0005: lines 10030-11287

## Synthesized Findings

### chunk_da0b2f7f81a1_0001 lines 1-2493

# Chunk Research: chunk_da0b2f7f81a1_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`
Line range: 1-2493

## Scope

This chunk is the opening portion of the generated NBIF 6.3.1 register-offset header. It contains the AMD/MIT license, the include guard `_nbif_6_3_1_OFFSET_HEADER`, and macro-only register metadata for NBIF PCIe configuration space, BIF/RCC/GDC MMIO blocks, and the beginning of the expanded `reg*` config-space definitions.

Within lines 1-2493 there are 2362 `#define` entries: 1052 `cfg*` byte-offset macros, 655 `reg*` register-index macros, 654 matching `*_BASE_IDX` macros, and the include guard define. No functions, structs, enums, storage definitions, inline helpers, or preprocessor conditionals beyond the guard appear in this chunk.

## APIs and Exports

The exported interface is entirely preprocessor constants consumed by AMDGPU/display code and by companion register mask/shift headers. The visible naming layers are:

- `cfg*` constants, which expose PCI configuration-space byte offsets relative to an address block whose comment shows base address `0x0`.
- `reg*` constants, which expose SOC15-style register indices suitable for access helpers such as `SOC15_REG_OFFSET`.
- `*_BASE_IDX` constants paired with most `reg*` constants, selecting the NBIO base index used by SOC15 register address computation.

The first config-space layer covers:

- `cfgIRQ_BRIDGE_CNTL` for `nbif_bif_cfg_dev0_rc_bifcfgdecp`.
- `cfgBIF_CFG_DEV0_EPF0_*` physical function 0 config offsets, including PCI identity/header fields, BARs, power management, PCIe capability structures, MSI/MSI-X, AER, SR-IOV, ACS, PASID, LTR, ARI, 16GT/32GT link controls, lane equalization, margining, DPA, power budget, and resizable VF BAR capabilities.
- `cfgBIF_CFG_DEV0_EPF0_VF0_*` through `VF7_*` virtual-function config offsets. Each VF block repeats a smaller subset: PCI identity/header fields, BARs, PCIe/link capabilities, MSI/MSI-X, vendor-specific capability, AER header/log fields, TLP prefix logs, and ARI capability. `VF0` is later repeated in the `reg*` layer at the end of this chunk.
- `cfgBIF_CFG_DEV0_EPF1_*` endpoint function 1 config offsets, similar to EPF0 but without every 16GT/32GT/margining item visible in EPF0.

The MMIO-style `reg*` layer starts after the config offsets and covers these address blocks before returning to config-space `reg*` definitions:

- `regBIF_BX_PF0_MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, and matching RSMU index/data registers in `nbif_bif_bx_pf_SYSPFVFDEC`.
- `regBIF_BX0_PCIE_INDEX`, `PCIE_DATA`, `PCIE_INDEX2`, `PCIE_DATA2`, high-index registers, BIOS/SBIOS/driver/firmware scratch registers, interrupt controls, and GFX MMIOREG CAM remap controls in `nbif_bif_bx_SYSDEC`.
- RCC downstream, downstream-port, endpoint, device, EPF0 MSI-X vector, and strap registers, including PCIe control/status, error, link-speed, DPA allocation, IOV, peer FB offsets, bus-number lists, and requester-ID restore controls.
- BIF reset, interrupt, doorbell, HDP flush/coherency, BACO, ring-buffer, mailbox, pad-control, and transaction-pending registers.
- GDC and GDC S2A doorbell/control/status registers.
- Config-space `regIRQ_BRIDGE_CNTL`, then `regBIF_CFG_DEV0_EPF0_*` for physical function 0, and the beginning of `regBIF_CFG_DEV0_EPF0_VF0_*`.

Search within the repository shows this header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`; the visible `regBIF_BX0_PCIE_INDEX` family is also used through NBIO access helpers in AMDGPU source files.

## Address Blocks and Line Map

The chunk's generated block comments are the main organization mechanism:

- Lines 27-31: root-complex config byte offset, 1 define.
- Lines 32-286: EPF0 config byte offsets, 251 defines.
- Lines 287-942: EPF0 VF0-VF7 config byte offsets, 78 defines per VF block.
- Lines 943-1122: EPF1 config byte offsets, 176 defines.
- Lines 1123-1876: MMIO register-index blocks for BIF, RCC, and GDC, each `reg*` paired with `*_BASE_IDX`.
- Lines 1877-1882: root-complex config register-index form of `IRQ_BRIDGE_CNTL`.
- Lines 1883-2388: EPF0 config register-index form, 502 defines because each functional register gets a `*_BASE_IDX`.
- Lines 2389-2493: start of EPF0 VF0 config register-index form, ending mid-block at `regBIF_CFG_DEV0_EPF0_VF0_MSI_PENDING_64`.

The chunk ends before the VF0 `*_BASE_IDX` for `MSI_PENDING_64` and before the remaining VF0/VF1+ register-index definitions, so the last address block is incomplete in this chunk.

## Control Flow

There is no runtime control flow. Compile-time flow is limited to the include guard:

1. If `_nbif_6_3_1_OFFSET_HEADER` is not defined, the header body is emitted.
2. The guard macro is defined.
3. All register constants become visible to the translation unit.

Operational behavior is delegated to users of the constants. For example, SOC15 access macros can combine a `reg*` value and its `*_BASE_IDX` with an IP block instance, while PCI config helpers may use `cfg*` byte offsets for config-space addressing.

## State and Data Model

The only state represented here is hardware address metadata:

- `cfg*` constants are byte offsets inside PCI configuration-space address blocks. Multiple symbolic fields can intentionally share an offset when subfields occupy the same DWORD or when 32-bit and 64-bit MSI layouts alias, such as MSI message data/mask/pending offsets.
- `reg*` constants are register numbers/indices, not C variables. Config-space `regBIF_CFG_DEV0_EPF0_*` values start at `0x10000`; `regBIF_CFG_DEV0_EPF0_VF0_*` values visible here start at `0x18000`.
- `*_BASE_IDX` values identify the register base segment. Visible values include `0` and `1` for SYS/PF index/data windows, `2` for many BIF/RCC/GDC blocks, `3` for EPF0 MSI-X vector table/PBA registers, and `5` for config-space register-index mappings.

The apparent duplicate names across layers are intentional only where prefixes differ: `cfgBIF_CFG_DEV0_EPF0_VENDOR_ID` is the byte offset `0x0000`, while `regBIF_CFG_DEV0_EPF0_VENDOR_ID` is the register index `0x10000` with base index `5`.

## Dependencies and Integration

This file depends on no other header in this chunk and introduces no type-level dependency. Its consumers depend on naming consistency with:

- AMDGPU SOC15 register access helpers, which expect `reg*` and `*_BASE_IDX` naming conventions.
- Companion ASIC register headers for masks/shifts and possibly default values.
- Generated register specs from AMD hardware databases, because many constants correspond directly to PCIe capability layout, NBIF/BIF/RCC/GDC register maps, and virtualization/doorbell/mailbox registers.

Any code using this chunk must choose the correct layer. `cfg*` byte offsets are not interchangeable with `reg*` register indices. Similarly, using a `reg*` value without the matching `*_BASE_IDX` can target the wrong NBIO aperture.

## Risks

- The file is generated and dense; manual edits can silently break hardware addressing. Small numeric mistakes would compile cleanly and fail only at runtime on affected ASICs.
- Aliased offsets are common and look suspicious in isolation. Examples include PCI header subfields sharing DWORD offsets and MSI 32-bit/64-bit layout aliases. Validation should distinguish intentional aliases from accidental duplicates.
- The EPF0/VF/EPF1 blocks are highly repetitive. Copy/paste or generator-template drift could produce one VF/function with an inconsistent offset set while nearby blocks look correct.
- The line range ends in the middle of the `regBIF_CFG_DEV0_EPF0_VF0_*` block. Any whole-file analysis must merge continuation chunks before judging completeness or duplicate/missing macros.
- Base index values are semantically important but not explained in this header. Consumers must rely on SOC15 base-index tables elsewhere in the AMDGPU tree.
- The config-space `reg*` values compress byte offsets into DWORD register indices, so byte-sized fields share the same register index. Code that needs bit positions must use companion mask/shift definitions or PCI config access semantics.

## Unresolved Cross-Chunk References

- The include guard close is outside this chunk, so full header balance is unresolved here.
- The `regBIF_CFG_DEV0_EPF0_VF0_*` block continues after line 2493; its trailing `*_BASE_IDX`, remaining MSI/MSI-X/vendor/AER/ARI entries, and later VF blocks are outside this chunk.
- Full `reg*` mappings for EPF1 and additional VF blocks are not visible in this line range.
- Companion mask/shift headers, generation provenance, and SOC15 base-index tables are external to this chunk and are needed to interpret individual field bits and base-index meanings.
- Runtime users in `nbif_v6_3_1.c`, `dcn401_resource.c`, and NBIO helper files determine which constants are exercised for this ASIC; this chunk alone only exposes the constants.


### chunk_34793cee890e_0002 lines 2494-4955

# Chunk Research: chunk_34793cee890e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`  
Line range: 2494-4955

## Scope

This chunk is a middle slice of the generated NBIF 6.3.1 register-offset header. It contains only preprocessor `#define` constants plus generated `// addressBlock:` and `// base address:` comments. There are no functions, structs, enums, inline helpers, runtime branches, or local includes in this range.

The slice starts inside the `nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp` block, at the tail of VF0 MSI/MSI-X and PCIe extended capability offsets. It then covers full virtual-function config-space blocks for `DEV0_EPF0_VF1` through `DEV0_EPF0_VF7`, full endpoint-function config-space blocks for `DEV0_EPF1` through `DEV0_EPF3`, several RCC decode/control blocks, two RCC PFC blocks, and the beginning of the USB MSI-X table block. The chunk ends mid-table at `regPCIEMSIX_VECT33_ADDR_LO`.

## APIs And Exports

- `regBIF_CFG_DEV0_EPF0_VF0_*` macros in this chunk cover the tail of VF0: MSI pending 64-bit state, MSI-X capability/table/PBA offsets, vendor-specific PCIe extended capability offsets, AER status/mask/severity/header-log/TLP-prefix-log offsets, and ARI capability/control offsets.
- `regBIF_CFG_DEV0_EPF0_VF1_*` through `regBIF_CFG_DEV0_EPF0_VF7_*` define complete PCI configuration register-offset APIs for seven SR-IOV virtual functions. Each VF block uses base index `5` and a 0x400 stride in the macro values: VF1 starts at `0x18400`, VF2 at `0x18800`, through VF7 at `0x19c00`.
- The VF blocks expose standard PCI config header offsets: vendor/device ID, command/status, revision/class, cache-line/latency/header/BIST, BAR1-BAR6, CardBus CIS, adapter ID, ROM base, capability pointer, interrupt/min-grant/max-latency, PCIe capability, device/link capability/control/status, MSI, MSI-X, vendor-specific PCIe, AER, TLP prefix logging, and ARI.
- `regBIF_CFG_DEV0_EPF1_*`, `regBIF_CFG_DEV0_EPF2_*`, and `regBIF_CFG_DEV0_EPF3_*` define endpoint-function config-space offsets. EPF1 starts at `0x10400`, EPF2 at `0x10800`, and EPF3 at `0x10c00`, all with base index `5`.
- EPF1 includes the standard header, vendor/PMI/PCIe capabilities, MSI/MSI-X, vendor-specific capability, device serial number, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI offsets.
- EPF2 and EPF3 include a similar endpoint-function surface, with USB-style `SBRN`, `FLADJ`, and `DBESL_DBESLD` offsets at the same register word before PCIe capability entries. They also include BAR, power-budget, DPA, ACS, PASID, and ARI enhanced capabilities.
- `regRCC_DEV0_1_*` defines RCC root/device control offsets for VDM support, bus control, feature-control misc, link controls, requester-ID restore, LTR local-switch control, MH arbitration, and margin parameter control.
- `regRCC_EP_DEV0_1_*`, `regRCC_DWN_DEV0_1_*`, and `regRCC_DWNP_DEV0_1_*` expose endpoint and downstream PCIe/RCC control offsets, including scratch/control/status, interrupt control/status, RX/TX controls, config and bus controls, strap registers, DPA capability/control/substate power allocation, PME control, requester ID, error control, link-speed control, and LTR message information.
- `regRCC_PFC_AMDGFX_*` and `regRCC_PFC_AMDGFXAZ_*` define PFC offsets for LTR control, PME restore, sticky restore slots 0-5, and auxiliary power control for two PFC decode blocks.
- `regPCIEMSIX_VECT0_*` through `regPCIEMSIX_VECT33_ADDR_LO` define the beginning of an MSI-X table for `nbif_pciemsix_0_usb_MSIXTDEC`, with each vector normally containing `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` offsets. Complete vectors 0-32 are present; vector 33 begins in this chunk and continues in the next chunk.

These macros are the public compile-time API of the chunk. Consumers include this header and pass the `reg*` offset plus matching `_BASE_IDX` to AMDGPU register-access helpers or generated tables. The macros do not create linkable symbols.

## Control Flow

There is no executable control flow. The only ordering is generated declaration order:

1. Continue the VF0 PCIe capability tail from a previous chunk.
2. Emit complete VF1-VF7 config-space offset groups, each introduced by an address-block/base-address comment.
3. Emit complete EPF1-EPF3 endpoint-function config-space offset groups.
4. Emit RCC control/decode groups under a shared `0x10131000` base-address region.
5. Emit two PFC groups at `0x10134000` and `0x10134200`.
6. Begin the USB MSI-X table group at `0x10178000`, ending mid-vector.

Macro ordering is still important for review and generator consistency. Downstream C code normally references these constants by name, but generated-header diffs and chunk merging rely on the address-block ordering staying intact.

## State And Data Model

The represented state is NBIF/PCIe register address metadata, not live software state. Each register-like export usually appears as a pair:

- `reg...` expands to a register offset literal such as `0x18400`, `0xc440`, or `0x1e000`.
- `reg..._BASE_IDX` expands to `5` throughout this chunk, identifying the register aperture/base index expected by AMDGPU access helpers.

Several macro names intentionally alias the same 32-bit register word because they describe different fields or logical PCI config registers inside that word. Examples visible in this chunk include `VENDOR_ID` and `DEVICE_ID` sharing `...400`, `COMMAND` and `STATUS` sharing `...401`, multiple class-code fields sharing `...402`, MSI address/data/mask variants sharing words, `DEVICE_CNTL` and `DEVICE_STATUS` sharing the same word, and `ARI_CAP`/`ARI_CNTL` sharing the same word.

The config-space layout is highly regular:

- VF1-VF7 are sparse SR-IOV VF config blocks with no vendor/PMI/BAR/power-budget/PASID capability blocks beyond the VF-specific set visible here; each VF address range advances by `0x400`.
- EPF1-EPF3 are physical endpoint-function config blocks with fuller capability sets. EPF1 has device serial number entries at `0x10450`-`0x10452`; EPF2/EPF3 instead show USB-related `SBRN`, `FLADJ`, and `DBESL_DBESLD` entries at `0x10818`/`0x10c18`.
- RCC and PFC offsets use compact contiguous register ranges: RCC root starts at `0xc440`, RCC endpoint at `0xc44c`, downstream at `0xc468`, downstream-port controls at `0xc475`, PFC AMDGFX at `0xd040`, and PFC AMDGFXAZ at `0xd0c0`.
- The MSI-X table uses a strict four-dword stride per vector: vector N has address low at `0x1e000 + 4*N`, address high at `+1`, message data at `+2`, and control at `+3`. This chunk includes complete vectors 0-32 and the first dword of vector 33.

## Dependencies

- The chunk depends on the include guard and license/header comments opened before this range. The guard is not closed in this chunk.
- Consumers depend on the generated AMDGPU register-access convention where `reg*` offset macros are paired with `*_BASE_IDX` macros.
- Field definitions, masks, and bit shifts are not present here. Interpretation of individual bits requires the matching NBIF 6.3.1 mask/header files or the hardware register specification.
- The first visible VF0 line is a `_BASE_IDX` for `regBIF_CFG_DEV0_EPF0_VF0_MSI_PENDING_64`; the corresponding offset macro is in the previous chunk.
- The MSI-X table continues after line 4955, starting with the rest of vector 33 and later vectors.

## Risks And Fragility

- This is generated hardware metadata. Manual edits to offsets or base indices can compile cleanly while causing register accesses to target the wrong PCIe/NBIF register.
- The repeated VF and EPF blocks invite off-by-one or copy/paste mistakes. A wrong 0x400 stride, VF number, or EPF number would be hard to spot in normal C compilation.
- Many macros intentionally share the same offset because they name fields within one dword. A deduplication or "duplicate cleanup" pass would be unsafe.
- The range starts and ends in the middle of logical groups. Review or merge tooling must not treat this chunk as a complete VF0 or MSI-X table description.
- Base index `5` is uniform in this chunk; changing any single `_BASE_IDX` is suspicious unless backed by register-generation data.
- The EPF1/EPF2/EPF3 differences are meaningful. Normalizing EPF2/EPF3 to EPF1, or vice versa, could incorrectly add or remove device-serial-number or USB-specific capability offsets.
- Address-block comments are not compiled, but they preserve the mapping from generated macro groups to hardware decode blocks. Moving macros across comments can mislead maintainers and generated-report tooling.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the beginning of `nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, including the missing `regBIF_CFG_DEV0_EPF0_VF0_MSI_PENDING_64` offset and the VF0 header/capability definitions before line 2494.
- Next chunk context is needed for the completion of `nbif_pciemsix_0_usb_MSIXTDEC`, beginning with the remaining vector 33 fields and later MSI-X vectors.
- Header-level include-guard closure and any file-level generated-source notes are outside this range.
- Bit-level behavior for PCIe capabilities, AER, DPA, ACS, PASID, ARI, RCC controls, PFC controls, and MSI-X vector control is unresolved in this offset-only chunk and must be read from matching mask/sh-mask headers or hardware documentation.
- The final per-file report should reconcile this chunk's VF/EPF/RCC/PFC/MSI-X coverage with adjacent chunks to avoid double-counting VF0 and to note that MSI-X table coverage is split.


### chunk_2e435035aff4_0003 lines 4956-7390

# Chunk Research: chunk_2e435035aff4_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`
Line range: 4956-7390

## Scope

This chunk is a generated AMD NBIF 6.3.1 register-offset header slice. It contains only preprocessor `#define` constants: register offset macros named `reg...` and their companion `reg..._BASE_IDX` macros. There are no C types, functions, inline helpers, executable statements, or local comments beyond address-block annotations.

The range starts in the middle of the `nbif_pciemsix_0_usb_MSIXTDEC` address block, continues through several complete NBIF/RCC/BIF blocks, and ends in the middle of the `nbif_bif_misc_bif_misc_regblk` block. The line range contains 2,403 `#define` lines: 1,201 register-offset macro definitions and 1,202 `BASE_IDX` definitions. The extra base-index entry is because line 4956 is `regPCIEMSIX_VECT33_ADDR_LO_BASE_IDX`; the matching `regPCIEMSIX_VECT33_ADDR_LO` offset is on the previous line outside this chunk.

## APIs and Macro Surface

- `regPCIEMSIX_VECT33_*` through `regPCIEMSIX_VECT255_*`: MSI-X table offsets for USB/NBIF vector entries. Each complete vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` offsets plus matching `_BASE_IDX` macros. In this chunk, vector 33 is partial at the start, vectors 34-255 are complete.
- `regRCC_PFC_USB_RCC_PFC_*`: USB PFC register offsets for `LTR_CNTL`, `PME_RESTORE`, `STICKY_RESTORE_0` through `STICKY_RESTORE_5`, and `AUXPWR_CNTL`.
- `regRCC_PFC_PD_CONTROLLER_RCC_PFC_*`: PD-controller PFC offsets with the same layout as the USB PFC group.
- `regPCIEMSIX_PBA_0` through `regPCIEMSIX_PBA_7`: MSI-X pending-bit-array offsets for the `nbif_pciemsix_0_usb_MSIXPDEC` block.
- `regSHADOW_COMMAND`, `regSHADOW_BASE_ADDR_1`, `regSHADOW_BASE_ADDR_2`, `regSHADOW_IRQ_BRIDGE_CNTL`, `regSUC_INDEX`, and `regSUC_DATA`: shadow-register and SUC indexed-access offsets.
- `regSUM_INDEX`, `regSUM_DATA`, and `regSUM_INDEX_HI`: software-use/SUM indexed-access offsets.
- `regRCC_STRAP1_RCC_DEV0_PORT_STRAP*`, `regRCC_DEV1_PORT_STRAP*`, `regRCC_DEV2_PORT_STRAP*`, `regRCC_STRAP1_RCC_BIF_STRAP*`, and `regRCC_*_EPF*_STRAP*`: RCC strap register offsets for device ports, BIF straps, and endpoint-function straps.
- `regHARD_RST_CTRL`, `regRSMU_SOFT_RST_CTRL`, `regSELF_SOFT_RST`, `regBIF_GFX_DRV_VPU_RST`, `regBIF_RST_MISC_CTRL*`, `regDEV0_PF*_FLR_RST_CTRL`, interrupt status/mask offsets, `regBIF_PF_FLR_RST`, `regBIF_DEV0_PF*_DSTATE_VALUE`, `regDEV0_PF*_D3HOTD0_RST_CTRL`, `regBIF_PORT0_DSTATE_VALUE`, and `regBIF_USB_SHUB_RS_RESET_CNTL`: BIF reset, FLR, D-state, and interrupt-control offsets.
- `regREGS_ROM_OFFSET_CTRL`, `regNBIF_STRAP_BIOS_CNTL`, `regMISC_SCRATCH`, `regINTR_LINE_POLARITY`, `regINTR_LINE_ENABLE`, `regOUTSTANDING_VC_ALLOC`, and `regBIFC_*` through `regBIFC_PERF_CNTL_1`: beginning of the BIF misc register block, including DMA attribute override, BME logging, timer, PASID, SDP, ATHUB, and performance-control offsets.

Every visible `_BASE_IDX` macro expands to `5`. Callers of these generated headers typically combine a `reg...` offset with the same-named `_BASE_IDX` through AMDGPU register access macros; this chunk itself does not define those accessors.

## Address Blocks

- Continuing prior block: `nbif_pciemsix_0_usb_MSIXTDEC`, base address `0x10179000`, visible here as MSI-X vector-table offsets from `0x1e085` through `0x1e3ff`, with the first visible line being the base index for `0x1e084`.
- `nbif_rcc_pfc_usb_RCCPFCDEC`, base address `0x10134400`, offsets `0xd140` through `0xd148`.
- `nbif_rcc_pfc_pd_controller_RCCPFCDEC`, base address `0x10134600`, offsets `0xd1c0` through `0xd1c8`.
- `nbif_pciemsix_0_usb_MSIXPDEC`, base address `0x10179000`, offsets `0x1e400` through `0x1e407`.
- `nbif_rcc_shadow_reg_shadowdec`, base address `0x10130000`, sparse offsets `0xc001`, `0xc004`, `0xc005`, `0xc00f`, `0xc038`, and `0xc039`.
- `nbif_bif_swus_SUMDEC`, base address `0x1013b000`, offsets `0xec38`, `0xec39`, and `0xec3b`.
- `nbif_rcc_strap_rcc_strap_internal`, base address `0x10100000`, strap offsets across `0xc400` through `0xd90e`.
- `nbif_bif_rst_bif_rst_regblk`, base address `0x10100000`, reset/status/mask/D-state offsets across `0xe000` through `0xe231`.
- Beginning of `nbif_bif_misc_bif_misc_regblk`, base address `0x10100000`, visible offsets `0xcc23`, `0xcc81`, and `0xe800` through `0xe831`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in a generated offset namespace. That order still encodes hardware-layout structure:

- MSI-X vector-table offsets are monotonic and regular: each complete vector consumes four consecutive offsets in `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, `CONTROL` order.
- MSI-X PBA offsets immediately follow the vector table in the same base block.
- PFC blocks for USB and PD controller use identical register naming and relative spacing at different base offsets.
- Strap macros are grouped by device/port/function and have intentional gaps where hardware exposes only selected strap numbers for some endpoint-function groups.
- Reset and misc blocks group related status, mask, and control registers, but with sparse offsets where reserved hardware addresses are omitted.

## State and Data Model

The state represented here is external hardware register state, not in-memory C state. The macro names describe hardware-visible categories:

- MSI-X table state: interrupt target address low/high, message data, and vector control per vector.
- MSI-X pending state: PBA words `0` through `7`.
- Power/function-controller state: LTR, PME restore, sticky restore, and auxiliary power control for USB and PD-controller blocks.
- Shadow/SUC/SUM indexed state: index/data pairs and shadow bridge/base controls.
- Strap state: device, port, BIF, and endpoint-function straps. These likely represent latched configuration or firmware-programmed strap fields.
- BIF reset and power-transition state: hard/soft reset controls, FLR controls, interrupt status/mask registers, PF D-state values, and D3hot-to-D0 reset controls.
- BIF misc state: interrupt line controls, outstanding VC allocation, BIFC miscellaneous controls, DMA attribute overrides, BME error logs, PASID controls/status, SDP controls, ATHUB activity control, and performance counter controls.

The constant `BASE_IDX` value `5` is part of the register addressing model used by AMDGPU generated register headers. Consumers must keep each offset paired with the correct base-index macro.

## Dependencies

- The chunk depends on the enclosing header guard, file-level generated-header conventions, and earlier/later address-block definitions in `nbif_6_3_1_offset.h`.
- It is paired conceptually with corresponding mask/shift headers, commonly named like `nbif_6_3_1_sh_mask.h`, which define field-level bit masks for these register offsets. This chunk only gives addresses.
- Downstream users depend on AMDGPU/NBIF register access infrastructure that accepts `reg...` offset and `reg..._BASE_IDX` constants, such as generated read/write helper macros elsewhere in the driver tree.
- The source of truth is likely AMD hardware register generation data. Manual edits would risk diverging from the ASIC register database.
- Address-block comments are needed to interpret the same offset namespace against the correct NBIF block/base. The macros themselves do not carry the full byte base address.

## Risks and Fragile Areas

- The chunk begins on a dangling `_BASE_IDX` macro for `regPCIEMSIX_VECT33_ADDR_LO`; any per-chunk parser that assumes offset/base pairs are fully contained in this range will report an unmatched base-index entry.
- The MSI-X vector table is highly regular; a one-step offset error would shift all later interrupt vector macros. The visible sequence remains regular through `regPCIEMSIX_VECT255_CONTROL` at `0x1e3ff`.
- The strap section intentionally has sparse numbering. Missing suffixes such as some `STRAP1`, `STRAP7`, `STRAP8`, or `STRAP9` entries in endpoint-function groups should not automatically be treated as omissions without checking the hardware spec or generated source data.
- Several address blocks share base address `0x10100000` but use different offset ranges. Consumers must not infer a unique functional block from base address alone.
- The chunk ends at `regBIFC_PERF_CNTL_1_BASE_IDX`, while the misc block continues after this range. A report or tool built only from this chunk will miss later BIFC performance counters, power-break, atomic-error, or other misc registers.
- Register offsets alone do not encode access permissions, reset values, side effects, write-one-to-clear behavior, or field semantics. Those must come from mask/shift headers and hardware documentation.

## Unresolved Cross-Chunk References

- The start of `nbif_pciemsix_0_usb_MSIXTDEC` is before this chunk. It contains earlier MSI-X vectors and the missing `regPCIEMSIX_VECT33_ADDR_LO` offset paired with line 4956.
- The `nbif_bif_misc_bif_misc_regblk` block continues after line 7390. Later macros complete the BIFC performance-counter and misc-control family that starts here.
- Field masks, shifts, and bit-level semantics for all registers are outside this offset header chunk.
- Call sites that read or write these macros are outside this file; this chunk does not show which registers are actually used by the Linux AMDGPU driver for NBIF 6.3.1.
- The generation provenance and ASIC-specific register database are not visible here, so intentional sparse ranges and reserved holes cannot be independently validated from this chunk alone.


### chunk_49c8db5e4a92_0004 lines 7391-10029

# Chunk Research: chunk_49c8db5e4a92_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`  
Line range: 7391-10029

## Scope

This chunk is a middle slice of the generated AMD NBIF 6.3.1 register offset header. It contains preprocessor constants only: symbolic `reg...` register-offset macros and companion `reg..._BASE_IDX` macros. There are no functions, structs, enums, local variables, conditionals, loops, includes, or executable statements in this range.

The range starts inside the already-open `// addressBlock: nbif_bif_misc_bif_misc_regblk` block from earlier lines, covers several complete NBIF/RCC/BIF/GDC address blocks, then covers repeated SR-IOV virtual-function register windows for VF0 through VF11 and the beginning of VF12. The final requested line is `regBIF_BX_DEV0_EPF0_VF12_MM_DATA`; its `_BASE_IDX` companion and later VF12/RCC blocks are outside this chunk.

Within lines 7391-10029 there are 2,367 `#define` lines: 1,184 register-offset macros and 1,183 `_BASE_IDX` macros. The one unmatched visible pair is the terminal `regBIF_BX_DEV0_EPF0_VF12_MM_DATA`, whose `_BASE_IDX` appears after the requested range.

## APIs And Exports

The exported API surface is macro-only:

- `reg<NAME>` maps a generated symbolic register name to a register offset value.
- `reg<NAME>_BASE_IDX` maps that register to a generated base-index selector used by AMDGPU register access helpers.
- `// addressBlock:` and `// base address:` comments describe generated hardware grouping but do not create C symbols.

Visible address-block coverage:

- Lines 7391-7540: tail of `nbif_bif_misc_bif_misc_regblk`, base `0x10100000`, `_BASE_IDX == 5`. The visible tail includes BIFC performance counters, NBIF register-interface error control, SDP and power-gating controls, SMN master endpoint controls, self-ring controls, strap/pending/D-state controls, GMI WRR weights, power-break request, atomic/DMA/PASID error logs, virtual-wire controls, MGCG/deep-sleep controls, SHUB timeout detector controls, pool-credit allocation registers, high perf-counter halves, common count enable/value, and A2S controls.
- Lines 7543-7568: `nbif_bif_ras_bif_ras_regblk`, base `0x10100000`, 12 registers for BIFL RAS central control/status, four RAS leaf controls, four RAS leaf statuses, IOHUB RAS interrupt handling, and RAS virtual-wire from IOHUB.
- Lines 7571-7774: RCC device/downstream/endpoint blocks under base `0x10120000`. These include `regRCC_DWN_DEV0_2_*`, `regRCC_DWNP_DEV0_2_*`, `regRCC_EP_DEV0_2_*`, and `regRCC_DEV0_*` offsets for PCIe scratch/control/config, error, hotplug, link-speed, lane, vendor-specific, atomic/completion, requester, and arbitration state.
- Lines 7775-8140: BIF_BX system, PF, BIF, and PF/VF decode blocks under base `0x10120000`. These define indirect MMIO windows, doorbell aperture high/low/mask controls, scratch registers, SMA/doorbell/HDP/TLB/interrupt/vga/system-device controls, BIF_BX straps, AXI client responses, ordering/poison status, interrupt control, BME/atomic/doorbell/HDP flush/mailbox/VMHV offsets, and RSMU index/data windows.
- Lines 8141-8234: `nbif_rcc_strap_BIFDEC1:1`, base `0x10120000`, with RCC strap offsets for BIF straps, PCIe straps, device/function strap ranges, and several EPF0/EPF1 strap groups.
- Lines 8235-8616: GDC blocks under base `0x1400000`. These include DMA SION and HST SION client burst/credit/control registers, GDC interface/TLB/perf/ATDMA controls, GDC RAS response and leaf controls/statuses, SHUB reset and FLR reset controls, S2A doorbell/interrupt/flush/status controls, and A2S tag/control allocation registers.
- Lines 8617-8630: `nbif_syshub_mmreg_syshubdirect`, base `0x1400000`, with HST clock switch/status and NIC400 function-modification offsets.
- Lines 8631-9974: repeated VF windows for VF0 through VF11, all with comment base `0x0`. For each VF, the generated sequence contains a BIF_BX `BIFPFVFDEC1` group, a BIF_BX `SYSPFVFDEC` group, an RCC `BIFPFVFDEC1` group, and an RCC `BIFDEC2` MSI-X table group.
- Lines 9975-10029: start of the VF12 repeat. This chunk includes the complete VF12 BIF_BX `BIFPFVFDEC1` group and the first two register macros of the VF12 BIF_BX `SYSPFVFDEC` group.

The repeated VF register shapes are consistent:

- BIF_BX VF `BIFPFVFDEC1` groups expose 23 register offsets per complete VF: BME status, atomic error log, doorbell GPA aperture high/low/control, HDP coherency flush/invalidate controls, GPU HDP flush request/done, BIF transaction pending, transmit and receive mailbox dwords 0-3, mailbox control/interrupt control, and `BIF_VMHV_MAILBOX`. These use `_BASE_IDX == 2`.
- BIF_BX VF `SYSPFVFDEC` groups expose `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` for complete visible VFs. These use `_BASE_IDX == 0`.
- RCC VF `BIFPFVFDEC1` groups expose five offsets per complete visible VF: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`. These use `_BASE_IDX == 2`.
- RCC VF `BIFDEC2` groups expose four MSI-X vectors plus a PBA per complete visible VF: each vector has address low, address high, message data, and control offsets, followed by `GFXMSIX_PBA`. These use `_BASE_IDX == 3`.

## Control Flow

There is no runtime control flow in this chunk. The generated source order is declarative:

1. Optional address-block comments identify the logical hardware decode block and nominal base address.
2. Register-offset macros are emitted in hardware-register order, with gaps where the hardware map has reserved or absent addresses.
3. Each register macro is normally followed immediately by a matching `_BASE_IDX` macro.
4. Large PF/VF sections repeat the same macro shape for increasing VF numbers.

Runtime behavior is external. AMDGPU code includes this header, chooses a register macro appropriate for NBIF 6.3.1, and passes the offset/base-index pair to MMIO or indirect-register helper code. Access sequencing, read/write side effects, field extraction, and polling behavior are not represented here.

## State Model

The macros describe hardware-visible register locations, not software-owned state.

The visible `nbif_bif_misc_bif_misc_regblk` tail maps shared NBIF/BIF control state: performance counter halves and selectors, clock/power controls, SMN/SDP routing controls, self-ring/vector controls, interrupt and pending-state controls, GMI scheduling weights, PASID/DMA/atomic error reporting, virtual-wire signaling, SHUB timeout-detection registers, pool-credit allocation, and A2S interface controls.

The BIF RAS block maps reliability/error-state locations for central and leaf RAS status/control plus IOHUB RAS routing.

The RCC and BIF_BX base `0x10120000` blocks map root-complex and BIF endpoint/system state: PCIe configuration and link controls, downstream/endpoint control/status, BIF_BX indirect index/data windows, doorbell aperture setup, interrupt control/status, HDP flush coordination, BME/atomic error state, VM/HV mailbox state, and strap-derived configuration.

The GDC base `0x1400000` blocks map SION/GDC/SHUB-facing state: client burst targets, credit allocations, timeout/flow controls, RAS response handling, SHUB reset controls, S2A doorbell/interrupt/flush/status plumbing, A2S allocation controls, and direct SYSHUB/NIC400 controls.

The VF0-VF12 windows map per-virtual-function state for SR-IOV style operation. Each complete VF has BIF_BX state for doorbells, HDP coherency, pending transactions, mailbox exchange, and VM/HV signaling, plus RCC state for per-VF error logs, doorbell aperture enable, memory-size/config identifiers, and MSI-X vector/PBA programming.

## Dependencies

This chunk has no local `#include` directives or C-level dependencies inside the requested range. Its practical dependencies are external:

- Earlier lines in `nbif_6_3_1_offset.h` provide the file prologue, include guard, and the `nbif_bif_misc_bif_misc_regblk` block comment whose tail begins this chunk.
- Later lines in the same file complete the VF12 `SYSPFVFDEC` block and continue subsequent VF12/RCC blocks.
- Companion NBIF 6.3.1 shift/mask headers are needed to interpret bit positions, masks, access widths, and field meanings for these offsets.
- AMDGPU register access helpers consume the `reg...` and `_BASE_IDX` constants; this header only supplies generated addresses.
- Hardware register metadata is the source of truth for the `addressBlock`, base address, offset, and base-index values.
- Driver code that handles SR-IOV/PF/VF setup, PCIe/RCC control, doorbells, HDP flushes, RAS, and MSI-X programming supplies all ordering and access semantics.

## Risks And Fragility

- Boundary incompleteness: line 7391 is not an address-block boundary. The visible first macros are inside `nbif_bif_misc_bif_misc_regblk`; earlier macros and the block marker are outside this chunk.
- Boundary incompleteness at the end: VF12 `SYSPFVFDEC` is cut after `MM_DATA`. The matching `MM_DATA_BASE_IDX`, `MM_INDEX_HI`, and later VF12 RCC/MSI-X groups are outside the requested range.
- The repeated VF windows are mechanically similar but not interchangeable at the symbol level. Manual copy/paste between `VF0` through `VF12` names can silently target the wrong virtual function.
- The same offset values recur across VFs and decode windows because each VF block is a separate generated namespace. Consumers must use the correct macro name and base-index context rather than assuming global uniqueness of numeric offsets.
- `_BASE_IDX` values vary by decode path: shared NBIF/RCC/GDC blocks in this slice mostly use `5`, BIF_BX/RCC PF/VF decode uses `2`, system PF/VF MM index/data uses `0`, and MSI-X table/PBA groups use `3`. Mixing a register offset with the wrong base index would produce incorrect access behavior.
- Address-block `base address` comments are informative and are not compiled into access expressions. Recomputing addresses from comments instead of using the generated AMD register framework risks double-applying or omitting decode offsets.
- This header does not encode register permissions or side effects. Error logs may be latched or clear-on-write, HDP flush registers require ordering/polling, mailbox registers require producer/consumer protocol, and MSI-X vector/PBA registers have interrupt-delivery semantics that are not visible here.
- Generated offsets can be ASIC-revision specific. Similar names in other NBIF revisions should not be assumed to share these numeric values or base-index selectors.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `nbif_bif_misc_bif_misc_regblk`, including its first register offsets and the address-block marker at line 7331, is outside this range.
- Previous chunk: file license, include guard, and earlier NBIF address blocks are outside this range.
- Next chunk: VF12 `SYSPFVFDEC` completion and VF12 RCC `BIFPFVFDEC1`/`BIFDEC2` MSI-X offsets are outside this range.
- Companion files: bitfield shift/mask definitions, reset values, field enums, and access attributes must be resolved in matching generated NBIF 6.3.1 headers or hardware documentation.
- External driver code: call sites that use these macros for RAS handling, PCIe/RCC setup, GDC/SION controls, SR-IOV VF mailbox handling, HDP flushing, and MSI-X programming are not visible in this chunk.
- Hardware metadata: the semantic meaning of `BASE_IDX` values `0`, `2`, `3`, and `5` is assumed to be defined by the AMD register access framework and generator inputs, not by this header slice.


### chunk_b79aa7540ef8_0005 lines 10030-11287

# Chunk Research: chunk_b79aa7540ef8_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`
Line range: 10030-11287

## Scope

This chunk is the final slice of the generated NBIF 6.3.1 register-offset header. It starts mid-address-block in the virtual-function 12 system PF/VF decode region, continues through repeated VF13-VF23 BIF/RCC register groups, and ends with the file's closing `#endif` for `_nbif_6_3_1_OFFSET_HEADER`.

The content is data-only C preprocessor API: there are no functions, structs, enums, inline helpers, conditionals, or executable statements. The chunk contains 1,071 visible `#define` lines: 535 offset/value macros and 536 `*_BASE_IDX` selector macros. The one-extra base-index macro is expected because the chunk begins at `regBIF_BX_DEV0_EPF0_VF12_MM_DATA_BASE_IDX`; its matching offset macro is in the previous chunk. There are 46 visible `addressBlock` comments.

## APIs And Data Defined

The exported API is a tail section of register name macros consumed by AMDGPU NBIF code and generated register-list machinery. Each register generally appears as a pair:

- `regBIF_BX_DEV0_EPF0_VF<n>_<REGISTER>` or `regRCC_DEV0_EPF0_VF<n>_<REGISTER>` holding the register offset.
- The matching `..._BASE_IDX` macro holding the base-address segment selector.

Visible virtual-function coverage:

- VF12: continuation of `nbif_bif_bx_dev0_epf0_vf12_SYSPFVFDEC` at `MM_DATA_BASE_IDX`, `MM_INDEX_HI`, then complete RCC blocks for `RCC_ERR_LOG`, RCC doorbell/config/function identifiers, and GFX MSI-X vectors.
- VF13-VF15: complete BIF PF/VF decode, system PF/VF decode, RCC PF/VF decode, and RCC GFX MSI-X decode groups.
- VF16-VF23: complete visible BIF PF/VF decode, system PF/VF decode, RCC PF/VF decode, and RCC GFX MSI-X decode groups, with a slightly smaller BIF PF/VF register set than VF13-VF15.

Major register families:

- BIF PF/VF status and errors: `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`.
- Doorbell aperture controls: `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `..._LOW`, and `..._CNTL`.
- HDP coherency and flush controls: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`.
- VF transaction and mailbox registers: `BIF_TRANS_PENDING`, transmit and receive `MAILBOX_MSGBUF_*_DW0..DW3`, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX`.
- Indirect MMIO access registers in `SYSPFVFDEC`: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC per-VF state: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`.
- RCC MSI-X table/PBA offsets: four `GFXMSIX_VECT<n>_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}` entries plus `GFXMSIX_PBA`.

Common numeric patterns visible in this chunk:

- BIF/RCC PF/VF decode registers use base index `2`.
- System indirect registers use base index `0`.
- RCC GFX MSI-X vector and PBA registers use base index `3`.
- Repeated offsets are intentional per-VF aliases. For example, each visible VF's MSI-X vector table starts at `0x0400`, and each visible VF's mailbox transmit registers start at `0x0136`.
- VF13-VF15 include `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL` at `0x00f9` and `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL` at `0x00fa`; VF16-VF23 omit those visible macros in this generated map.

## Control Flow

There is no runtime control flow in this chunk. Its macros affect later control flow indirectly through compile-time register selection:

1. Driver code includes this offset header, usually with the matching NBIF 6.3.1 shift/mask header.
2. Register table macros or token-pasting helpers select `reg...` and `reg..._BASE_IDX` symbols for a particular NBIF register.
3. MMIO helpers combine the offset with the base segment selected by `BASE_IDX`.
4. Reads, writes, or polling loops in the driver operate on the resulting hardware address.

A wrong macro name, offset, or base index would not create local control-flow changes in the header, but it can redirect downstream MMIO to the wrong VF, decode window, MSI-X table entry, mailbox register, or HDP flush/status register.

## State And Data Effects

The chunk has no mutable software state. It defines constants used to access hardware state owned by the NBIF/RCC blocks.

The hardware state represented by the constants includes per-VF bus-master and atomic-error status, doorbell aperture configuration, host data path coherency flush control, GPU HDP flush request/done status, pending transaction status, guest/host mailbox buffers and interrupts, VF MMIO index/data windows, RCC error/configuration state, RCC doorbell enablement, per-VF IOV identifiers, and MSI-X vector/PBA storage.

The `*_BASE_IDX` macros are as important as the offsets. Offset values repeat heavily across VF instances and address blocks; the base index disambiguates which aperture/segment the consumer should use. Treating offset values alone as unique IDs would be incorrect.

## Dependencies

- This header depends on the include guard opened earlier in the same file and closed at line 11287.
- Consumers depend on exact macro spelling for generated token-pasting register lists. The `regBIF_BX_DEV0_EPF0_VF<n>_...` and `regRCC_DEV0_EPF0_VF<n>_...` prefixes are part of the public compile-time contract.
- Field-level semantics are supplied by the matching NBIF 6.3.1 `*_sh_mask.h` header, not by this offset header.
- Absolute MMIO addresses require generated base-address data and access macros elsewhere in the AMDGPU codebase. This chunk only provides offsets and base-index selectors.
- The values are generated ASIC register-map data. The authoritative source database or generator is outside this chunk.

## Risks And Invariants

- Register-map fidelity is the primary invariant. Hand-editing any numeric value can silently misprogram NBIF/RCC hardware even when the driver still compiles.
- Offset and base-index pairs must remain synchronized. A correct offset with the wrong `BASE_IDX` can target the wrong aperture.
- Repeated offsets across VF instances are expected. Duplicate-value checks must account for per-VF names and base segments.
- The chunk starts mid-pair: `regBIF_BX_DEV0_EPF0_VF12_MM_DATA_BASE_IDX` has its offset macro in the previous chunk. Chunk-local pair validation must allow this boundary condition.
- The chunk closes the whole header. Any merged report must note that there is no following chunk after line 11287, and that include-guard closure is visible here.
- VF register groups are mostly regular but not perfectly identical. In particular, VF13-VF15 expose the two HDP memory flush/invalidate-only macros that VF16-VF23 do not show in this range.
- Macro renames are high risk because consumers often build symbol names using preprocessor concatenation instead of direct textual references.

## Unresolved Cross-Chunk References

- The opening include guard, license, earlier NBIF/RCC register groups, and the beginning of VF12 are in previous chunks.
- The matching offset macro for the first visible macro, `regBIF_BX_DEV0_EPF0_VF12_MM_DATA_BASE_IDX`, is outside this requested range.
- Field masks/shifts for these registers are outside this file, in the corresponding NBIF 6.3.1 shift/mask header.
- Runtime users that program BIF, RCC, mailbox, HDP flush, doorbell, IOV, and MSI-X registers are outside this chunk.
- Absolute base addresses and the implementation of MMIO read/write/update helpers are outside this chunk.

