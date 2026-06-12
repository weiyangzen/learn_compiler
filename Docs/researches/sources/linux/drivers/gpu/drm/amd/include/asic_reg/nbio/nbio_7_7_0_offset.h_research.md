# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b25c887cc5e8_0001: lines 1-2423
- chunk_933069c496d5_0002: lines 2424-4878
- chunk_ae2bcfac1b3c_0003: lines 4879-7381
- chunk_feaab485a434_0004: lines 7382-9812
- chunk_ea76978c234d_0005: lines 9813-12233
- chunk_4e650a7aa0f5_0006: lines 12234-14651
- chunk_0c4bcec1c4b9_0007: lines 14652-17066
- chunk_0c1c1de90f33_0008: lines 17067-19487
- chunk_9af74d16e1a2_0009: lines 19488-21941
- chunk_c43ddc4dca71_0010: lines 21942-24308
- chunk_7eb82ad4edd8_0011: lines 24309-26655
- chunk_58e798d5b004_0012: lines 26656-29011
- chunk_7e90e992fae9_0013: lines 29012-29660

## Synthesized Findings

### chunk_b25c887cc5e8_0001 lines 1-2423

# Chunk Research: chunk_b25c887cc5e8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 1-2423

## Scope

This chunk begins the generated AMD NBIO 7.7.0 register-offset header. It contains the license, include guard, and the first 2,343 `#define` constants mapping symbolic register names to offsets within NBIO/PCIe configuration address blocks. The visible range is data-only: it has no C functions, structs, enums, inline helpers, or executable control flow.

The covered address blocks are:

- `nbio_iohub_nb_nbcfg_nb_cfgdec`: only `cfgNBCFG_SCRATCH_4`.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, `dev1_rc`, and a small `dev2_rc` subset: PCIe root-complex/bridge configuration-space offsets.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` through `epf6`: endpoint-function configuration-space offsets for function 0 through function 6.
- `nbio_pcie0_bifplr0_cfgdecp`, `bifplr1`, and the beginning of `bifplr2`: PCIe port/root-port configuration-space offsets.

The chunk stops inside the `cfgBIFPLR2` block after `cfgBIFPLR2_LANE_15_EQUALIZATION_CNTL_16GT`; the rest of `bifplr2` and later address blocks are outside this range.

## APIs And Constants

- The public surface is the include guard `_nbio_7_7_0_OFFSET_HEADER` plus preprocessor macros of the form `cfg... 0x...`.
- Root-complex blocks `cfgBIF_CFG_DEV0_RC_*` and `cfgBIF_CFG_DEV1_RC_*` expose conventional PCI/PCIe capability offsets: vendor/device IDs, command/status, bridge bus windows, MSI, SSID/MSI map, PCIe capability, VC, AER, secondary PCIe, ACS, data-link feature, 16GT PHY, and margining registers.
- `cfgBIF_CFG_DEV2_RC_*` is much smaller in this visible range, limited mostly to bridge aperture, slot, IRQ bridge, and SSID capability registers.
- Endpoint-function blocks `cfgBIF_CFG_DEV0_EPF0_*` and `EPF1_*` provide a broad PCI endpoint configuration map: standard header/BARs, PMI, PCIe link/device capabilities, MSI/MSI-X, vendor-specific capabilities, AER logs, BAR capability controls, power budget/DPA, secondary PCIe, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16GT PHY, lane margining, and VF resizable BAR registers.
- `EPF0` uniquely includes the GPUIOV vendor-specific capability window at offsets `0x0580` through `0x06f0`, including hypervisor/VM mailbox registers, context/FB layout, per-VF framebuffer registers for VF0 through VF30, and scheduler DW registers for UVD, VCE, GFX, and UVD1.
- `EPF2` and `EPF3` include USB/SATA-like capability offsets (`SBRN`, `FLADJ`, `DBESL_DBESLD`, `SATA_CAP_*`, `SATA_IDP_*`) plus a reduced PCIe capability set. `EPF4` through `EPF6` follow a similar reduced endpoint pattern without the visible SATA IDP registers.
- `cfgBIFPLR0_*` and `cfgBIFPLR1_*` define root-port/port-layer PCIe configuration offsets, extending beyond common PCIe/AER/VC fields into multicast, L1 PM substates, DPC, RP PIO error logging, ESM, DLF, 16GT equalization, margining, CCIX/ESM 20GT and 25GT equalization, CCIX translation, and 32GT link registers.
- `cfgBIFPLR2_*` starts with the same pattern as `BIFPLR0/1` and is visible through the 16GT lane equalization block at the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. The only ordering semantics are textual:

- Consumers include this header after selecting an NBIO 7.7.0 ASIC register namespace.
- Code that performs register access uses these symbolic offsets with separate register-access helpers/macros defined elsewhere in the AMDGPU driver.
- The addressBlock comments partition offsets into logical register spaces. Reused numeric offsets across blocks are intentional because each block has its own decode/base context.

## State

- No mutable state is declared or modified.
- The constants describe hardware-visible configuration state, not software storage. Examples include PCI command/status bits, BAR windows, MSI/MSI-X tables, link/device status, AER status/mask/severity registers, SR-IOV VF layout, GPUIOV mailbox/framebuffer allocation, and PCIe training/margining/equalization state.
- Several macro names intentionally alias the same offset because PCI capability layout depends on mode or width. Examples visible here include `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, and endpoint MSI mask/data or pending/mask pairs sharing offsets such as `0x00ac` and `0x00b0`.

## Dependencies

- This header depends only on the C preprocessor and the surrounding AMDGPU register include conventions. It includes no other headers in the visible range.
- Semantic interpretation of each offset depends on companion headers for bitfield masks/shifts, likely corresponding `*_sh_mask.h` files for NBIO 7.7.0, and on AMDGPU register access layers that know the selected instance, address block, and bus/function context.
- The register names mirror PCI/PCIe architectural capability names, so consumers also depend on PCIe configuration-space rules for register width, capability chaining, write-one-to-clear status fields, and negotiated link features.
- The repeated addressBlock names indicate generated content from an ASIC register database; preserving exact spelling is important because other generated headers and driver code may refer to these macro names directly.

## Risks And Invariants

- Offsets are address-block relative. Treating a `cfgBIF_CFG_DEV0_EPF*` offset as interchangeable with a `cfgBIFPLR*` or root-complex offset can target the wrong decode path even when the numeric offset is identical.
- Register access width is not encoded in the macro value. Many offsets are byte- or halfword-aligned (`0x0009`, `0x003d`, `0x0431`, etc.); callers must use the correct 8/16/32-bit access semantics expected by the hardware and surrounding accessors.
- Duplicate offsets inside one block are intentional aliases for alternate layouts, especially around MSI and MSI-64 capability fields. Automated duplicate-detection or de-duplication would be unsafe without PCI capability context.
- The file is generated and highly repetitive. Manual edits risk diverging from ASIC documentation, breaking macro names consumed elsewhere, or creating subtle offset mismatches across repeated EPF/BIFPLR blocks.
- The include guard starts in this chunk but closes much later in the file, outside the requested range. Any analysis limited to this chunk should not assume the full header terminates here.
- The chunk boundary splits `cfgBIFPLR2_*`; a per-file summary must merge the continuation before drawing conclusions about the full BIFPLR2 register map.

## Unresolved Cross-Chunk References

- The rest of `nbio_pcie0_bifplr2_cfgdecp` begins immediately after line 2423 and likely completes the margining/CCIX/32GT pattern shown for `BIFPLR0` and `BIFPLR1`.
- Later `BIFPLR3`, `BIFPLR4`, `pcie1`, RCC, BIF miscellaneous/reset/RAS, IOHUB, IOMMU, and duplicated block variants are not visible here.
- Bitfield mask/shift definitions, register access macros, and call sites that read/write these offsets are outside this chunk.
- The source generator or ASIC register database that produced the header is not visible, so this chunk cannot validate whether the offsets match hardware documentation.


### chunk_933069c496d5_0002 lines 2424-4878

# Chunk Research: chunk_933069c496d5_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 2424-4878

## Scope

This chunk is generated AMDGPU NBIO 7.7.0 register offset data. It contains only preprocessor constants: no functions, structs, runtime branches, or executable state transitions. The public surface is a set of `#define` macro names that map PCIe/NBIO register identifiers to numeric offsets, plus paired `_BASE_IDX` selectors for many `reg*` MMIO-register macros.

The slice contains 2,383 macro definitions: 912 `cfg*` PCI configuration-space style offsets, 1,471 `reg*` register-offset entries, and 735 `_BASE_IDX` companion macros. It starts inside the prior `cfgBIFPLR2` block and ends inside the `regBIF_CFG_DEV2_RC0` block, so both boundaries depend on adjacent chunks for complete per-block context.

## APIs and Macro Families

- Lines 2424-2513 finish the visible tail of `cfgBIFPLR2`, covering lane 6-15 16GT equalization controls, PCIe margining controls/status for lanes 0-15, CCIX capability/control/status registers, 20GT/25GT ESM lane equalization controls, CCIX transport controls, and 32GT link capability/control/status offsets.
- Lines 2516-2793 define complete `nbio_pcie0_bifplr3_cfgdecp` constants with base address `0x0`, exposed as `cfgBIFPLR3_*`. This mirrors a PCI/PCIe configuration capability layout: vendor/device IDs, command/status, bridge windows, MSI, SSID/MSI map, vendor-specific capability, virtual channels, AER, secondary PCIe, lane equalization, lane margining, CCIX, and 32GT link registers.
- Lines 2794-3071 define complete `nbio_pcie0_bifplr4_cfgdecp` constants as `cfgBIFPLR4_*`, same shape and offsets as `BIFPLR3`.
- Lines 3072-3349 define complete `nbio_pcie1_bifplr5_cfgdecp` constants as `cfgBIFPLR5_*`, again same PCIe capability map.
- Lines 3350-3363 define `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1` PF indirect MMIO index/data macros: `regBIF_BX_PF0_MM_INDEX`, `MM_DATA`, `RSMU_INDEX`, and `RSMU_DATA`, each with `_BASE_IDX 5`.
- Lines 3364-3461 define `nbio_nbif0_bif_bx_SYSDEC:1` system/PCIE indirect and scratch/CAM registers under `regBIF_BX0_*`, all using base index 5.
- Lines 3462-3549 define `nbio_nbif0_rcc_strap_BIFDEC1` strap registers under `regRCC_STRAP0_*`, including RCC/BIF straps, firmware-loaded flags, interrupt pin/line, device ID straps, subsystem IDs, and EP function strap registers.
- Lines 3550-3981 define RCC endpoint/downstream/device blocks under `regRCC_EP_DEV0_0_*`, `regRCC_DWN_DEV0_0_*`, `regRCC_DWNP_DEV0_0_*`, and `regRCC_DEV0_*`. These include PCIe scratch, reset/error controls, link/PM/LTR controls, interrupt/error status and masks, MSI-X tables/PBA offsets, and miscellaneous arbitration/doorbell or function identity registers.
- Lines 3982-4021 define `nbio_nbif0_gdc_GDCDEC` registers under `regGDC0_*`, with base address `0x1400000` and base index 5, covering NGDC SDP port control, doorbell-range and doorbell-request/ack state, multi-client isolation, ACK IDs, and program-stream control.
- Lines 4022-4395 define complete `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` register aliases under `regBIF_CFG_DEV0_RC0_*`, base address `0x10100000`, base index 5.
- Lines 4396-4769 define complete `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` register aliases under `regBIF_CFG_DEV1_RC0_*`, base address `0x10101000`, base index 5.
- Lines 4770-4878 start `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` aliases under `regBIF_CFG_DEV2_RC0_*`, base address `0x10102000`, base index 5. This chunk reaches only through `regBIF_CFG_DEV2_RC0_SLOT_STATUS2`; the rest of the block is in a later chunk.

## Control Flow

There is no runtime control flow in this chunk. Compilation behavior is simple textual substitution:

- `cfg*` constants represent byte offsets in PCI configuration capability blocks.
- `reg*` constants represent register offsets used by AMDGPU register access helpers.
- `_BASE_IDX` constants select the register aperture/base table index used by generated AMDGPU access macros.

Any actual read/write ordering, polling, masking, reset sequencing, or PCIe capability traversal lives in C users of these macros and in companion mask/header files, not in this offset-only chunk.

## State Model

The state represented here is hardware state, not C object state. Macro names identify externally visible hardware registers for:

- PCI/PCIe bridge configuration and capability state: vendor/device IDs, command/status, BAR/window registers, MSI, link/root/slot controls, AER logs, secondary PCIe capability, equalization, margining, CCIX, and 32GT link state.
- NBIF/BIF indirect MMIO and system decode state: index/data windows, scratch registers, remap and CAM programming registers.
- Strap and RCC endpoint/downstream state: device/function strap values, reset and error controls/status, link control, LTR/PM state, MSI-X table/PBA storage, interrupt handling, and miscellaneous arbitration/function identity.
- GDC state: SDP/doorbell control and request/ack fields.

Several names intentionally share the same numeric offset because they refer to separate fields within one config dword/word. Examples visible in this chunk include `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` sharing an offset in `cfgBIFPLR3/4/5`, and many `regBIF_CFG_DEV*_RC0_*` halfword/byte fields sharing a dword offset. Correct field extraction depends on companion shift/mask definitions.

## Dependencies

- The file-level include guard and copyright/header context are outside this chunk.
- Consumers depend on AMDGPU register access helpers that know how to combine `reg*` offsets with `_BASE_IDX` values. This chunk only provides the numeric constants.
- Bitfield interpretation depends on companion `*_sh_mask.h` files for masks and shifts. Offsets alone do not describe field width, access type, reset value, side effects, or write-one-to-clear behavior.
- The address block comments identify generated register namespaces and base addresses. For `reg*` blocks in this chunk, base index 5 is consistently emitted for the paired access macros.
- The `cfgBIFPLR3`, `cfgBIFPLR4`, and `cfgBIFPLR5` blocks duplicate a PCIe capability map across logical ports. Callers must select the right port/block prefix rather than assuming one prefix aliases all ports.

## Risks and Edge Cases

- Boundary risk: this chunk begins at `cfgBIFPLR2_LANE_6_EQUALIZATION_CNTL_16GT`, omitting the start of the `BIFPLR2` address block and lane 0-5 16GT definitions. Any merged report must join this with the previous chunk before describing `BIFPLR2` as complete.
- Boundary risk: this chunk ends at `regBIF_CFG_DEV2_RC0_SLOT_STATUS2` without its `_BASE_IDX` line or the rest of the `DEV2_RC0` PCIe capability map. Treat `DEV2_RC0` as partial here.
- Offset unit risk: `cfg*` values are byte offsets, while many `reg*` values are dword-style register offsets paired with a base index. Mixing these conventions in callers would target the wrong hardware address.
- Shared-offset risk: multiple macro names can resolve to the same offset when they identify subfields of the same register. Code must use masks/shifts or appropriately sized config accessors rather than assuming each macro is a unique dword.
- Generation consistency risk: the repeated `BIFPLR3/4/5` and `DEV0/DEV1/DEV2` layouts are highly regular. Manual edits or regenerated changes in one block but not its siblings would be suspicious and should be checked against upstream generated headers.
- Hardware side-effect risk: names such as error status, interrupt status, reset control, doorbell, LTR, PM, and AER log registers likely have access side effects, but this header does not encode them.

## Unresolved Cross-Chunk References

- The start of `cfgBIFPLR2` is before line 2424. Complete block identity, earlier PCIe capability offsets, and lane 0-5 16GT equalization definitions must be taken from the prior chunk.
- The remainder of `regBIF_CFG_DEV2_RC0_*` begins after line 4878, including at least the missing `_BASE_IDX` companion for `SLOT_STATUS2` and later MSI/AER/equalization/margining definitions if the block follows the `DEV0_RC0` and `DEV1_RC0` pattern.
- Companion bit masks and shifts for all offsets are outside this file or outside this chunk, so field-level semantics remain unresolved here.
- Runtime users that read or write these macros are outside this chunk; this report cannot confirm which of these generated constants are actively used by the driver versus present for generated completeness.


### chunk_ae2bcfac1b3c_0003 lines 4879-7381

# Chunk Research: chunk_ae2bcfac1b3c_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 4879-7381

## Scope

This chunk is a generated-style slice of the AMD NBIO 7.7.0 register offset header. It is C preprocessor data only: no functions, structs, enums, globals, conditionals, inline helpers, or executable statements appear in the requested range.

The range contains 2,395 `#define` lines: 1,197 register offset macros and 1,198 `_BASE_IDX` macros. The one-extra base-index count is caused by the lower chunk boundary: line 4879 is `regBIF_CFG_DEV2_RC0_SLOT_STATUS2_BASE_IDX`, while the matching `regBIF_CFG_DEV2_RC0_SLOT_STATUS2` offset is line 4878, just before this chunk. Every visible `_BASE_IDX` value is `5`.

The visible offsets span PCIe configuration-space definitions, NBIF/RCC register blocks, BIF miscellaneous/reset/RAS/SION blocks, and the beginning of the DEV0 EPF0 endpoint-function PCIe configuration map. Values visible in this chunk range from `0x0828` through `0x100bc` for non-base offset definitions, with additional lower-address reset/RAS/misc blocks interleaved according to generated address-block order.

## APIs And Data Defined

The public API surface is a large macro namespace consumed by AMDGPU/NBIO register access code:

- `reg...` macros define register offsets within an ASIC register address block.
- Matching `reg..._BASE_IDX` macros define the SOC15 register base index, uniformly `5` in this chunk.
- Macro names encode hardware block, device/function identity, PCIe role, and register purpose, for example `regBIF_CFG_DEV2_RC0_PCIE_LINK_CNTL3`, `regRCC_EP_DEV1_EP_PCIE_SCRATCH`, `regBIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`, and `regBIF_CFG_DEV0_EPF0_0_PCIE_PASID_CNTL`.

Visible PCIe config-space and capability offsets include:

- DEV2 root-complex continuation from `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` at base address `0x10102000`, starting with the base index for `SLOT_STATUS2` and continuing through MSI, SSID, MSI map, vendor-specific enhanced capability, virtual channels, device serial number, Advanced Error Reporting, secondary PCIe, equalization lanes 0-15, ACS, Data Link Feature, 16 GT/s PHY, lane margining, and Reset Time Reporting registers.
- DEV0 EPF0 endpoint-function start from `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` at base address `0x10140000`, covering standard PCI header offsets, BARs, capability pointers, vendor capability, power management, PCIe capability, MSI/MSI-X, vendor-specific and virtual-channel enhanced capabilities, device serial number, AER logs, Resizable BARs, power budgeting, DPA, secondary PCIe, lane equalization, ACS, ATS, Page Request Interface, PASID, and the start of multicast capability metadata through `PCIE_MC_ENH_CAP_LIST`.

Visible NBIF/RCC/BIF register-block offsets include:

- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` and `nbio_nbif0_bif_bx_SYSDEC` at base `0x10120000`, defining PF1 MM/index/data, PCIE index/data, indirect index/data, BME status, mailbox/interrupt/remap, clock request, BACO, strap, VF, BIOS, GFX, and NBIF strap/config offsets.
- `nbio_nbif0_rcc_strap_BIFDEC1:1` at base `0x10120000`, defining RCC BIF strap, device/port strap, EPF strap, and per-device strap families.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`, `rcc_dwn_dev0_BIFDEC1`, `rcc_dwnp_dev0_BIFDEC1`, and `rcc_dev0_BIFDEC1` at base `0x10120000`, defining endpoint scratch, hotplug/message-number, lane/equalization, DPA, downstream, error, and IOV-related offsets for DEV0_1.
- `nbio_nbif0_bif_bx_BIFDEC1` and `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, defining BIF block strap and PF/VF-visible BME or status offsets.
- `nbio_nbif0_rcc_strap_rcc_strap_internal` at base `0x10100000`, defining DEV0/DEV1/DEV2 port strap and EPF strap ranges.
- RCC port decoder groups for DEV0, DEV1, and DEV2 at bases `0x10131000`, `0x10131200`, and `0x10131400`, each with device support, endpoint scratch/DPA, downstream reserved, downstream-port error, and related offsets.
- `nbio_nbif0_bif_misc_bif_misc_regblk` at base `0x10100000`, defining miscellaneous scratch, interrupt line, outstanding VC allocation, BIFC DMA/SDP/PASID/performance/clock/power/atomic/error-log, NBIF strap/power/interrupt, SMN, self-ring, HRP/GMI credits, disconnect hysteresis, BDF control, and early-wakeup offsets.
- `nbio_nbif0_bif_rst_bif_rst_regblk` at base `0x10100000`, defining hard/software reset, VPU reset, per-PF FLR and D3hot-to-D0 reset controls for DEV0/DEV1/DEV2, reset/FLR/D3hot/power interrupt status and masks, and per-function D-state value offsets.
- `nbio_nbif0_bif_ras_bif_ras_regblk` at base `0x10100000`, defining BIFL RAS central, leaf, IOHUB interrupt, and virtual-wire status/control offsets.
- `nbio_nbif0_nbif_sion_SIONDEC` at base `0x10100000`, defining SION client 0-2 response/request pool-credit and burst-target offsets plus SION control registers.

## Control Flow

There is no runtime control flow in this chunk. The apparent ordering is generated hardware-map order:

1. Continue a DEV2 root-complex PCIe config-space block that began before this range.
2. Emit NBIF BIF/BX, RCC strap, RCC endpoint/downstream/downstream-port, miscellaneous, reset, RAS, and SION address-block groups.
3. Start the DEV0 EPF0 endpoint-function PCIe config-space block and proceed through standard PCI header and PCIe enhanced capability offsets.

Runtime sequencing is imposed by consumers that include this header and pass the macros to AMDGPU register access helpers. This file itself does not choose when registers are read, written, polled, masked, or sequenced.

## State And Data Effects

This chunk has no direct state effects. It does not access hardware, allocate memory, mutate driver objects, perform I/O, acquire locks, or define storage.

The constants indirectly describe registers that can affect NBIO/PCIe state when used by other code. Visible control/status domains include MSI/MSI-X routing, PCIe virtual channels, AER status and masks, lane equalization, 16 GT/s link training support, lane margining, reset-time reporting, dynamic power allocation, RCC hotplug/downstream-port state, PF/VF FLR and D3hot reset controls, power/D-state interrupts, BIFC DMA/PASID/SDP/SMN behavior, RAS reporting, SION credit programming, ATS/PRI/PASID, and early endpoint BAR/capability setup.

Many offsets alias intentionally because PCI/PCIe config registers pack multiple logical fields into the same dword. Examples visible here include command/status pairs, MSI data/address variants, virtual-channel control/status, lane equalization pairs, DPA substate allocation groups, ACS/ATS/PASID control and capability pairs, and DEV0 EPF0 standard PCI header fields.

## Dependencies

- This header depends on the AMD-generated ASIC register database for NBIO 7.7.0. The source metadata is outside this chunk, so silicon-level correctness cannot be proven from the header alone.
- Consumers need matching field shift/mask headers, typically `nbio_7_7_0_sh_mask.h`, to manipulate individual fields in the registers whose offsets are defined here.
- AMDGPU SOC15/NBIO helper code depends on the exact `reg...` and `reg..._BASE_IDX` token spelling. Register helper macros commonly token-paste or pair an offset macro with its base-index macro.
- The surrounding include guard and license are outside this chunk but apply file-wide.
- Hardware semantics for read-only, write-one-to-clear, sticky, reset-sensitive, and side-effect registers are not encoded in this offset header. Callers must rely on hardware documentation and driver sequencing.

## Risks And Invariants

- The central invariant is one offset macro paired with one `_BASE_IDX` macro for every complete register definition. This chunk has one boundary exception at line 4879, where the base-index macro belongs to an offset at line 4878.
- Every visible base index is `5`. Any accidental drift in a base-index macro could direct reads or writes to the wrong SOC15 address space even if the offset number is correct.
- Repeated DEV/RCC/EPF/PF/VF names are easy to transpose. A generator or manual edit that swaps DEV0/DEV1/DEV2, EPF0/EPF1, PF indices, or `RC0` versus endpoint names can compile but target the wrong PCIe function or hardware block.
- Packed-register aliases are expected, not necessarily duplicate bugs. Validation must distinguish intentional shared dword offsets from accidental duplicate names or wrong offsets.
- Reset, FLR, D3hot-to-D0, power, and interrupt mask/status offsets are sensitive because consumers can affect device availability, interrupt delivery, and recovery behavior.
- PCIe link, equalization, lane margining, AER, ATS/PRI/PASID, virtual-channel, and BAR-related offsets are high-risk integration points; incorrect constants can cause link training failures, bad diagnostics, broken virtualization/IOMMU behavior, or malformed endpoint configuration.
- This macro-only header cannot express access width, ordering requirements, clear-on-read behavior, privilege restrictions, or register volatility. Those rules must come from consumers and hardware specs.

## Unresolved Cross-Chunk References

- The `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` address-block comment and early DEV2 RC0 offsets are before this chunk. The visible range starts at the `_BASE_IDX` for `regBIF_CFG_DEV2_RC0_SLOT_STATUS2`, whose offset macro is line 4878.
- The previous chunk is needed for the complete DEV2 RC0 PCIe base capability sequence, including device/link/slot capability 2 registers that immediately precede the visible MSI block.
- The DEV0 EPF0 endpoint-function block continues after line 7381. The next visible lines define `PCIE_MC_CAP`, `PCIE_MC_CNTL`, multicast address/receive/block registers, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, lane margining, VF Resizable BAR, and Reset Time Reporting offsets.
- Matching field shift/mask definitions, register access call sites, and actual runtime programming flows are outside this chunk.
- Later chunks are needed to confirm whether every DEV0 EPF0 offset begun here has its expected `_BASE_IDX` pair through the end of the endpoint capability map.


### chunk_feaab485a434_0004 lines 7382-9812

# Chunk Research: chunk_feaab485a434_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 7382-9812

## Scope

This chunk is part of AMDGPU NBIO 7.7.0's generated offset header. It contains only C preprocessor constants and address-block comments; there are no functions, structs, enums, conditionals, storage definitions, or direct MMIO accesses.

The range starts inside the existing `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block, at the `DEV0_EPF0` PCIe multicast capability registers. It then covers complete config-space offset blocks for `DEV0_EPF1` through `DEV0_EPF7`, and ends at the first visible part of the next block, `DEV1_EPF0`, after `regBIF_CFG_DEV1_EPF0_0_CAP_PTR`.

Visible chunk content:

- 2,431 source lines.
- 2,399 `#define` lines.
- 1,200 register-offset macros and 1,199 matching `_BASE_IDX` macros.
- 16 comment lines, all address-block/base-address comments for blocks that begin inside the chunk.

## APIs And Data Defined

The public API surface is a generated macro namespace for NBIO PCI/BIF configuration-space register offsets. Each visible register normally has:

- `regBIF_CFG_...` defining a DWORD register offset.
- `regBIF_CFG_..._BASE_IDX` defining the register aperture/base index, consistently `5` throughout this chunk.

The chunk defines or continues these macro groups:

- `DEV0_EPF0`, lines 7382-7761: tail of endpoint/function 0. This begins at PCIe multicast capability/control/address/receive/block registers, then exposes LTR, ARI, SR-IOV, data link feature, 16 GT/s PHY, lane equalization, margining, VF resizable BAR, and a large GPU IOV vendor-specific region. The GPU IOV region includes SR-IOV shadow, interrupt enable/status, reset control, HVVM mailbox words, context/FB/region fields, P2P-over-XGMI enable, per-VF frame-buffer registers, and scheduler-specific words for GFX, MMHUB, IH, VCE, UVD, VCN, jpeg, video, and UVD scheduler variants.
- `DEV0_EPF1`, lines 7764-8277, base address `0x10141000`: complete endpoint/function 1 block. It includes standard PCI config header registers, vendor/PMI/MSI/MSI-X capabilities, PCIe capability and link/device controls, vendor-specific capability, AER, BAR capability/control registers, power budget, DPA, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, data link feature, 16 GT/s PHY, lane equalization, margining, and VF resizable BAR registers.
- `DEV0_EPF2` through `DEV0_EPF7`, lines 8280-9765, base addresses `0x10142000` through `0x10147000`: six complete sibling endpoint/function blocks. These are smaller than `EPF1` and share a repeated layout: standard PCI config header, vendor/PMI/MSI/MSI-X, vendor-specific enhanced capability, AER, BAR, power budget, DPA, ACS, PASID, and ARI registers.
- `DEV1_EPF0`, lines 9768-9812, base address `0x10148000`: the start of the next device/function block. The visible portion includes standard PCI config header fields through `CAP_PTR`; the `_BASE_IDX` companion for `CAP_PTR` is just outside the chunk at line 9813.

Many symbolic register names intentionally alias the same DWORD offset because they represent different fields inside the same PCI config dword. Examples visible in the range include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `REVISION_ID`/`PROG_INTERFACE`/`SUB_CLASS`/`BASE_CLASS`, `MSI_CAP_LIST`/`MSI_MSG_CNTL`, capability/control or status/control pairs, and per-lane grouped equalization or DPA allocation registers.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which mirrors PCI config-space register layout and generated address-block sequencing.

Consumer control flow lives in AMDGPU code that includes this offset header, selects a register macro, combines it with the matching `*_BASE_IDX`, and performs register reads or writes through the driver's MMIO/register-access helpers. Any semantic branching, polling, link training, SR-IOV setup, error handling, or BAR programming is outside this header.

## State And Side Effects

The header stores no state and has no side effects at preprocessing time beyond defining macro names. The constants describe hardware state locations:

- PCI config identity and command/status fields.
- BAR and ROM base-address registers.
- Power management, MSI/MSI-X, PCIe link/device, AER, ACS, ATS, PASID, ARI, SR-IOV, LTR, and multicast capability spaces.
- DEV0 EPF0/EPF1-specific high-speed link, lane equalization, margining, VF BAR resize, and GPU IOV/vendor-specific regions.

Actual state changes occur only when consumers write the corresponding registers. Because these offsets describe PCIe configuration and virtualization control surfaces, writes by consumers may affect enumeration, interrupt routing, virtual function exposure, BAR sizing, link behavior, power state, error reporting, or GPU IOV scheduling.

## Dependencies

This chunk depends on the surrounding generated header structure:

- The include guard `_nbio_7_7_0_OFFSET_HEADER` is declared near the top of the file, outside this chunk.
- Address-block comments and base addresses provide the hardware-aperture context for each macro group.
- Field shifts and masks are not defined here; users normally pair this offset header with the matching NBIO 7.7.0 shift/mask header for bit-level operations.
- Register-access helper macros in AMDGPU/NBIO code are expected to know how to interpret `BASE_IDX == 5`.

The chunk is also structurally dependent on adjacent chunks:

- Lines before 7382 contain the beginning of the `DEV0_EPF0` block, including standard header and earlier PCIe capabilities.
- Lines after 9812 continue `DEV1_EPF0`, starting with `regBIF_CFG_DEV1_EPF0_0_CAP_PTR_BASE_IDX`.

## Risks And Invariants

Important invariants visible in this chunk:

- Every visible `_BASE_IDX` value is `5`.
- Complete blocks generally advance by `0x400` in register-offset space between adjacent `DEV0_EPF*` instances: `EPF1` starts at `0x10400`, `EPF2` at `0x10800`, through `EPF7` at `0x11c00`; `DEV1_EPF0` starts at `0x12000`.
- Register names with the same offset are not duplicate mistakes by themselves; they usually identify different bitfields or PCI config subfields within one dword.
- The chunk has one expected boundary asymmetry: `regBIF_CFG_DEV1_EPF0_0_CAP_PTR` is visible at line 9812, while its `_BASE_IDX` macro is in the following chunk.

Risks for maintainers or generators:

- Manual edits can silently break token-pasting consumers because these macros are namespaced by exact generated identifiers.
- Treating same-offset symbols as duplicate definitions to remove would corrupt field-level naming for packed PCI config dwords.
- Moving a register without its `_BASE_IDX` companion can break call sites that require both offset and base index.
- Misinterpreting `reg...` offsets as byte offsets instead of the generated register-index convention can lead to incorrect MMIO/config-space access.
- The chunk exposes sensitive PCIe/SR-IOV/GPU IOV control registers; incorrect writes in consumer code could alter VF provisioning, BAR layout, interrupt delivery, or link/error reporting behavior.

## Unresolved Cross-Chunk References

- The `DEV0_EPF0` address-block header, base address, standard PCI config header, and early capability definitions are before line 7382.
- The `DEV0_EPF0` ATS/PASID definitions immediately before the chunk explain why line 7382 begins with multicast capability registers rather than a new block.
- The full `DEV1_EPF0` block continues after line 9812, including the missing `CAP_PTR_BASE_IDX` pair and the remainder of its PCI capability definitions.
- Semantic register field meanings require the matching shift/mask header and the AMDGPU NBIO register-access code that consumes these generated offsets.


### chunk_ea76978c234d_0005 lines 9813-12233

# Chunk Research: chunk_ea76978c234d_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 9813-12233

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 register-offset header. It contains C preprocessor `#define` constants for PCIe/NBIO configuration-space register offsets and their companion `*_BASE_IDX` address-segment selectors.

The range is data-only. It contains no structs, enums, functions, inline helpers, executable statements, or runtime branches. It starts with the `regBIF_CFG_DEV1_EPF0_0_CAP_PTR_BASE_IDX` macro whose offset partner is on line 9812, just before this chunk. It then covers the remainder of `DEV1_EPF0`, full repeated endpoint-function blocks for `DEV1_EPF1`, `DEV2_EPF0`, `DEV2_EPF1`, and `DEV2_EPF2`, the full `BIFPLR0_0` PCIe port/root block, and the beginning of the `BIFPLR1_0` block through `regBIFPLR1_0_PCIE_RP_PIO_PREFIX_LOG0_BASE_IDX`.

Visible address-block comments identify these generated blocks:

- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base address `0x10149000`, starting at line 10202.
- `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base address `0x10150000`, starting at line 10450.
- `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, base address `0x10151000`, starting at line 10878.
- `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp`, base address `0x10152000`, starting at line 11126.
- `nbio_pcie0_bifplr0_cfgdecp`, base address `0x11100000`, starting at line 11374.
- `nbio_pcie0_bifplr1_cfgdecp`, base address `0x11101000`, starting at line 11926.

The `DEV1_EPF0` block actually starts before this chunk at line 9768 with base address `0x10148000`; this chunk sees only its later capability and extended-capability registers.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named with the `reg` prefix, such as `regBIF_CFG_DEV1_EPF0_0_PCIE_CAP`, `regBIF_CFG_DEV2_EPF0_0_PCIE_ACS_CNTL`, `regBIFPLR0_0_LINK_STATUS_32GT`, and `regBIFPLR1_0_PCIE_DPC_STATUS`.
- Each register offset macro is paired with a `*_BASE_IDX` macro used by AMDGPU register-address helpers. In this chunk all visible base-index values are `5`, matching the NBIO/PCIe config address-space segment used by this generated file.
- The chunk contains 2,397 `#define` directives: 1,198 visible offset macros and 1,199 visible base-index macros. The one extra base-index macro is the `regBIF_CFG_DEV1_EPF0_0_CAP_PTR_BASE_IDX` line at the chunk start; its offset macro is immediately outside this range.
- By prefix, the visible definitions are 387 `DEV1_EPF0` lines, 244 `DEV1_EPF1` lines, 424 `DEV2_EPF0` lines, 244 `DEV2_EPF1` lines, 244 `DEV2_EPF2` lines, 548 `BIFPLR0_0` lines, and 306 `BIFPLR1_0` lines.
- The numeric offsets are generated register selectors, not normal C variables. Examples include `0x120xx`/`0x121xx` for the visible tail of `DEV1_EPF0`, `0x124xx` for `DEV1_EPF1`, `0x140xx`/`0x141xx` for `DEV2_EPF0`, `0x144xx` for `DEV2_EPF1`, `0x148xx` for `DEV2_EPF2`, `0x4000xx`/`0x4001xx` for `BIFPLR0_0`, and `0x4004xx` for `BIFPLR1_0`.

Major visible register families include:

- PCI conventional and endpoint-function config registers: vendor/device IDs, command/status, class/revision, BARs, ROM BAR, interrupt line/pin, capability pointers, bridge/adapter fields, and subsystem identifiers.
- PCIe capability and link control/status registers: device/link capability, control and status pairs, slot/root capability for BIFPLR root-port style blocks, link capability/control/status 2 and 3, lane error status, and lane equalization controls.
- MSI/MSI-X and interrupt-related config capabilities: MSI message address/data/mask/pending views, MSI-X table/PBA fields in endpoint blocks, and root error command/status/source fields in BIFPLR blocks.
- PCIe extended capability registers: vendor-specific, virtual channel, advanced error reporting, power budget, dynamic power allocation, secondary PCIe, ACS, PASID, ARI, L1 PM substates, DPC, RP PIO, ESM/DLF/16GT/32GT adjacent regions depending on the block.
- Lane-level high-speed controls: lane equalization for lanes 0-15, 16GT lane equalization and margining in endpoint blocks, and 32GT link capability/control/status in `BIFPLR0_0`.
- BIFPLR root-port specific blocks: slot/root controls, root AER status, DPC/RP PIO status/mask/severity/sys-error/exception/header-log/prefix-log registers, multicast capability and overlay BAR controls, and L1 PM substate controls.

## Control Flow

There is no direct runtime control flow in this chunk. The definitions affect driver behavior through compile-time macro expansion.

The normal consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h` and the matching `nbio/nbio_7_7_0_sh_mask.h`.
2. AMDGPU helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` consume generated `reg...` names.
3. The helper layer combines the register offset with the corresponding generated base segment selected by `*_BASE_IDX`.
4. C code then reads, writes, or computes offsets for NBIO/PCIe registers.

The specific macros in this chunk are mostly config-space and root-port register symbols. They may be used by generic PCIe/NBIO setup, diagnostics, register dumps, power-management support, AER/error handling, or feature-specific code that needs the config-space address of an endpoint function or root port. This chunk itself does not decide when any register is touched.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants are compile-time data that determine which hardware register a later read/write helper targets.
- Consumer-visible state includes PCIe endpoint/root-port configuration, MSI/MSI-X state, BAR windows, PCIe link capability/status, lane equalization and margining state, AER logs and masks, ACS/PASID/ARI controls, DPC/RP PIO state, power-management capability registers, and BIFPLR root-port status.
- Many macro names intentionally share one offset because a 32-bit config dword contains multiple fields or because capability header/list and capability body symbols alias the same dword. Examples include command/status pairs, device control/status pairs, link control/status pairs, MSI message-data aliases, ACS capability/control pairs, PASID capability/control pairs, and DPC status/source aliases.
- The `*_BASE_IDX` value is part of the hardware address contract. A correct offset with the wrong base index would still compile but could access the wrong address segment.

## Dependencies

- Primary in-repo consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes this header and the matching mask/shift header.
- Matching field definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`. This chunk only exposes offsets and base selectors; bit-level field meaning depends on that companion header.
- Register access depends on AMDGPU's SOC15 and PCIe-port accessor macros, including `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT`.
- Absolute address construction also depends on generated SOC15 NBIO base-address tables and macro logic outside this header. The offset file alone is not enough to resolve final MMIO addresses.
- Neighbor NBIO generated headers such as `nbio_7_0_offset.h`, `nbio_7_2_0_offset.h`, and `nbio_7_11_0_offset.h` define related ASIC register maps, but these symbols are specific to NBIO 7.7.0 and should not be substituted across ASIC versions without checking the generated map.

## Risks And Invariants

- The strongest invariant is generated-register-map fidelity. A single changed hex value can silently redirect an MMIO or PCIe config access.
- Offset/base-index pairs must remain paired. Chunk-local validation must account for the start-boundary continuation: `regBIF_CFG_DEV1_EPF0_0_CAP_PTR_BASE_IDX` belongs to `regBIF_CFG_DEV1_EPF0_0_CAP_PTR` on line 9812 outside this range.
- The range ends inside the `BIFPLR1_0` block. Later `BIFPLR1_0` registers, including remaining RP PIO prefix logs and following ESM/DLF/16GT registers, continue after line 12233.
- Duplicate offsets are intentional in many places because generated names represent fields, views, or capability subregisters within the same config dword. A duplicate-offset scan must not treat these as errors without field-level context from the mask header.
- Token-pasting consumers require exact macro names. Renaming a prefix, function number, lane number, or suffix can break compilation even if the numeric offset is unchanged.
- The repeated endpoint blocks have similar shapes but different offset ranges. Copying a definition between `DEV1_EPF1`, `DEV2_EPF0`, `DEV2_EPF1`, or `DEV2_EPF2` can compile while targeting the wrong PCI function.
- All visible base indexes are `5`; this regularity is useful, but it also means an accidental wrong value might be hard to spot in review if only nearby formatting is checked.
- Manual edits are high-risk because this file appears generated. Regeneration from the authoritative ASIC register database is safer than hand-maintaining individual constants.

## Unresolved Cross-Chunk References

- The `DEV1_EPF0` block begins before this chunk at line 9768; early conventional config registers and the `regBIF_CFG_DEV1_EPF0_0_CAP_PTR` offset are outside this range.
- The `BIFPLR1_0` block continues after line 12233 with additional RP PIO prefix logs, ESM capability/status/control, data-link feature, and 16GT link/PHY registers.
- The matching `nbio_7_7_0_sh_mask.h` field masks and shifts are outside this chunk, so field semantics and read-modify-write safety cannot be verified here.
- The generated SOC15 NBIO base-address tables and register-access macro definitions are outside this chunk, so final absolute addresses cannot be derived from this slice alone.
- Runtime call sites for most visible config-space symbols are outside the chunk. This report can identify the macro API, but not all driver paths that may consume each individual register.


### chunk_4e650a7aa0f5_0006 lines 12234-14651

# Chunk Research: chunk_4e650a7aa0f5_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 12234-14651

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 register-offset header. It contains only C preprocessor `#define` data for PCIe/NBIO register offsets and their matching `*_BASE_IDX` selectors; there are no functions, structs, enums, inline helpers, include directives, or executable statements in this range.

The range starts inside the `BIFPLR1_0` PCIe root-port-like configuration register block, then contains complete `BIFPLR2_0`, `BIFPLR3_0`, and `BIFPLR4_0` configuration-decode blocks. It then transitions into PCIe direct-port blocks for `BIFP0_0`, `BIFP1_0`, and `BIFP2_0`, and ends at the beginning of the `BIFP3_0` direct-port block after `regBIFP3_0_PCIE_ERR_CNTL_BASE_IDX`.

Visible address-block comments identify:

- `nbio_pcie0_bifplr2_cfgdecp`, base address `0x11102000`.
- `nbio_pcie0_bifplr3_cfgdecp`, base address `0x11103000`.
- `nbio_pcie0_bifplr4_cfgdecp`, base address `0x11104000`.
- `nbio_pcie0_bifp0_pciedir_p`, base address `0x11140000`.
- `nbio_pcie0_bifp1_pciedir_p`, base address `0x11141000`.
- `nbio_pcie0_bifp2_pciedir_p`, base address `0x11142000`.
- `nbio_pcie0_bifp3_pciedir_p`, base address `0x11143000`.

## APIs And Data Defined

The public API surface is the generated macro namespace consumed by AMDGPU register helpers:

- `regBIFPLR1_0_*`, continuing a block that began in the previous chunk. This visible tail covers PIO prefix logs, ESM capability/status/control registers, Data Link Feature registers, 16GT/32GT capability and link controls, per-lane 16GT equalization controls, lane margining controls/status, CCIX/ESM registers, and ESM per-lane 20GT/25GT equalization controls.
- `regBIFPLR2_0_*`, `regBIFPLR3_0_*`, and `regBIFPLR4_0_*`, each defining a full repeated PCI config-space style register map: standard vendor/device/header/bridge fields, PM/PCIe/MSI/SSID/vendor-specific/VC/device-serial/AER/secondary/ACS/multicast/DPC/ESM/DLF/16GT/margining/CCIX/ESM/32GT capability registers.
- `regBIFP0_0_*`, `regBIFP1_0_*`, and `regBIFP2_0_*`, each defining a repeated direct PCIe port register set: reserved/scratch/port control, requester ID, lane status, error control, RX controls and credits, error injection, NAK counter, link-control/training/speed/state registers, strap registers, L1 PM substates, ECC, link-control extensions, TX sequence/replay/credit/flow-control registers, and VC1 flow-control registers.
- `regBIFP3_0_*`, only the start of the direct-port block in this chunk: reserved, scratch, port control, requester ID, lane status, and error control.

Every visible offset macro has a matching `*_BASE_IDX` macro in this chunk, and all visible base-index values are `5`, matching the NBIO SOC15 base-index convention. The range contains 2,390 `#define` directives: 1,195 offset macros and 1,195 base-index macros. By visible prefix, the non-base offset macro counts are 121 for `BIFPLR1_0`, 274 each for `BIFPLR2_0` through `BIFPLR4_0`, 82 each for `BIFP0_0` through `BIFP2_0`, and 6 for the partial `BIFP3_0` start.

Many symbolic registers intentionally share one dword offset because PCI configuration fields are packed or aliased. Examples visible here include vendor/device ID pairs, command/status pairs, revision/program/subclass/base-class fields, control/status pairs, MSI or capability-list aliases, per-lane equalization groups, margining control/status pairs, and CCIX or ESM header/capability aliases. These duplicate offsets are part of the generated hardware contract, not automatically conflicts.

## Control Flow

There is no runtime control flow in the chunk. It affects execution only through macro expansion in consumer code.

The normal consuming flow is:

1. NBIO 7.7 code includes `nbio_7_7_0_offset.h` and the companion `nbio_7_7_0_sh_mask.h`.
2. Register helper macros paste a symbolic register name into a `reg...` macro and, where needed, the corresponding `reg..._BASE_IDX` macro.
3. SOC15 helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and PCIe-port access helpers combine the generated offset and base index with runtime ASIC base-address data.
4. Field helpers from the shift/mask header construct or decode bitfields for the final MMIO or PCIe-port access.

Within this file, ordering is data-structural rather than procedural: the chunk completes a previous `BIFPLR1_0` block, repeats equivalent `BIFPLR` layouts at higher offset windows, switches to direct-port `BIFP` layouts at the `0x410000` range, and stops mid-`BIFP3_0`.

## State And Data Effects

The chunk does not mutate C state by itself. Its constants are compile-time data that can direct runtime hardware accesses when used by AMDGPU code.

Hardware state reachable through these macros includes PCIe capability state, bridge/window configuration, MSI and MSI-map state, virtual-channel resources, AER status/mask/log registers, ACS/multicast/DPC state, data-link feature state, link speed/control/status for 16GT and 32GT modes, margining and lane equalization controls, CCIX/ESM state, direct PCIe port RX/TX credit and replay state, link-training state, strap-derived settings, L1 PM substate controls, BCH ECC control, and flow-control advertisement/status registers.

The `*_BASE_IDX` selector is part of the address state contract. A correct offset paired with an incorrect base index can still compile but address the wrong SOC15 segment. Conversely, consumers that hard-code direct offsets without the paired base-index convention risk diverging from generated NBIO addressing.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this offset header together with `nbio_7_7_0_sh_mask.h`. That C file uses the same generated macro family with SOC15 and PCIe-port helpers for NBIO 7.7 hardware access, even though the specific `BIFPLR*` and `BIFP*` macros in this chunk are not directly referenced by simple in-tree text search.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h` is the companion dependency for field shifts and masks. This chunk only gives register offsets and base indices.
- AMDGPU SOC15 register infrastructure provides the runtime base-address table and helper macros that interpret `reg...` offsets and `*_BASE_IDX` values.
- The visible block structure depends on earlier and later portions of the same generated header for include guards, preceding `BIFPLR1_0` definitions, subsequent `BIFP3_0` definitions, and the closing header guard.
- Neighbor generated NBIO offset headers, such as `nbio_7_2_0_offset.h`, `nbio_7_9_0_offset.h`, and `nbio_7_11_0_offset.h`, expose similar register families for other ASIC revisions, but the numeric offsets and visible block inventory must be treated as NBIO 7.7.0-specific here.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single changed offset or base index can silently redirect MMIO or PCIe config access while preserving successful compilation.
- Repeated `BIFPLR2_0`, `BIFPLR3_0`, and `BIFPLR4_0` layouts are highly regular, but their prefixes and offset windows distinguish different hardware instances. Copying a macro from the wrong instance can target a neighboring port/config block.
- Duplicate offsets must be reviewed with PCI packed-field semantics in mind. Removing or "deduplicating" aliases such as control/status, capability/header, or lane-group names would break consumers that use symbolic register identities.
- The visible `BIFP0_0` through `BIFP2_0` direct-port blocks have identical macro counts in this range, while `BIFP3_0` is truncated by the chunk boundary. Any merged per-file report must avoid interpreting the visible `BIFP3_0` subset as a complete port definition.
- These definitions are generated hardware-description data. Manual edits are risky unless backed by AMD's authoritative register source or a documented hardware erratum.
- Because the macros are untyped preprocessor constants, the compiler cannot distinguish a root-port config macro from a direct-port macro if both are passed to the same helper shape.

## Unresolved Cross-Chunk References

- Lines before 12234 contain the header license/include guard and earlier NBIO, RCC, BIF, and the beginning of the `BIFPLR1_0` block. The meaning of the chunk's first `BIFPLR1_0` definitions depends on that preceding block context.
- Lines after 14651 continue `BIFP3_0` from `regBIFP3_0_PCIE_RX_CNTL` onward and likely include later direct-port/register blocks plus the closing `#endif`.
- Field-level semantics for every offset in this chunk require `nbio_7_7_0_sh_mask.h`; shifts, masks, reset values, and bit meanings are outside this offset-only chunk.
- Runtime use sites are outside this header. NBIO 7.7 initialization, PCIe-port access, link management, RAS/error handling, and debug paths determine which of these offsets are actively touched on a given ASIC.
- The generator input that explains address-block ordering, repeated-port topology, and intentional gaps or aliases is not visible in this chunk.


### chunk_0c4bcec1c4b9_0007 lines 14652-17066

# Chunk Research: chunk_0c4bcec1c4b9_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`  
Line range: 14652-17066

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register-offset header. It contains C preprocessor constants for PCIe/NBIO register addresses and matching `_BASE_IDX` selector constants. The range starts inside the tail of `nbio_pcie0_bifp3_pciedir_p`, covers complete `nbio_pcie0_bifp4_pciedir_p`, `nbio_pcie0_pciedir`, `nbio_pcie1_bifplr0_cfgdecp`, `nbio_pcie1_bifplr1_cfgdecp`, and `nbio_pcie1_bifplr2_cfgdecp` blocks, and ends inside the beginning of `nbio_pcie1_bifplr3_cfgdecp`.

## APIs And Entry Points

- Public API surface is macro-only: no functions, structs, enums, inline helpers, or executable statements are defined in this range.
- Each hardware register is exposed as `#define reg<block>_<register_name> <offset>`.
- Almost every register macro has an adjacent `#define reg<block>_<register_name>_BASE_IDX 5`, identifying register base index `5` for callers that use AMD register access helpers.
- The chunk provides 1,196 register-name macros and 1,195 `_BASE_IDX` macros. The missing `_BASE_IDX` pairing is only because the requested line range stops at `regBIFPLR3_1_DEVICE_CNTL2`; its `_BASE_IDX` is visible immediately after the chunk.
- Address blocks visible in this range:
  - Tail of `nbio_pcie0_bifp3_pciedir_p`, base address `0x11143000`: `regBIFP3_0_PCIE_RX_CNTL` at `0x410c70` through `regBIFP3_0_PCIE_FC_CPL_VC1` at `0x410dad`.
  - `nbio_pcie0_bifp4_pciedir_p`, base address `0x11144000`: `regBIFP4_0_PCIEP_RESERVED` at `0x411000` through `regBIFP4_0_PCIE_FC_CPL_VC1` at `0x4111ad`.
  - `nbio_pcie0_pciedir`, base address `0x11180000`: `regBIF0_PCIE_RESERVED` at `0x420000` through `regBIF0_PCIE_PERF_COUNT1_TXCLK10` at `0x42022d`.
  - `nbio_pcie1_bifplr0_cfgdecp`, base address `0x11200000`: `regBIFPLR0_1_VENDOR_ID` at `0x440000` through `regBIFPLR0_1_LINK_STATUS_32GT` at `0x440143`.
  - `nbio_pcie1_bifplr1_cfgdecp`, base address `0x11201000`: `regBIFPLR1_1_VENDOR_ID` at `0x440400` through `regBIFPLR1_1_LINK_STATUS_32GT` at `0x440543`.
  - `nbio_pcie1_bifplr2_cfgdecp`, base address `0x11202000`: `regBIFPLR2_1_VENDOR_ID` at `0x440800` through `regBIFPLR2_1_LINK_STATUS_32GT` at `0x440943`.
  - Start of `nbio_pcie1_bifplr3_cfgdecp`, base address `0x11203000`: `regBIFPLR3_1_VENDOR_ID` at `0x440c00` through `regBIFPLR3_1_DEVICE_CNTL2` at `0x440c20`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time consumers include the header and use the macros as register-offset tokens. Logical organization is linear by hardware address block:

1. The initial `BIFP3_0` tail completes PCIe physical-directory macros for RX controls, link-control state/control registers, straps, L1 PM substates, TX replay/credit controls, and flow-control registers.
2. The `BIFP4_0` block repeats the same per-port PCIe physical-directory pattern for another port instance, including port control, requester ID, lane status, error injection, RX/TX credits, link training/speed/equalization controls, straps, L1 PM substates, and VC0/VC1 flow control.
3. The `BIF0` block defines a broader PCIe directory: common control/status registers, LC state/status, I2C expansion, SDP attributes, performance counters, straps, PRBS counters, software-reset controls, CPM/SMU/HP integration, RX margining, TX tracking, master controls, HIP registers, fenced SMU registers, and TXCLK7-10 performance counters.
4. The `BIFPLR0_1`, `BIFPLR1_1`, and `BIFPLR2_1` blocks each define a large PCIe configuration-decode register set for root/bridge-like capability space, starting with standard PCI config header fields and continuing through PMI, PCIe, MSI, vendor-specific, VC, serial number, power budget, AER, ACS, ATS, PASID, PRI, DPC, ESM, lane equalization, margining, CCIX, and 32GT capability/status registers.
5. The `BIFPLR3_1` block begins the same config-decode pattern but the requested range stops early at `DEVICE_CNTL2`.

## State And Data Flow

- The only state modeled here is static register metadata: symbolic macro name, numeric offset, and base index.
- All offsets in this chunk use hexadecimal constants and are consumed by other AMDGPU/NBIO code that performs register reads/writes through generated register-access macros or helper functions.
- `_BASE_IDX` values are constant `5` throughout this range, so all visible registers map to the same base-index domain.
- Register offsets progress by block:
  - `BIFP3_0` tail uses `0x410c70`-`0x410dad`.
  - `BIFP4_0` uses `0x411000`-`0x4111ad`.
  - `BIF0` uses `0x420000`-`0x42022d`.
  - `BIFPLR0_1`, `BIFPLR1_1`, `BIFPLR2_1`, and `BIFPLR3_1` use spaced windows beginning at `0x440000`, `0x440400`, `0x440800`, and `0x440c00`.
- Several macros intentionally share the same offset because they name different bitfields or semantic views within the same DWORD. Examples include PCI config header aliases such as `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, and lane-equalization groups where multiple lane fields pack into one register.

## Dependencies

- This header depends only on the C preprocessor. It introduces no include dependencies in the inspected range.
- Downstream users depend on AMDGPU register access conventions: `reg...` names provide offsets, while matching `reg..._BASE_IDX` names select the correct MMIO/register aperture base.
- Semantic interpretation of individual bitfields is not present here; consumers need companion mask/shift headers or hardware documentation to interpret fields within the offsets.
- The visible naming and address-block comments imply generated input from AMD ASIC register descriptions. Regeneration rather than hand-editing is likely the authoritative update path.

## Risks And Edge Cases

- The requested chunk cuts through two address blocks. It starts after the `nbio_pcie0_bifp3_pciedir_p` block header and ends before the `regBIFPLR3_1_DEVICE_CNTL2_BASE_IDX` line, so local analysis alone can falsely report an unpaired macro unless neighboring lines are considered.
- Shared offsets are expected for packed PCI configuration fields. A naive duplicate-address detector could flag valid aliases as collisions.
- The repeated per-port/per-lane patterns are highly mechanical. Copy-generation mistakes would be hard to detect visually because `BIFPLR0_1`, `BIFPLR1_1`, and `BIFPLR2_1` are nearly identical except for offset windows.
- Direct edits to this generated header risk divergence from matching mask/shift headers and from generated register tables elsewhere in the AMDGPU tree.
- Consumers must not infer register width or bit layout from these offset names alone. For example, multiple lane equalization and ESM lane controls are packed by lane groups at the same DWORD offsets.
- Because every visible `_BASE_IDX` is `5`, incorrect use with a helper expecting a different base domain would compile cleanly but target the wrong aperture at runtime.

## Unresolved Cross-Chunk References

- The containing `nbio_pcie0_bifp3_pciedir_p` block begins before line 14652; earlier `BIFP3_0` definitions such as reserved/scratch/port-control and early RX/TX registers are outside this chunk.
- The `nbio_pcie1_bifplr3_cfgdecp` block continues after line 17066, beginning with the missing adjacent `regBIFPLR3_1_DEVICE_CNTL2_BASE_IDX` and then `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and the rest of the same capability-space pattern seen for `BIFPLR0_1`-`BIFPLR2_1`.
- Companion mask/shift definitions for these offsets are not in this file range. Any behavioral interpretation of register fields must be resolved in related NBIO 7.7.0 mask headers or downstream AMDGPU access code.
- Final per-file conclusions about all NBIO 7.7.0 address blocks require adjacent chunks because this range is only a middle slice of a 29,660-line generated offset header.


### chunk_0c1c1de90f33_0008 lines 17067-19487

# Chunk Research: chunk_0c1c1de90f33_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 17067-19487

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register offset header region. It contains preprocessor constants only: register address macros named `reg...` and their paired `reg..._BASE_IDX` macros. There are no C functions, structs, enums, conditionals, executable statements, or local include directives in this slice.

The chunk covers 2,389 `#define` lines. Every visible `_BASE_IDX` value is `5`, so consumers route these register offsets through base-index slot 5 in the surrounding AMDGPU register access machinery.

## Address Blocks and Register Families

Visible block boundaries:

| Lines | Address block | Base address comment | Macro prefix | Coverage in this chunk |
| --- | --- | --- | --- | --- |
| 17067-17523 | Prior block continues here | Not visible in this chunk | `regBIFPLR3_1_*` | Partial tail of PCIe logical root/config decode registers |
| 17526-18075 | `nbio_pcie1_bifplr4_cfgdecp` | `0x11204000` | `regBIFPLR4_1_*` | Full visible config decode register set |
| 18078-18627 | `nbio_pcie1_bifplr5_cfgdecp` | `0x11205000` | `regBIFPLR5_0_*` | Full visible config decode register set |
| 18630-18795 | `nbio_pcie1_bifp0_pciedir_p` | `0x11240000` | `regBIFP0_1_*` | Full visible PCIe directory/port register set |
| 18798-18963 | `nbio_pcie1_bifp1_pciedir_p` | `0x11241000` | `regBIFP1_1_*` | Full visible PCIe directory/port register set |
| 18966-19131 | `nbio_pcie1_bifp2_pciedir_p` | `0x11242000` | `regBIFP2_1_*` | Full visible PCIe directory/port register set |
| 19134-19299 | `nbio_pcie1_bifp3_pciedir_p` | `0x11243000` | `regBIFP3_1_*` | Full visible PCIe directory/port register set |
| 19302-19467 | `nbio_pcie1_bifp4_pciedir_p` | `0x11244000` | `regBIFP4_1_*` | Full visible PCIe directory/port register set |
| 19470-19487 | `nbio_pcie1_bifp5_pciedir_p` | `0x11245000` | `regBIFP5_*` | Partial beginning of PCIe directory/port register set |

## API Surface

The public API exposed by this chunk is the macro namespace:

- `regBIFPLR3_1_*`, `regBIFPLR4_1_*`, and `regBIFPLR5_0_*` define PCI/PCIe configuration-space style register offsets for bridge/root-port capability areas.
- `regBIFP0_1_*` through `regBIFP4_1_*` define repeated PCIe port-directory registers for five complete port instances.
- `regBIFP5_*` begins a sixth PCIe port-directory instance but only reaches `PCIE_RX_CNTL` inside this chunk.
- Each register macro has a matching `_BASE_IDX` macro, normally used by AMDGPU register helper macros to select the correct MMIO base segment.

The config decode blocks include conventional PCI/PCIe register names such as `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, bridge window registers, PM capability registers, PCIe capability registers, MSI registers, SSID/MSI-map registers, vendor-specific capabilities, VC resources, device serial number, AER registers, secondary PCIe capability registers, ACS, multicast, L1 PM substates, lane equalization, lane margining, CCIX, and 32GT link capability/control/status registers.

The PCIe directory/port blocks include port scratch/control registers, requester ID, lane status, error control, RX control and credits, physical/transaction error injection, NAK counters, link-control state and training registers, width/speed/equalization controls, L1 PM substate controls, clock-gating override, save/restore registers, TX sequence/replay/credit registers, and flow-control registers for VC0 and VC1.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order:

1. The tail of `BIFPLR3_1` config decode macros completes a prior block.
2. `BIFPLR4_1` and `BIFPLR5_0` repeat a large config decode layout at successive register ranges.
3. `BIFP0_1` through `BIFP4_1` repeat the same PCIe port-directory layout at `0x1000`-spaced base-address comments.
4. `BIFP5` starts the next port-directory layout and continues outside the requested range.

Consumers determine behavior entirely by which macro names they select and how their register accessors interpret the offset plus `_BASE_IDX`.

## State and Data Semantics

This header does not allocate or mutate state. It encodes hardware state locations:

- The config decode macros map PCI/PCIe configuration and extended capability state for NBIO PCIe logical root ports.
- Several macros intentionally share the same numeric offset because different fields live in the same DWORD. Examples visible in this pattern include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, `SLOT_CNTL`/`SLOT_STATUS`, and similar capability/control/status pairs.
- Lane-related macros are densely repeated for lanes 0-15. Some equalization-control pairs share offsets because multiple lane fields are packed into the same register.
- Port-directory blocks are repeated with consistent relative offsets, suggesting per-port hardware instances with identical register layouts.

## Dependencies

Visible dependencies are macro-level and naming-contract based:

- AMDGPU/NBIO code must include this header to resolve the `regBIFPLR*` and `regBIFP*` offset names.
- Register access helpers elsewhere must combine these offsets with `_BASE_IDX == 5`.
- Bitfield interpretation is not present here; consumers need the matching mask/shift definitions from related generated headers to read or write fields safely.
- The generated naming scheme is part of the dependency contract. A typo or prefix mismatch would be a compile-time API break for call sites using these exact macro names.

## Risks

- Chunk-boundary incompleteness: line 17067 starts with `regBIFPLR3_1_DEVICE_CNTL2_BASE_IDX` without the paired `regBIFPLR3_1_DEVICE_CNTL2` value line in this chunk, and line 19487 ends inside the `BIFP5` block. Any per-block completeness analysis must merge adjacent chunks.
- Register aliasing is intentional but risky for manual edits. Multiple symbolic names can map to the same offset when fields share a DWORD; deduplicating by numeric value would lose semantic names.
- The `BIFPLR5` config block uses prefix `regBIFPLR5_0_*`, while adjacent config blocks use `regBIFPLR3_1_*` and `regBIFPLR4_1_*`. The `BIFP5` port block also drops the `_1` instance component (`regBIFP5_*` rather than `regBIFP5_1_*`). Consumers must follow the generated names exactly.
- All visible base indices are `5`. If copied into code targeting a different NBIO base index, accesses could silently target the wrong register aperture.
- Because this is a generated offset header, hand-editing individual addresses risks divergence from the authoritative ASIC register database.

## Unresolved Cross-Chunk References

- The beginning of the `BIFPLR3_1` address block, including its address-block comment and early config registers, is before line 17067.
- The value macro paired with the first visible line, `regBIFPLR3_1_DEVICE_CNTL2`, appears immediately before this chunk.
- The rest of `nbio_pcie1_bifp5_pciedir_p` continues after line 19487 and is needed to compare `BIFP5` against the complete `BIFP0_1` through `BIFP4_1` layouts.
- Include guards, file-level generation metadata, and any adjacent address blocks are outside this slice.


### chunk_9af74d16e1a2_0009 lines 19488-21941

# Chunk Research: chunk_9af74d16e1a2_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 19488-21941

## Scope

This chunk is a generated AMD NBIO 7.7.0 register offset header segment. It contains only preprocessor constants, not executable C code. The public API exposed by the chunk is the set of `reg...` register offset macros and matching `reg..._BASE_IDX` macros used by AMDGPU register access helpers such as `SOC15_REG_OFFSET(...)`, `RREG32_*`, and `WREG32_*`.

The requested range starts in the middle of `nbio_pcie1_bifp5_pciedir_p` and ends in the middle of `nbio_pcie0_bifplr0_cfgdecp`, so both boundaries depend on neighboring chunks for complete address-block coverage.

## Register Blocks And APIs

- Lines 19488-19659 continue `nbio_pcie1_bifp5_pciedir_p` at base address `0x11245000`. This tail exposes `regBIFP5_*` PCIe port macros for RX sequencing and credit allocation, error injection, NAK/LTR capture, private AER controls, link-control state and training controls, L1 PM substates, strap registers, save/restore registers, TX replay/credit/flow-control state, and TXCLK performance counters. All visible macros in this subrange use base index `5`.
- Lines 19662-19991 define the full `nbio_pcie1_pciedir` block at base address `0x11280000`. The `regBIF1_*` API covers a PCIe directory/port instance: scratch and counters, generic PCIe control, TX requester/skid/power controls, lane status, error control, RX controls and credits, AER private controls, LC training/speed/state/coefficients, strap and L1 PM substate registers, TX sequence/replay/credit/flow-control registers, master-control registers, and TXCLK performance counters. These constants also use base index `5`.
- Lines 19994-20003 expose two small IOHUB/NB config helpers: `regNB_NBCFG0_NBCFG_SCRATCH_4` from `nbio_iohub_nb_nbcfg_nb_cfgdec` at `0x13b00000`, and `regFASTREG_APERTURE` from `nbio_iohub_nb_fastreg_fastreg_cfgdec` at `0x13b07000`.
- Lines 20006-20515 define `nbio_iohub_nb_misc_misc_cfgdec` at base address `0x13b10000`. This is a broad NB miscellaneous register API including NB control/revision, bus and MMIO/DRAM window programming, bridge remap entries, software interrupt controls, CAM target/data registers, DMA dropped-log registers, PCIe VDM controls, stall controls, indirect/trap request/response registers, NBIF/PCIE link and power controls, clock/power-gating controls, reset and doorbell-related controls, trap comparators, ATOMIC and SMN routing controls, performance-counter controls, and MCA interrupt control.
- Lines 20518-20803 define `nbio_iohub_nb_rascfg_ras_cfgdec` at base address `0x13b20000`. The `regPARITY_*`, `regRAS_*`, and `*_ACTION_CONTROL` macros expose RAS configuration and error handling state: parity severity controls, global RAS status, uncorrected/corrected/UCP status and counters, scratch registers, per-event action routing for parity and PCIe/NBIF port errors, fatal/nonfatal/corrected interrupt counters, poison/PER sink controls, PCC controls, and APML trigger registers.
- Lines 20806-20813 include an empty block marker for `nbio_iohub_nb_intSBdevindcfg0_devind_cfgdecp` and a single `regFEATURES_ENABLE` macro under `nbio_iohub_nb_ioapiccfg_ioapic_cfgdec` at `0x14300000`.
- Lines 20816-20893 define `nbio_iohub_iommu_l2a_l2acfg` at base address `0x15700000`, with IOMMU L2A performance counter, counter high, counter select, clock-gating, debug, ATC VMID, bank-select, and ECO control macros.
- Lines 20896-20897 mark `nbio_iohub_iommu_l2ashdw_l2ashdw`, but no register macros appear in this range for that block.
- Lines 20900-21595 define multiple NBIF0/BIF/RCC/GDC decode regions mapped at `0xd0000000` or derived PF/VF windows. They expose indirect MM index/data registers, BIOS/SBIOS scratch space, interrupt controls, GFX MMIO CAM remapping, RCC strap registers, endpoint/downstream PCIe controls, DPA and PME controls, RCC configuration/IOV/peer/bus-number registers, BIF strap/status/flush/mailbox registers, GDC doorbell range and power controls, and GFX MSI-X vector/PBA registers.
- Lines 21598-21699 define `nbio_iohub_nb_nbcfg_nb_cfgdec` at high base address `0xfffe00000000`. The `regNB_NBCFG1_*` macros model NB PCI config-space fields, SMN index/data windows, scratch registers, DRAM slot window registers, index/data mutexes, performance counter control, and word aliases for vendor/device/revision fields.
- Lines 21702-21941 begin `nbio_pcie0_bifplr0_cfgdecp` at high base address `0xfffe00009000`. The visible `regBIFPLR0_2_*` macros cover PCI/PCIe root-port config fields: vendor/device IDs, command/status, class/header fields, bridge bus and memory windows, PM capability, PCIe capability, device/link/slot/root controls and statuses, MSI capability fields, SSID/MSI-map/vendor-specific/VC/device-serial/AER enhanced capabilities, secondary PCIe lane equalization and lane error status, ACS capability/control, and the first MC enhanced capability list macro.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is pure C preprocessor substitution: consumers include the header, reference a macro by symbolic name, and the compiler substitutes the numeric register offset and base-index constants.

Operational control flow exists in downstream AMDGPU code that combines these constants with register-access helpers. The chunk itself does not validate access order, locking, indirect-index sequencing, read/write side effects, or hardware state transitions.

## State Model

The state represented here is hardware register state, not C storage. Each non-`_BASE_IDX` macro names a register offset or config-space dword, and each `_BASE_IDX` macro selects the SOC15 register base instance, consistently `5` throughout this line range.

Several macros intentionally share the same numeric address because they name different bitfields or views within the same PCI config dword. Visible examples include `regNB_NBCFG1_NB_VENDOR_ID` and `regNB_NBCFG1_NB_DEVICE_ID` at `0x3fff7bfc0000`, `regBIFPLR0_2_COMMAND` and `regBIFPLR0_2_STATUS` at `0x3fff7bfc2401`, and paired PCIe control/status fields such as `regBIFPLR0_2_LINK_CNTL` and `regBIFPLR0_2_LINK_STATUS` at `0x3fff7bfc241a`. Bit interpretation depends on the matching shift/mask header.

The chunk also exposes index/data register pairs (`*_INDEX`, `*_DATA`, `*_INDEX_HI`) and mutex/index-data registers. Those imply indirect register access state and possible serialization requirements, but the locking and sequencing policy is outside this file.

## Dependencies

- Companion bitfield definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`. This offset header gives addresses only; it does not provide shifts, masks, or field semantics.
- AMDGPU implementation files use these symbols through SOC15 register access macros. For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` references `regBIF_BX0_PCIE_INDEX2` and `regBIF_BX0_PCIE_DATA2` from the same generated header family for indirect PCIe access. Similar NBIO versions also use `regBIF1_*` port constants for PCIe power and master controls.
- The macros depend on the generated address-block comments and base indices staying aligned with the ASIC register database. They are not self-describing enough to detect a wrong block base or wrong base index at compile time.
- Consumers must know which ASIC generation, NBIO instance, PCIe port, PF/VF decode window, and access path they are targeting. Many names differ only by instance prefix, such as `BIFP5`, `BIF1`, `BIF_BX2`, `BIF_BX_PF2`, `RCC_DEV0_2`, `RCC_DEV0_3`, `NB_NBCFG0`, and `NB_NBCFG1`.

## Risks

- The chunk begins and ends mid-block. A merged per-file view must join this report with adjacent chunks to avoid treating partial `BIFP5` and `BIFPLR0_2` coverage as complete.
- Duplicate numeric offsets are normal for packed PCI config dwords, but automated analysis that assumes one macro per address would report false collisions or lose aliases.
- All visible macros use `_BASE_IDX 5`, while earlier same-family access windows elsewhere in the file may use different base indices. A consumer using the wrong macro family could compile successfully while accessing the wrong hardware aperture.
- High-width constants such as `0x3fff7bfc2400` exceed 32-bit ranges. Tools that parse these macros into 32-bit integers may truncate addresses.
- Indirect access register pairs and mutex registers expose stateful access mechanisms, but the header cannot enforce serialization. Misordered writes to index/data registers or missing mutex handling could race with other users.
- Some block comments appear without macros in this line range, such as `nbio_iohub_nb_intSBdevindcfg0_devind_cfgdecp` and `nbio_iohub_iommu_l2ashdw_l2ashdw`. They are address-block metadata rather than usable APIs in this chunk.
- Hardware side effects are not visible from the offset names alone. Registers named for reset, error injection, trap programming, flush/invalidate request, mailbox, MSI-X vectors, and RAS action control are likely sensitive and require field-level documentation from the matching mask header and driver call sites.

## Unresolved Cross-Chunk References

- The `nbio_pcie1_bifp5_pciedir_p` block starts before line 19488. Earlier definitions for `regBIFP5_PCIEP_RESERVED`, scratch, port control, TX requester ID, lane status, error control, and initial RX control are outside this chunk.
- The `nbio_pcie0_bifplr0_cfgdecp` block continues after line 21941. The visible section stops at `regBIFPLR0_2_PCIE_MC_ENH_CAP_LIST_BASE_IDX`, so remaining MC/L1 PM and later capability/config macros must be covered by the next chunk.
- Field-level meaning for every register in this chunk depends on `nbio_7_7_0_sh_mask.h`, which is a separate source file and not part of this requested line range.
- Runtime behavior depends on AMDGPU call sites and SOC15 access helper definitions outside this header, especially for indirect index/data pairs, RAS handling, PCIe link programming, MSI-X setup, doorbell routing, and mailbox/IOV controls.


### chunk_c43ddc4dca71_0010 lines 21942-24308

# Chunk Research: chunk_c43ddc4dca71_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 21942-24308

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register offset header. It contains C preprocessor constants only: register-address macros and matching `_BASE_IDX` macros. There are no functions, structs, inline helpers, branches, loops, or runtime side effects in this line range.

The visible public API pattern is:

- `reg<REGISTER_NAME>`: register offset/address token consumed by AMDGPU register access macros.
- `reg<REGISTER_NAME>_BASE_IDX`: address-space/base-index selector for the same register. Every visible `_BASE_IDX` in this chunk is `5`.

Several names intentionally alias the same dword address because they represent different fields or PCI configuration subregisters within the same 32-bit config-space register, for example `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, and `DPC_CAP_LIST`/`DPC_CNTL`.

## Address Blocks and APIs

### Tail of `nbio_pcie0_bifplr0_cfgdecp`, lines 21942-22045

The chunk begins in the middle of the `BIFPLR0_2` PCIe root-port configuration block. Earlier standard config and capability macros for this port are outside the line range. The visible tail covers:

- PCIe multicast capability/control and address/receive/block/overlay BAR registers: `PCIE_MC_*`.
- L1 PM substate capability and control registers: `PCIE_L1_PM_SUB_*`.
- Downstream Port Containment registers: `PCIE_DPC_*`.
- Root Port PIO status, masks, severity, sys-error, exception, header log, and prefix log registers: `PCIE_RP_PIO_*`.
- ESM capability/header/status/control/capability registers: `PCIE_ESM_*`.
- High-speed link capability/control/status registers for 16 GT/s and 32 GT/s: `LINK_*_16GT`, `LINK_*_32GT`.

### `nbio_pcie0_bifplr1_cfgdecp` through `nbio_pcie0_bifplr4_cfgdecp`, lines 22048-23429

Four complete, repeated PCIe0 BIFPLR bridge/root-port config blocks are visible:

- `BIFPLR1_2`, base address `0xfffe0000a000`.
- `BIFPLR2_2`, base address `0xfffe0000b000`.
- `BIFPLR3_2`, base address `0xfffe0000c000`.
- `BIFPLR4_2`, base address `0xfffe0000d000`.

Each block exposes the same family of PCI/PCIe configuration offsets:

- Standard PCI bridge header registers: identity/class fields, `COMMAND`, `STATUS`, cache/latency/header/BIST, bus-number and window registers, interrupt line/pin, and bridge control.
- Power-management, PCIe, MSI, SSID, MSI-map, vendor-specific, and virtual-channel capability registers.
- PCIe device/link/slot/root capability, control, and status registers, including v2 device/link/slot registers.
- AER-related registers: uncorrectable/correctable status and masks, severity, advanced error control, header/TLP prefix logs, root error command/status, and error source ID.
- Device serial number, secondary enhanced capability, lane error status, link control 3, per-lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substate, DPC, Root Port PIO, ESM, and 16/32 GT/s link registers.

The addresses advance by the same offset pattern for each BIFPLR instance, while the macro prefix changes from `regBIFPLR1_2_` through `regBIFPLR4_2_`.

### Compact `nbio_pcie1_bifplr0_cfgdecp` through `nbio_pcie1_bifplr4_cfgdecp`, lines 23432-23609

Five smaller PCIe1 BIFPLR blocks are visible:

- `BIFPLR0_3`, base address `0xfffe00011000`.
- `BIFPLR1_3`, base address `0xfffe00012000`.
- `BIFPLR2_3`, base address `0xfffe00013000`.
- `BIFPLR3_3`, base address `0xfffe00014000`.
- `BIFPLR4_3`, base address `0xfffe00015000`.

Unlike the PCIe0 BIFPLR blocks above, these compact blocks expose only a subset of bridge/window and slot/SSID macros:

- `SUB_BUS_NUMBER_LATENCY`.
- `IO_BASE_LIMIT`, `IO_BASE_LIMIT_HI`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, `PREF_BASE_UPPER`, and `PREF_LIMIT_UPPER`.
- `SECONDARY_STATUS`.
- `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, and their v2 forms.
- `SSID_CAP_LIST` and `SSID_CAP`.

### `nbio_pcie1_bifplr5_cfgdecp`, lines 23612-24161

The `BIFPLR5_1` block at base address `0xfffe00016000` is a larger PCIe1 root-port/config block. It includes the standard PCI/PCIe bridge, MSI, SSID, vendor-specific, virtual-channel, AER, device serial, secondary capability, lane error, link control 3, per-lane equalization, ACS, multicast, L1 PM substate, DPC, Root Port PIO, ESM, and 16/32 GT/s families seen in the PCIe0 BIFPLR blocks.

It also adds newer or wider link-feature macros not present in every earlier visible block:

- Data Link Feature capability/status: `PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, and `DATA_LINK_FEATURE_STATUS`.
- CCIX capability and ESM/transaction registers: `PCIE_CCIX_*` and `PCIE_CCIX_TRANS_*`.
- PCIe margining and PHY 16 GT/s capability registers: `PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_*`, `LANE_*_MARGINING_*`, `PCIE_PHY_16GT_ENH_CAP_LIST`, `LANE_*_EQUALIZATION_CNTL_16GT`, and parity mismatch status registers.
- ESM lane equalization controls for 20 GT/s and 25 GT/s across lanes 0-15.

### Start of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, lines 24164-24308

The chunk ends in the opening portion of the `BIF_CFG_DEV0_RC1` root-complex config block at base address `0xfffe00041000`. Visible macros cover:

- Standard PCI identity, command/status, revision/class, cache/latency/header/BIST, BARs, bus and window registers, ROM base, interrupt, and bridge-control registers.
- PM, PCIe, device/link/slot/root capability/control/status registers, including v2 forms.
- MSI address/data registers, SSID, MSI-map, vendor-specific, and the beginning of virtual-channel capability registers.

The last visible line defines `regBIF_CFG_DEV0_RC1_PCIE_PORT_VC_CAP_REG1`; its `_BASE_IDX` pair and following virtual-channel resource registers continue after this chunk.

## Control Flow and State

There is no software control flow in this chunk. Inclusion is passive: C translation units include the header and then use the macros in external register access paths.

The represented state is hardware PCIe/NBIO configuration state, including:

- PCI bridge enumeration state: bus numbers, memory and I/O windows, bridge control, interrupt routing, BAR/ROM fields.
- PCIe capability state: device/link/slot/root capabilities, controls, statuses, lane equalization, link speeds, and link feature registers.
- Error and recovery state: AER status/mask/severity/log registers, DPC registers, Root Port PIO diagnostics, parity mismatch status, and ESM status/control.
- Isolation/routing capability state: ACS, multicast, virtual channel, vendor-specific, SSID, MSI/MSI-map, CCIX, and margining/PHY capability registers.

Because this is an offset header, read/write semantics are not encoded here. Call sites must know from hardware documentation and AMDGPU sequencing whether a register is read-only, write-one-to-clear, sticky, destructive on read, or requires special link/power-state ordering.

## Dependencies

- The header depends on the C preprocessor and the outer include guard, copyright, and generated-file context defined outside this chunk.
- It is paired with related NBIO 7.7.0 headers, especially mask/shift headers, when callers need field extraction or packing rather than only register addresses.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h`; runtime access is mediated by AMDGPU register helpers and NBIO/IP-version logic outside this chunk.
- The comments name generated address blocks and base addresses. Those comments are the only visible binding between macro groups and hardware blocks in this range.
- The repeated register layouts depend on PCI/PCIe configuration-space conventions, but this header does not include PCI definitions or validate capability-chain ordering.

## Risks

- This is generated hardware contract data. Manual edits can compile cleanly while breaking MMIO/config-space access to NBIO registers.
- The macro values are large address tokens such as `0x3fff7bfc2800`; consumers must use the existing AMDGPU register access macros and types rather than truncating to small integer widths.
- Multiple symbolic registers share the same address by design. Deduplication tools or naive parsers could incorrectly collapse semantic aliases and lose field-level meaning.
- The `_BASE_IDX` value is uniformly `5` in this chunk. Copying these macros into a different base-index context without the generated access model would address the wrong register aperture.
- Compact PCIe1 BIFPLR0-4 blocks expose only a subset of the broader root-port capability set. Code that assumes all BIFPLR instances have identical macro coverage may fail to compile or select the wrong instance.
- Error, DPC, PIO, ESM, CCIX, margining, and PHY/link-training registers are hardware-sensitive. Writes may affect link stability, error reporting, containment, or recovery behavior and require sequencing not described by this header.

## Unresolved Cross-Chunk References

- The beginning of the `BIFPLR0_2` block is before line 21942; this chunk starts at `regBIFPLR0_2_PCIE_MC_CAP`, so earlier standard config, AER, lane, and ACS macros for the same port are outside this report.
- The `BIF_CFG_DEV0_RC1` block continues after line 24308. At minimum, `regBIF_CFG_DEV0_RC1_PCIE_PORT_VC_CAP_REG1_BASE_IDX` and subsequent virtual-channel/resource/AER capabilities are outside this chunk.
- The file-level include guard, generated provenance, and earlier/later NBIO address blocks are outside this range.
- Field masks and shifts for these offsets live in corresponding generated mask headers or other chunks, not here.
- Runtime consumers and access sequencing are in AMDGPU/NBIO source files outside this generated offset chunk.


### chunk_7eb82ad4edd8_0011 lines 24309-26655

# Chunk Research: chunk_7eb82ad4edd8_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 24309-26655

## Scope

This chunk is a generated-style C preprocessor register-offset slice for AMD NBIO 7.7.0 BIF/PCIe configuration space. It contains only `#define` constants and address-block comments: no functions, structs, enums, runtime statements, or include-guard boundaries are visible in this range.

The range defines 1,163 register-offset macros, each normally paired with a `<macro>_BASE_IDX` macro set to `5`. The constants use the `regBIF_CFG_...` naming convention and expose PCI/PCIe configuration register offsets for root-complex and endpoint-function address blocks.

## APIs And Data Defined

The chunk starts in the middle of the `DEV0_RC1` root-complex block and then defines several complete or partial address blocks:

- Lines 24309-24534: continuation of `DEV0_RC1`, covering PCIe virtual channel registers, device serial number, AER status/masks/logging, secondary PCIe capability registers, lane equalization, ACS, data link feature, 16 GT/s PHY capability/control/status, and per-lane margining control/status through lane 15.
- Lines 24538-24908: complete `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` block, base address `0xfffe00042000`, with `regBIF_CFG_DEV1_RC1_*` macros from `VENDOR_ID` at `0x3fff7bfd0800` through lane 15 margining status at `0x3fff7bfd0925`.
- Lines 24912-25282: complete `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` block, base address `0xfffe00043000`, with `regBIF_CFG_DEV2_RC1_*` macros from `VENDOR_ID` at `0x3fff7bfd0c00` through lane 15 margining status at `0x3fff7bfd0d25`.
- Lines 25286-25982: complete `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block, base address `0xfffe12100000`, with `regBIF_CFG_DEV0_EPF0_1_*` endpoint-function macros from standard PCI config space through extended PCIe, ATS/PASID/PRI, SR-IOV, resizable BAR, TPH, and GPU IOV/vendor-specific scheduling/framebuffer registers.
- Lines 25986-26498: complete `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` block, base address `0xfffe12101000`, with `regBIF_CFG_DEV0_EPF1_1_*` endpoint-function macros from standard PCI config space through PCIe AER, BAR, latency tolerance reporting, L1 PM substates, PASID, and VF resizable BAR registers.
- Lines 26502-26655: beginning of `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` block, base address `0xfffe12102000`, with `regBIF_CFG_DEV0_EPF2_1_*` macros from standard PCI config space through MSI/MSI-X, SATA capability/IDP, vendor-specific PCIe capability, and the first AER uncorrectable error severity register.

The root-complex blocks expose bridge-oriented PCI configuration registers such as bus numbering, I/O and memory windows, slot/root capabilities, power management, MSI, vendor-specific capability, PCIe virtual channels, AER root error reporting, lane equalization, ACS, data link feature, 16 GT/s link state, and margining. The endpoint-function blocks expose endpoint-oriented BARs, MSI/MSI-X, PCIe capabilities, AER endpoint logs, SR-IOV/VF resources, PASID/PRI/ATS features, and vendor/GPU IOV state.

## Control Flow

There is no local runtime control flow. These macros participate in control flow only when included by NBIO driver code that chooses a register and calls AMDGPU register access helpers.

Typical consuming flow is:

1. NBIO implementation code includes `nbio_7_7_0_offset.h` for register offsets and `nbio_7_7_0_sh_mask.h` for field masks/shifts.
2. Driver code selects a `regBIF_CFG_*` address macro and its matching `_BASE_IDX` macro.
3. Register helper code uses the base index plus offset to read, write, or modify PCIe/NBIO hardware state.

Because this chunk is address data only, no branches, loops, locking, allocation, or error paths are defined here.

## State And Data Effects

The file itself has no mutable C state and performs no reads or writes. Its constants describe externally mutable hardware state in NBIO PCIe/BIF configuration space:

- `DEV*_RC1` registers represent root-complex/bridge configuration, link capabilities, slot/root status, AER root reporting, virtual channels, lane equalization, ACS, 16 GT/s link controls, and lane margining.
- `DEV0_EPF*_1` registers represent endpoint function configuration including identity/class registers, command/status, BARs, capabilities, MSI/MSI-X, AER, resizable BARs, SR-IOV/VF resources, PASID/PRI/ATS, LTR/L1 PM substates, TPH, SATA capability fields, and vendor-specific GPU IOV windows.
- Multiple logical register names intentionally share the same 32-bit offset where PCI config-space fields occupy different bit ranges in one dword, such as `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, MSI data variants, control/status pairs, lane equalization pairs, and margining control/status pairs.

The dominant invariant is exact numeric fidelity. A wrong offset or base index would compile cleanly but direct consumers to the wrong hardware dword.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h` and the matching `nbio/nbio_7_7_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h` supplies bitfield masks and shifts for the register offsets named here.
- AMDGPU register access helpers outside this header interpret the `_BASE_IDX` value and offset constants when accessing NBIO MMIO/register spaces.
- Similar generated offset headers exist for other NBIO versions, but the `nbio_7_7_0` values are ASIC-specific and should not be inferred from other generations.

## Risks And Invariants

- Macro names are part of the C API. Token-pasting or generated register tables may rely on the exact `regBIF_CFG_DEV...` spelling and `_BASE_IDX` suffix.
- Every visible `_BASE_IDX` macro in this chunk is `5`; a different value would likely target a different register aperture.
- Shared offsets are expected for sub-dword PCI config fields. Duplicate numeric values are not automatically errors, but consumers must pair these offsets with the matching mask definitions from `nbio_7_7_0_sh_mask.h`.
- Repeated lane blocks must remain aligned. Equalization and margining macros for lanes 0-15 share packed dwords in predictable groups, so an off-by-one lane suffix can silently affect the wrong physical lane.
- The root-complex `DEV1_RC1` and `DEV2_RC1` blocks are structurally parallel with different offset ranges. Copy/paste drift between them would be hard to catch at compile time.
- Endpoint-function blocks differ in capability coverage. `EPF0` includes a much larger GPU IOV/vendor-specific surface than `EPF1`, and this chunk only includes the beginning of `EPF2`; code must not assume all endpoint functions have identical macro sets within this slice.
- This file appears generated from an ASIC register database. Manual edits risk desynchronizing offsets from hardware documentation and from the matching mask header.

## Unresolved Cross-Chunk References

- Lines before 24309 contain the beginning of the `DEV0_RC1` block, including standard PCI/PCIe config registers, MSI setup, SSID, MSI map, and the first virtual-channel capability macro whose `_BASE_IDX` appears at line 24309.
- Lines after 26655 continue the `DEV0_EPF2_1` block beyond AER uncorrectable error severity into the rest of AER logging and later endpoint capabilities.
- The header include guard, file-level generation context, earlier address blocks, later address blocks, and closing `#endif` are outside this chunk.
- Bitfield meanings for all visible register names are unresolved here and must be read from `nbio_7_7_0_sh_mask.h` or hardware documentation.
- Runtime access paths are outside this header. This chunk shows the exported macro surface but not which of these root-complex or endpoint-function registers are read or written by `nbio_v7_7.c` or other AMDGPU code.


### chunk_58e798d5b004_0012 lines 26656-29011

# Chunk Research: chunk_58e798d5b004_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 26656-29011

## Scope

This chunk is part of a generated AMD GPU NBIO 7.7.0 register-offset header. It contains only C preprocessor definitions and address-block comments; there are no functions, structs, enums, executable statements, or include directives in this line range.

The chunk exports 2,324 `#define` lines: 1,162 register offset constants and 1,162 matching `_BASE_IDX` constants. Every visible `_BASE_IDX` value is `5`, indicating that all visible registers are expected to be accessed through the same register base index by downstream AMDGPU register access helpers.

## Visible API Surface

The public API of this chunk is the set of `regBIF_CFG_*` macro names and their literal offsets. Consumers include this header to refer to hardware registers by symbolic name rather than hard-coded numeric addresses.

Visible macro families:

- `regBIF_CFG_DEV0_EPF2_1_*`: lines 26656-26755, tail of the device 0 endpoint function 2 block.
- `regBIF_CFG_DEV0_EPF3_1_*`: lines 26760-27011, full device 0 endpoint function 3 block.
- `regBIF_CFG_DEV0_EPF4_1_*`: lines 27016-27267, full device 0 endpoint function 4 block.
- `regBIF_CFG_DEV0_EPF5_1_*`: lines 27272-27523, full device 0 endpoint function 5 block.
- `regBIF_CFG_DEV0_EPF6_1_*`: lines 27528-27779, full device 0 endpoint function 6 block.
- `regBIF_CFG_DEV0_EPF7_1_*`: lines 27784-28035, full device 0 endpoint function 7 block.
- `regBIF_CFG_DEV1_EPF0_1_*`: lines 28040-28477, full device 1 endpoint function 0 block.
- `regBIF_CFG_DEV1_EPF1_1_*`: lines 28482-28733, full device 1 endpoint function 1 block.
- `regBIF_CFG_DEV2_EPF0_1_*`: lines 28738-29011, start and middle of the device 2 endpoint function 0 block.

Address-block comments visible in this chunk map the macro groups to generated hardware blocks and base addresses:

- `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, base `0xfffe12103000`.
- `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, base `0xfffe12104000`.
- `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, base `0xfffe12105000`.
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, base `0xfffe12106000`.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, base `0xfffe12107000`.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, base `0xfffe12300000`.
- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base `0xfffe12301000`.
- `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base `0xfffe12500000`.

The first visible `DEV0_EPF2` entries do not have their address-block header in this chunk because the chunk starts after that block began.

## Register Content Pattern

Most complete endpoint-function blocks follow the same PCI/PCIe configuration-space pattern:

- PCI identity and command/status registers: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code fields, cache/latency/header/BIST fields.
- BAR and ROM/register pointer fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ROM_BASE_ADDR`, `CAP_PTR`.
- Interrupt and adapter fields: `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, `MAX_LATENCY`, `ADAPTER_ID`, and `ADAPTER_ID_W`.
- Power-management capability registers: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI and MSI-X capability registers: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data/mask/pending variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`.
- PCIe vendor-specific, virtual-channel, AER, TLP prefix, BAR enhanced capability, power-budget, DPA, ACS, PASID, and ARI registers where supported by the specific endpoint function.

Some endpoint functions expose variant subsets. For example, the visible `DEV0_EPF2` tail contains only the later PCIe error-reporting, BAR, power-budget, DPA, ACS, PASID, and ARI capability definitions. `DEV1_EPF0` is larger than the repeated 252-line endpoint-function blocks and includes additional secondary PCIe capability and lane-equalization definitions. `DEV2_EPF0` begins as a full block and reaches lane equalization definitions by the end of this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only flow-like structure is generated ordering:

1. Continue the prior `DEV0_EPF2` register block.
2. Emit complete `DEV0_EPF3` through `DEV0_EPF7` endpoint-function register blocks in ascending endpoint-function order.
3. Emit complete `DEV1_EPF0` and `DEV1_EPF1` endpoint-function register blocks.
4. Start `DEV2_EPF0` and stop mid-block at `PCIE_LANE_12_EQUALIZATION_CNTL`.

Downstream control flow is external to this file: driver code chooses these macros when it reads or writes NBIO/PCIe configuration registers.

## State and Data Model

The state represented here is static hardware register metadata:

- Macro names encode device number, endpoint-function number, NBIO instance suffix `_1`, and logical register name.
- Macro values encode register offsets in the generated AMD address namespace, such as `0x3fff80800c00` for `DEV0_EPF3` and `0x3fff80900000` for `DEV2_EPF0`.
- Matching `_BASE_IDX` macros encode the register base index used by AMDGPU register access helpers; all visible ones are `5`.
- Multiple logical fields can share the same offset when they occupy different fields of the same config dword. Examples visible in this chunk include identity/class fields, control/status pairs, MSI data variants, DPA status/control, and ACS/PASID/ARI capability-control pairs.

No mutable software state is declared or modified.

## Dependencies and Integration

This header fragment depends on the generated naming and offset conventions used across AMDGPU ASIC register headers:

- Consumers must include this file or a wrapper that exposes these macros.
- Register access code must combine each `reg...` offset with its associated `reg..._BASE_IDX` where the local AMDGPU register accessor expects a base index.
- Bitfield masks and shifts are not defined in this offset header; consumers likely pair these offset macros with separate shift/mask headers for the same NBIO version.
- Correctness depends on the generated register database matching the NBIO 7.7.0 hardware block layout. The chunk itself provides no runtime validation.

## Risks

- Because this is generated hardware metadata, a wrong literal offset or `_BASE_IDX` silently directs MMIO/config-space access to the wrong register. That can cause device initialization, interrupt, power-management, PCIe capability, or error-reporting failures.
- Several logical names intentionally share offsets. Automated deduplication or refactoring must not collapse these names because each name documents a distinct field or capability view of the same dword.
- The line range starts and ends inside register blocks. Any per-file synthesis must merge this report with adjacent chunk reports before making whole-file statements about `DEV0_EPF2` or `DEV2_EPF0` completeness.
- The highly repetitive macro pattern makes hand edits risky. Changes should be regenerated from the authoritative register source rather than manually patched unless there is a tightly scoped hardware erratum.

## Unresolved Cross-Chunk References

- The `DEV0_EPF2` block begins before line 26656. Its address-block comment, base address, and earlier PCI/PCIe capability definitions must be taken from the previous chunk.
- The `DEV2_EPF0` block continues after line 29011. This chunk ends at `regBIF_CFG_DEV2_EPF0_1_PCIE_LANE_12_EQUALIZATION_CNTL_BASE_IDX`, so later lane-equalization entries and any trailing endpoint capabilities must be resolved from the next chunk.
- Whole-file include guards, license text, earlier NBIO/PCIe blocks, later endpoint-function blocks, and any final `#endif` are outside this chunk.


### chunk_7e90e992fae9_0013 lines 29012-29660

# Chunk Research: chunk_7e90e992fae9_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`  
Line range: 29012-29660

## Scope

This chunk is the final slice of the generated AMD NBIO 7.7.0 register-offset header. It exports C preprocessor constants only: `reg...` register-address macros and matching `reg..._BASE_IDX` macros. There are no functions, structs, data objects, branches, loops, locking operations, or direct MMIO/config-space accesses in this range.

The slice begins in the middle of the `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` address block, covering the tail of EPF0 PCIe lane equalization and extended capability registers. It then defines a complete visible `DEV2_EPF1_1` endpoint-function register block and a complete visible `DEV2_EPF2_1` block through ARI capability/control. The chunk ends with the header's closing `#endif`, so this is also the physical end of the source file.

## Exported APIs and Macro Families

- EPF0 tail macros at lines 29012-29161 cover `regBIF_CFG_DEV2_EPF0_1_*` offsets for PCIe lane 13-15 equalization control, ACS, PASID, LTR, ARI, Data Link Feature, 16 GT PHY/link/equalization registers, and PCIe margining port/lane control/status registers.
- The EPF0 16 GT group includes `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, local/RTM parity mismatch status registers, and lane 0-15 16 GT equalization control offsets. Multiple lanes intentionally share the same dword offset in groups of four.
- The EPF0 margining group includes `PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, `MARGINING_PORT_STATUS`, and lane 0-15 `MARGINING_LANE_CNTL` / `MARGINING_LANE_STATUS` aliases. Each lane's control and status macro pair uses the same register offset for that lane.
- The EPF1 block starts at the address-block marker `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp` with base address comment `0xfffe12501000`. Its exported namespace is `regBIF_CFG_DEV2_EPF1_1_*`, with all visible `_BASE_IDX` values set to `5`.
- EPF1 covers standard PCI configuration registers: vendor/device ID, command/status, revision/class bytes, cache/latency/header/BIST fields, BAR1-BAR6, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- EPF1 also covers capability and extended-capability offsets for vendor capability, power management, PCIe capability, device/link capability/control/status, MSI, MSI-X, vendor-specific enhanced capability, AER status/mask/severity/log registers, TLP prefix logs, PCIe BAR sizing/control, power budget, Dynamic Power Allocation (DPA), ACS, PASID, and ARI.
- The EPF2 block starts at the address-block marker `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` with base address comment `0xfffe12502000`. Its exported namespace is `regBIF_CFG_DEV2_EPF2_1_*`, again with all visible `_BASE_IDX` values set to `5`.
- EPF2 mirrors the EPF1 register-family layout from standard PCI config registers through vendor/power/PCIe/MSI/MSI-X/vendor-specific/AER/TLP-prefix/BAR/power-budget/DPA/ACS/PASID/ARI offsets. Its final visible macros are `regBIF_CFG_DEV2_EPF2_1_PCIE_ARI_CNTL` and `_BASE_IDX`.

## Control Flow and Programming Model

There is no runtime control flow in this chunk. The only "flow" is the generated declaration order of hardware register offsets inside address blocks:

1. The range completes the EPF0 extended PCIe capability area.
2. It opens the EPF1 address block and enumerates standard PCI config space followed by capability and extended capability offsets.
3. It opens the EPF2 address block and repeats the same generated structure.
4. It closes the header guard with `#endif`.

Driver code elsewhere can use these macros with AMDGPU register access helpers to compute an encoded NBIO register address and select the register base index. For example, consumers are expected to pair `regBIF_CFG_DEV2_EPF1_1_LINK_CNTL` or `regBIF_CFG_DEV2_EPF2_1_PCIE_UNCORR_ERR_STATUS` with masks/shifts from companion `*_sh_mask.h` headers or with generic field helpers. This header itself does not provide the read/write helpers, bit masks, field encodings, access widths, ordering rules, or legal programming sequences.

## State Represented

The macros describe hardware-visible PCI/PCIe configuration state for NBIO/BIF device 2 endpoint functions, not software-owned state.

- PCI identity and enumeration state: vendor ID, device ID, revision ID, programming interface, subclass, base class, header type, BIST, BARs, ROM BAR, capability pointer, subsystem adapter ID, and interrupt routing fields.
- Command/status state: command and status register offsets for access enables, bus mastering, interrupt status/disable, capability-list status, error reporting, and transaction state as interpreted by companion field definitions.
- Power-management state: PMI capability/status-control offsets, power budget capability/data selection/data, and DPA capability/status/control/substate allocation offsets.
- PCIe link/device state: PCIe capability header, device capability/control/status, device capability/control/status 2, link capability/control/status, and link capability/control/status 2.
- Interrupt state: MSI and MSI-X capability list, control, message address/data, mask, pending, table, and pending-bit-array offsets.
- Error and diagnostics state: AER enhanced capability list, uncorrectable/correctable error status and masks, uncorrectable severity, AER capability/control, header logs, and TLP prefix logs.
- Virtualization/isolation-related capability state: ACS capability/control, PASID capability/control, and ARI capability/control offsets.
- EPF0 advanced link state: lane equalization, 16 GT link/equalization/parity status, Data Link Feature, LTR, margining port/lane controls, and margining status.

## Dependencies and Consumers

This chunk depends only on the C preprocessor and the include guard opened earlier in the file. It is generated register metadata; all behavior comes from consumers that include this header.

The main dependencies for correct use are companion generated headers in the same ASIC register family, especially field-mask headers that define bit positions and masks for the register names in this offset header. The `_BASE_IDX` constants also imply dependency on AMDGPU register access infrastructure that understands NBIO base-index selection; every visible `_BASE_IDX` in this chunk is `5`.

Expected consumers are AMDGPU NBIO, BIF, PCIe, reset, error-reporting, virtualization, and device-enumeration paths that need ASIC-specific offsets for device 2 endpoint functions. The macros have no type safety: using an EPF1 offset with EPF2 field masks, or using an EPF0 advanced-link register in the wrong endpoint context, will compile if the macro names are visible.

## Risks

- This chunk begins at line 29012 in the middle of the EPF0 address block. EPF0 lane 0-12 equalization and the earlier standard PCI/PCIe config offsets are outside this range, so EPF0 cannot be summarized as complete from this chunk alone.
- Register names in this header are offsets only. They do not say whether a register is read-only, write-only, write-one-to-clear, sticky, reset-sensitive, or controlled by firmware/hypervisor policy.
- Several macros intentionally alias the same offset because multiple fields live in the same config dword: examples include vendor/device ID, command/status, class-code bytes, device control/status, link control/status, MSI data variants, DPA status/control, ACS cap/control, PASID cap/control, ARI cap/control, and lane control/status pairs. Consumers must use the correct companion masks and preserve unrelated bits.
- Lane-oriented registers compress multiple lanes into shared dwords. EPF0 16 GT equalization lanes 0-3, 4-7, 8-11, and 12-15 share four offsets; DPA substate allocations also share offsets in groups. Incorrect indexing assumptions can overwrite neighboring lane/substate fields.
- All visible base indexes are literal `5`. If the surrounding register access layer changes base-index mapping or uses a different NBIO instance, these constants alone cannot detect the mismatch.
- The encoded register-address constants are large 64-bit-looking hex literals such as `0x3fff80900400`; consumers and tooling must avoid truncating them to 32-bit intermediate types.
- EPF1 and EPF2 are highly repetitive. Copy/paste mistakes in callers can silently target the wrong endpoint function because the macro families differ mainly by `EPF1` versus `EPF2` and by address offset.
- The chunk closes the file at line 29660. Any missing field-mask, reset-value, or semantic documentation must come from other files, not later lines of this source.

## Unresolved Cross-Chunk References

- Earlier chunks are required for the opening include guard, file-level license context, all earlier NBIO address blocks, and the beginning of the `DEV2_EPF0_1` block.
- The immediate prior lines before 29012 define EPF0 lane 0-12 PCIe equalization macros and DPA/link registers that complete the EPF0 capability sequence visible here.
- Companion `nbio_7_7_0_sh_mask.h` style headers are required to map these offsets to bit fields; this chunk provides no masks or shifts.
- Driver implementation files are required to resolve legal values, register access methods, reset sequencing, error clear semantics, polling requirements, SR-IOV or endpoint ownership, and whether EPF1/EPF2 are always present on every ASIC/package configuration.
- There is no later source chunk for this file after line 29660 because this range includes the closing `#endif`.

