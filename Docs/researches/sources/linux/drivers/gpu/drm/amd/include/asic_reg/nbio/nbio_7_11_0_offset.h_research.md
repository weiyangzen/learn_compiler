# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_74ca37b82b58_0001: lines 1-2479
- chunk_2f1016fe1545_0002: lines 2480-4912
- chunk_7f8f2270b931_0003: lines 4913-7348
- chunk_996f9ed5d5cd_0004: lines 7349-9406

## Synthesized Findings

### chunk_74ca37b82b58_0001 lines 1-2479

# Chunk Research: chunk_74ca37b82b58_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`
Line range: 1-2479

## Scope

This chunk is the opening slice of the generated AMD NBIO 7.11.0 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_7_11_0_OFFSET_HEADER` include guard, and defines C preprocessor constants for NBIO, PCIe/BIF, IOMMU L2, RAS, and PCI configuration-space register offsets plus companion `*_BASE_IDX` selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover early NB config scratch/register aliases, NB misc and RAS blocks, PSP RAS status, internal sideband/RC bridge indirect registers, IOMMU L2A controls, IOAPIC feature enable, PCIe USB4 controls, Dev0 root-complex configuration space, Dev0 endpoint function 0 and 1 configuration spaces, and the beginning of Dev0 endpoint function 2. The chunk ends inside the `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block after `regBIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL_BASE_IDX`; the EPF2 block continues in the next chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named mostly with the `reg` prefix, for example `regNB_CNTL`, `regTRAP_STATUS`, `regL2_CONTROL_0`, `regBIF_CFG_DEV0_RC0_VENDOR_ID`, and `regBIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL`.
- `reg<REGISTER>` constants hold generated register offsets. Many NBIO/NB config registers use large generated offsets such as `0xe84000`, while PCI configuration-space blocks use smaller function-relative offsets such as `0x0000`, `0x10000`, `0x10400`, and `0x10800`.
- `reg<REGISTER>_BASE_IDX` constants select the generated SOC15 base segment. In this chunk all visible `*_BASE_IDX` values are `5`, matching the NBIO base-index convention used by SOC15 register helpers.
- Lines 1-2479 contain 2,379 `#define` directives: 1 include-guard macro, 1,192 non-`BASE_IDX` offset-style macros, and 1,186 visible `*_BASE_IDX` macros. The six visible non-guard macros without local base-index partners are the initial bare configuration offsets `cfgNBCFG_SCRATCH_0` through `cfgNBCFG_SCRATCH_4` and `cfgPCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV`.
- Several macro names intentionally share the same offset because different symbolic fields or PCI config views occupy the same dword. Examples include vendor/device ID pairs, command/status pairs, capability header/control pairs, MSI data aliases, lane equalization pairs, DPA substate allocations, and SR-IOV packed fields.

Major visible register families include:

- NB/NBCFG and misc: vendor/device/command/status IDs, NB scratch registers, PCI arbitration, DRAM/MMIO range registers, interrupt control registers, CAM target registers, VDM controls, stall controls, PSP/SMU/FASTREG/MISC base-address registers, SMU block/status, and trap request/response registers.
- Trap windows: `TRAP0` through `TRAP15` control, address, command, and mask register groups, plus common trap request/response data arrays.
- System bridge and MCA interrupt controls: `regSB_*`, USB QoS, and `regMCA_SMN_INT_*` registers.
- RAS and poison handling: NB parity severity/control, sync flood/NMI/internal poison status and masks, egress poison status/masks/severity, APML status/control/trigger, and PSP poison status registers.
- Indirect and bridge access: internal sideband steering/latency and three `PCIE0RCBDG_INDCFG*` index/data register pairs.
- IOMMU L2A: performance counters, L2 status/control, DTC/ITC/PTC cache controls, credit/update-filter controls, error-rule controls, page-size control, memory power-gating controls, and ECO control.
- PCIe/USB4 direction controls: USB4 TX/RX/AL controls, hysteresis, error, link-control, CPM, PCIe power, and master-control registers.
- Dev0 root-complex PCI config space: standard PCI header, bridge windows, PM/PCIe/MSI/SSID/vendor-specific/VC/device-serial/AER/secondary/ACS/DLF/16GT/margining/RTR capability registers.
- Dev0 endpoint function 0 and 1 PCI config spaces: standard endpoint headers, BARs, ROM/cap pointers, MSI/MSI-X, vendor-specific capabilities, AER, BAR resize, power budget, DPA, secondary, lane equalization, ACS/ATS/page request/PASID/multicast/LTR/ARI/SR-IOV, 16GT, margining, VF resize BAR, RTR, and GPUIOV capability registers where present.
- Dev0 endpoint function 2 start: standard endpoint header, USB/SATA-adjacent capability aliases such as `SBRN`, `FLADJ`, `DBESL_DBESLD`, MSI/MSI-X, SATA capability/index/data registers, vendor-specific/AER/BAR/power/DPA/ACS/PASID/ARI capability registers.

## Control Flow

There is no runtime control flow in this chunk. It is a generated register map consumed by C code through macro expansion.

The typical consuming flow is:

1. NBIO 7.11 or DCN 3.5/3.5.1 code includes `nbio_7_11_0_offset.h` and, when field access is needed, `nbio_7_11_0_sh_mask.h`.
2. Register helper macros paste a symbolic register name into `reg<name>` and often `reg<name>_BASE_IDX`.
3. SOC15 helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` combine the generated offset/base-index data with the device's NBIO instance base.
4. Field helpers such as `REG_SET_FIELD` use the matching mask/shift header to construct values written to the computed MMIO address.

This chunk affects control flow indirectly. A wrong offset or base index can route later NBIO initialization, PCIe capability setup, doorbell/remap programming, IOMMU/cache tuning, RAS handling, interrupt routing, or display-resource setup to the wrong hardware register while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive hardware MMIO and PCI configuration-space addresses.
- Hardware state reached through consumers includes NBIO scratch/configuration registers, MMIO/DRAM aperture registers, trap request/response state, SMU/PSP/FASTREG base-address windows, stall/VDM/CAM controls, RAS poison/severity state, IOMMU L2 caches and counters, USB4/PCIe link controls, PCI bridge windows, MSI/MSI-X state, AER status/masks/logs, ACS/ATS/PASID/SR-IOV capability state, BAR resize controls, DPA power-allocation state, and lane margining/equalization status.
- `*_BASE_IDX` values are part of the address contract. The same numeric offset can target a different address space if paired with the wrong SOC15 base segment.
- The generated naming convention is part of the API. Token-pasting users depend on exact prefixes, instance/function identifiers, and suffixes rather than on manually declared C symbols.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` includes this header with `nbio_7_11_0_sh_mask.h` and uses NBIO 7.11 register constants for remap registers, revision IDs, memory size, doorbell ranges, HDP/PCIE port access, and aperture controls.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` includes this header alongside DCN 3.5 and MMHUB offset/mask headers for display resource setup on ASICs that use this NBIO block.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header alongside DCN 3.5.1 and MMHUB offset/mask headers.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`; this chunk only supplies offsets and base selectors, not bit shifts or masks.
- Absolute address construction depends on AMDGPU SOC15 register helpers and generated IP base data used by macros such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, and `WREG32_SOC15`.
- Neighbor NBIO generated headers such as `nbio_7_7_0_offset.h` and `nbio_7_2_0_offset.h` contain similar register names and are useful comparison points, but this file is the NBIO 7.11.0-specific register contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed offset or base index can silently redirect MMIO or PCI config-space accesses while preserving compilation.
- Offset macros and `*_BASE_IDX` macros must remain paired for the generated `reg` API. In this range, the first six bare `cfg*` macros are expected exceptions without visible `*_BASE_IDX` partners.
- Duplicate offset values are not automatically bugs. Many PCI config registers intentionally expose multiple symbolic names for fields packed into the same dword.
- Instance, device, function, and capability prefixes encode hardware topology. Confusing `RC0`, `EPF0`, `EPF1`, `EPF2`, lane numbers, VM/VF registers, or capability families can compile but target the wrong PCI function or capability register.
- The repeated PCIe capability sequences are highly regular but not identical. For example EPF2 includes SATA-related capability/index/data registers and does not expose all of the same extended capabilities visible in EPF0 and EPF1 within this range.
- The include guard opens in this chunk and closes much later in the full 9,406-line file, so lines 1-2479 are not a standalone complete header.
- This is generated hardware-description data. Manual edits are high risk unless they are backed by the authoritative ASIC register database or a clearly documented hardware erratum.

## Unresolved Cross-Chunk References

- The remainder of `nbio_7_11_0_offset.h` after line 2479 contains the rest of the Dev0 EPF2 block, later Dev0 endpoint functions, Dev1/Dev2 root-complex and endpoint function blocks, RCC/BIF/GDC/RAS blocks, alternate base-address views, and the closing `#endif`.
- The EPF2 block continues immediately after this range with `regBIF_CFG_DEV0_EPF2_0_PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, and `RTR_DATA2`, followed by the Dev0 EPF3 block.
- Field-level semantics for all visible registers require `nbio_7_11_0_sh_mask.h`, which is outside this chunk.
- Runtime behavior is implemented outside this generated header in NBIO, AMDGPU, SOC15 register-helper, PCIe, doorbell, RAS, and DCN resource code. This chunk only supplies register-address inputs to those paths.
- The generator source or hardware register database that explains gaps, aliases, omitted base-index partners for `cfg*` macros, and block ordering is not visible in this chunk.


### chunk_2f1016fe1545_0002 lines 2480-4912

# Chunk Research: chunk_2f1016fe1545_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`  
Line range: 2480-4912

## Scope

This chunk is a generated-style AMD NBIO 7.11.0 register offset header segment. It contains preprocessor `#define` constants only: no functions, types, executable statements, or runtime branches. The visible API surface is the set of exported macro names that map NBIF/BIF PCI/PCIe configuration register symbols to numeric offsets, plus paired `*_BASE_IDX` macros. Every `*_BASE_IDX` value in this line range is `5`.

The chunk starts inside the tail of the previous address block, with three remaining `regBIF_CFG_DEV0_EPF2_0_*` router capability definitions at offsets `0x1095c` through `0x1095e`, then covers complete or partial address blocks for `DEV0_EPF3` through `DEV1_EPF1`.

## Address Blocks and Macro Families

Visible address blocks:

- Previous chunk tail, no local `addressBlock` header in this range: `regBIF_CFG_DEV0_EPF2_0_PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, and `RTR_DATA2`.
- `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, base address comment `0x10143000`, macro offsets `0x10c00` through `0x10d5e`.
- `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, base address comment `0x10144000`, macro offsets `0x11000` through `0x1115e`.
- `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, base address comment `0x10145000`, macro offsets `0x11400` through `0x1155e`.
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, base address comment `0x10146000`, macro offsets `0x11800` through `0x1195e`.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, base address comment `0x10147000`, macro offsets `0x11c00` through `0x11d5e`.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, base address comment `0x10101000`, macro offsets `0x0400` through `0x055e`.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, base address comment `0x10148000`, macro offsets `0x12000` through `0x1215e`.
- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base address comment `0x10149000`, beginning at `0x12400` and continuing through `regBIF_CFG_DEV1_EPF1_0_PCIE_VF_RESIZE_BAR2_CNTL` at `0x12534` before the chunk ends.

The repeated endpoint-function blocks expose standard PCI configuration fields and PCIe extended capabilities: vendor/device IDs, command/status, class and revision fields, BARs, ROM base address, capability pointers, interrupt fields, vendor-specific capabilities, power management, PCIe capability/device/link registers, MSI/MSI-X, SATA capability/index/data registers, advanced error reporting, TLP prefix logs, resizable BAR capability/control registers, power budget, DPA, ACS, PASID, ARI, SR-IOV fields, VF BARs, router capability fields, data link feature, 16 GT/s PHY/link registers, lane equalization controls, and lane margining controls.

The `DEV1_RC0` root-complex block uses the same macro style but has root-port-specific fields such as bridge bus numbering, I/O and memory windows, prefetch windows, bridge control, slot capability/control/status, root control/capability/status, latency tolerance reporting, DLF, 16 GT/s PHY/link controls, per-lane equalization, margining controls/status, and router capability data.

## API Surface

The exported API is entirely macro-based. Consumers include this header and pass symbols such as `regBIF_CFG_DEV1_RC0_VENDOR_ID` or `regBIF_CFG_DEV1_EPF0_0_LINK_CNTL` to AMDGPU register access helpers that expect register offsets and a base-index selector. This chunk contributes 1201 non-`BASE_IDX` register offset macros and 1200 paired `*_BASE_IDX` macros.

Most register symbols are paired with a same-named base-index macro, for example:

- `regBIF_CFG_DEV0_EPF3_0_VENDOR_ID` and `regBIF_CFG_DEV0_EPF3_0_VENDOR_ID_BASE_IDX`
- `regBIF_CFG_DEV1_RC0_LINK_STATUS_16GT` and `regBIF_CFG_DEV1_RC0_LINK_STATUS_16GT_BASE_IDX`
- `regBIF_CFG_DEV1_EPF1_0_PCIE_SRIOV_VF_BASE_ADDR_5` and `regBIF_CFG_DEV1_EPF1_0_PCIE_SRIOV_VF_BASE_ADDR_5_BASE_IDX`

The visible exception is the first register macro at line 2480, `regBIF_CFG_DEV0_EPF2_0_PCIE_RTR_ENH_CAP_LIST`; its `*_BASE_IDX` partner is visible at line 2481, so the apparent count mismatch is from chunk boundary accounting rather than a missing pair.

## Control Flow and Data Flow

There is no executable control flow in this chunk. Compile-time data flow is simple textual substitution:

1. A C source or another header includes `nbio_7_11_0_offset.h`.
2. Register access code references a `regBIF_CFG_*` macro for the register offset.
3. The associated `*_BASE_IDX` macro selects the MMIO/register aperture base used by generated AMD register access helpers.
4. Field layout, if needed, must come from companion mask/shift definitions, not from this offset header.

Several symbolic fields intentionally share one offset because they represent bitfields in the same PCI configuration dword. Examples visible in this chunk include `VENDOR_ID` and `DEVICE_ID` at the same offset, `COMMAND` and `STATUS` at the same offset, `DEVICE_CNTL` and `DEVICE_STATUS` at the same offset, MSI 32-bit/64-bit aliases that overlap, ACS/PASID/ARI capability and control fields that share offsets, and lane control/status fields packed per register.

## State

The chunk defines static compile-time constants only. It does not allocate storage, mutate runtime state, or define persistent state machines. The meaningful hardware state represented by the constants lives in the NBIO/NBIF PCIe configuration space of the ASIC. Software using these macros may read or write live hardware registers, but those side effects are outside this header.

Important state categories represented by the names include:

- PCI identity/configuration state: IDs, command/status, class code, BARs, ROM base, interrupt routing, and bridge windows.
- PCIe link/device state: device/link capabilities, control, status, 16 GT/s registers, equalization, DLF, and margining.
- Error state: advanced error reporting status/masks/severity, header logs, and TLP prefix logs.
- Interrupt state: MSI and MSI-X message control, address/data, mask, pending bits, table, and PBA.
- Virtualization/isolation state: ACS, PASID, ARI, SR-IOV, VF BARs, and VF resizable BAR controls.
- Power-related state: power management, power budget, DPA, and latency tolerance reporting.

## Dependencies and Integration

This header is directly included by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` and by DC resource files for DCN 3.5/3.5.1. The companion file `nbio_7_11_0_sh_mask.h` is the likely source for bit shifts and masks for these offsets. Neighboring NBIO version headers, including `nbio_7_2_0_offset.h` and `nbio_7_7_0_offset.h`, define similar macro families, so consumers may rely on cross-version naming consistency.

The offset values are hardware contract data. They should remain synchronized with the ASIC register database and with any generated `*_sh_mask.h` field definitions. Because the same numeric offset can have multiple symbolic names, consumers must choose the symbol matching the intended bitfield, not infer field semantics from the offset alone.

## Risks

- A wrong offset or base index can make register access hit the wrong PCIe configuration dword or wrong aperture; this can break device discovery, link training, interrupt programming, virtualization setup, or error handling.
- Duplicate offsets are expected for packed PCI config fields. Automated deduplication or sorting that treats duplicates as accidental would corrupt the symbolic API.
- The chunk begins and ends mid-address-block: line 2480 depends on prior `DEV0_EPF2` context, and line 4912 stops in the `DEV1_EPF1` VF resizable BAR block. A merged report must not treat either boundary as a complete semantic endpoint.
- The comments label base addresses, while the macros hold register offsets used by AMD register helpers. Treating the comment base address and macro offset as directly interchangeable would be unsafe without understanding the access macro convention.
- Since this is generated hardware data, manual edits are high risk unless regenerated from the authoritative register specification.

## Unresolved Cross-Chunk References

- The `DEV0_EPF2` address block starts before this chunk; only the router capability tail is visible here.
- The `DEV1_EPF1` block continues after line 4912 with the rest of VF resizable BAR and likely subsequent capability definitions.
- Header guard closure and any later address blocks are outside this chunk.
- Bit-level semantics for all registers require the companion `nbio_7_11_0_sh_mask.h` and/or AMD hardware register documentation.
- Runtime behavior depends on consumers such as `nbio_v7_11.c` and display resource code that include this header; their register access patterns are outside this chunk.


### chunk_7f8f2270b931_0003 lines 4913-7348

# Chunk Research: chunk_7f8f2270b931_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`  
Line range: 4913-7348

## Scope

This chunk is a generated-style AMD NBIO 7.11.0 register offset header segment. It contains only C preprocessor constants: no functions, structs, enums, inline helpers, includes, or executable statements. The requested range defines 2,400 macros: 1,200 register-offset macros and 1,200 matching `_BASE_IDX` macros. Every `_BASE_IDX` value visible in this chunk is `5`, tying these offsets to the same generated register base-index namespace used by the rest of this header.

The chunk starts in the tail of the `BIF_CFG_DEV1_EPF1_0` PCIe resizable BAR/router capability block, then covers `DEV2` PCIe configuration space for root complex function `RC0` and endpoint functions `EPF0` through `EPF6`, and ends just after the `RCC_EP_DEV0_0` register block begins. Address block comments visible in this range identify:

- `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, base address `0x10102000`, beginning at line 4938.
- `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base address `0x10150000`, beginning at line 5318.
- `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, base address `0x10151000`, beginning at line 5764.
- `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp`, base address `0x10152000`, beginning at line 6024.
- `nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp`, base address `0x10153000`, beginning at line 6278.
- `nbio_nbif0_bif_cfg_dev2_epf4_bifcfgdecp`, base address `0x10154000`, beginning at line 6538.
- `nbio_nbif0_bif_cfg_dev2_epf5_bifcfgdecp`, base address `0x10155000`, beginning at line 6798.
- `nbio_nbif0_bif_cfg_dev2_epf6_bifcfgdecp`, base address `0x10156000`, beginning at line 7052.
- `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, base address `0x10131000`, beginning at line 7306.

## APIs And Exports

The exported API is the macro namespace consumed by AMDGPU/NBIO driver code and companion generated headers. The macro pattern is:

- `reg<block/register_name>` for a register offset.
- `reg<block/register_name>_BASE_IDX` for the base-index selector associated with that offset.

Representative exported register families in this chunk include:

- Tail of `regBIF_CFG_DEV1_EPF1_0_PCIE_VF_RESIZE_BAR*_CAP/CNTL`, `PCIE_RTR_ENH_CAP_LIST`, and `RTR_DATA*`.
- `regBIF_CFG_DEV2_RC0_*` bridge/root-complex configuration offsets, including standard PCI config IDs, command/status, class-code fields, bridge window fields, PCIe capability registers, MSI, SSID, MSI mapping, vendor-specific capability, virtual channel capability, device serial number, Advanced Error Reporting, root error reporting, secondary PCIe capability, lane equalization, data-link feature, 16 GT/s PHY capability, margining, ACS, and router data registers.
- `regBIF_CFG_DEV2_EPF0_0_*` endpoint-function offsets. EPF0 is the largest endpoint block in this chunk and includes standard endpoint configuration, BAR1-BAR6, adapter/ROM/capability pointers, MSI/MSI-X, vendor and SATA capabilities, PCIe capability, error reporting, secondary/link-training features, margining, ACS, PASID, ARI, power budget, DPA, resizable BAR, and router data offsets.
- `regBIF_CFG_DEV2_EPF1_0_*` through `regBIF_CFG_DEV2_EPF6_0_*` endpoint-function offsets. These repeat the common endpoint layout, but with smaller per-function coverage than EPF0 and with function-specific offset bases from `0x14400` through `0x15800`.
- Beginning of `regRCC_EP_DEV0_0_*` RCC endpoint control offsets, including PCIe scratch/control, interrupt control/status, RX/bus/config control, TX LTR control, DPA capability/control/substate allocation, PME control, and a trailing reserved register.

Within this range, non-`_BASE_IDX` macro counts by visible block are: 11 tail macros for `DEV1_EPF1`, 188 for `DEV2_RC0`, 221 for `DEV2_EPF0`, 128 for each of `DEV2_EPF1`, `DEV2_EPF3`, and `DEV2_EPF4`, 125 for each of `DEV2_EPF2`, `DEV2_EPF5`, and `DEV2_EPF6`, and 21 for the start of `RCC_EP_DEV0`.

## Control Flow

There is no runtime control flow in this header chunk. The effective flow is lexical and generated:

1. Complete the prior chunk's `DEV1_EPF1` resizable BAR and router capability register list.
2. Define `DEV2_RC0` root-complex/bridge PCIe configuration-space offsets.
3. Define `DEV2_EPF0` endpoint-function PCIe configuration-space offsets.
4. Repeat similar endpoint-function register layouts for `DEV2_EPF1` through `DEV2_EPF6`, with per-function offset ranges spaced by `0x400`.
5. Enter the RCC endpoint device-0 register block and define the first PCIe/RCC control and DPA registers before the chunk ends.

Consumers provide all actual control flow by including this header, selecting a register macro, applying the relevant base index, and performing register reads/writes through AMDGPU MMIO, indirect config-space, or generated register-access helpers. This chunk does not reveal those call sites.

## State Model

The state represented here is hardware configuration/register state, not C storage. Major state categories visible in the macro names are:

- PCI configuration identity and command state: vendor/device IDs, command/status, revision, class code, cache-line, latency, header, BIST, adapter IDs, capability pointers, interrupt line/pin, and legacy grant/latency fields.
- BAR and aperture state: root-complex bridge windows, endpoint BAR1-BAR6 offsets, resizable BAR capability/control offsets, ROM base address, and function-specific BAR aperture metadata.
- PCIe link and capability state: core PCIe capability registers, link/device/slot/root capability and control/status registers, secondary PCIe capability, data-link feature capability/status, 16 GT/s link/PHY capability and status, per-lane equalization controls, and lane margining controls/status.
- Interrupt state: MSI and MSI-X capability, message address/data, mask and pending vectors, and root error interrupt/status registers.
- Error-reporting state: Advanced Error Reporting capability list, uncorrectable/correctable error status/mask/severity, AER control, header logs, TLP prefix logs, root error command/status, and error source IDs.
- Virtualization/isolation capability state: ACS, PASID, and ARI capability/control offsets across endpoint functions, plus MSI mapping and vendor-specific capability offsets.
- Power-management state: PMI capability/status/control, power budget data/select/capability, DPA capability/latency/status/control, and DPA substate power allocation registers.
- SATA/vendor-extension state: SATA capability and indirect data/index registers, plus vendor-specific PCIe enhanced capability registers.
- RCC endpoint state: PCIe scratch/control, interrupt state, bus/config/RX/TX LTR controls, function-0 DPA state, PME control, and a reserved RCC PCIe register.

Many macros intentionally share the same numeric offset where multiple logical fields live in one dword. Examples visible here include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, MSI address/data aliases, DPA status/control aliases, ACS/PASID/ARI capability/control aliases, and per-lane control/status aliases. The paired names describe logical subfields, while the offset constant is the same register address.

## Dependencies

This chunk has no direct include dependency and introduces no declarations beyond macros. Its dependencies are semantic and generated-data oriented:

- It depends on the NBIO 7.11.0 ASIC register specification for exact offsets, function numbering, and address block bases.
- It depends on companion generated NBIO headers that define register masks, shifts, and possibly access helpers for the same register names.
- It depends on AMDGPU/NBIO register access code understanding the base-index value `5` and combining it with the offset constants correctly.
- It depends on PCI/PCIe architectural semantics for config-space layout, capability lists, extended capabilities, AER, ACS, PASID, ARI, MSI/MSI-X, DPA, power budget, lane equalization, and margining.
- It implicitly depends on surrounding chunks for the include guard, file-level comments/license, earlier address blocks, and the remainder of the RCC block.

## Risks

- Manual edits are high risk. A wrong offset or `_BASE_IDX` can direct a read/write to the wrong NBIO register or PCIe function, which may break enumeration, interrupts, power management, error handling, or GPU virtualization behavior.
- The repeated endpoint-function layout is vulnerable to copy/paste drift. EPF1-EPF6 mostly repeat the same register families with offset bases stepped by `0x400`, while EPF0 has a larger set; validation should distinguish intentional per-function differences from generated-data mistakes.
- Shared offsets with different logical names are expected for packed PCI config dwords, but they make naive duplicate-offset checks noisy. Review tooling must account for logical aliases such as `COMMAND`/`STATUS`, capability/control pairs, and lane control/status pairs.
- Several register groups affect advanced PCIe behavior: AER, ACS, PASID, ARI, resizable BAR, MSI/MSI-X, DPA, lane margining, and 16 GT/s equalization. Incorrect consumers can cause subtle failures in link training, interrupt delivery, isolation, error reporting, or power-state transitions.
- This chunk is boundary-split at both ends. It starts with an incomplete `DEV1_EPF1` block and ends after the first 21 RCC endpoint offsets, so per-block completeness cannot be asserted from this chunk alone.
- As a generated offset header, durable fixes should normally be made in the source register database or generator rather than by hand in this file.

## Unresolved Cross-Chunk References

- Lines before 4913 contain the start and most of the `BIF_CFG_DEV1_EPF1_0` block. This chunk only sees its final resizable BAR/router entries, beginning with `PCIE_VF_RESIZE_BAR2_CNTL_BASE_IDX` and `PCIE_VF_RESIZE_BAR3_CAP`.
- Lines before 4938 likely define earlier `DEV1` and `DEV2` configuration blocks and the file guard/header context. Those are needed for whole-file ordering and generation provenance.
- Lines after 7348 continue the `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC` block. The `regRCC_EP_DEV0_0_EP_PCIEP_RESERVED` macro lacks its `_BASE_IDX` pair in this chunk, and subsequent RCC registers are outside the requested range.
- Consumer code and companion mask/shift definitions are outside this chunk. This report cannot determine which offsets are actively used by runtime paths, which are reserved for diagnostics, or which are only generated for completeness.


### chunk_996f9ed5d5cd_0004 lines 7349-9406

# Chunk Research: chunk_996f9ed5d5cd_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`
Line range: 7349-9406

## Scope

This chunk is the final slice of the generated AMD NBIO 7.11.0 register-offset header. It contains only preprocessor definitions and generated address-block comments: `reg...` register offset macros plus mostly matching `reg..._BASE_IDX` macros. There are no C functions, structs, enums, inline helpers, executable statements, local includes, or runtime branches in this range.

The chunk starts in the tail of the `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC` block, after the offset for `regRCC_EP_DEV0_0_EP_PCIEP_RESERVED` has already appeared in the previous chunk. It then covers additional RCC port decode blocks, BIF reset/misc/RAS/SION blocks, BIF_BX system/PF/BIF decoder blocks for multiple apertures, GDC doorbell decode blocks, and ends with the file's closing `#endif`.

## APIs And Definitions

The exported API surface is the set of C preprocessor constants used by AMDGPU register access code. Visible macros follow the generated offset-header shape:

- Register offset macros such as `regRCC_DWN_DEV1_DN_PCIE_CNTL`, `regHARD_RST_CTRL`, `regBIFC_MISC_CTRL0`, `regBIF_BX0_PCIE_INDEX`, `regBIF_BX_PF2_GPU_HDP_FLUSH_REQ`, and `regGDC2_BIF_DOORBELL_FENCE_CNTL`.
- Base-index companion macros such as `regRCC_DWN_DEV1_DN_PCIE_CNTL_BASE_IDX`, which identify the register aperture/base selector used by the AMD register access framework.
- Address-block comments such as `// addressBlock: nbio_nbif0_bif_misc_bif_misc_regblk` and `// base address: ...`, which are not C-visible symbols but preserve generated block grouping.

Within lines 7349-9406 there are 1,888 `#define` lines: 946 register offset macros and 942 `_BASE_IDX` macros. Five visible offset macros do not have a visible `_BASE_IDX` companion in this slice: `regBIF_DMA_MP4_ERR_LOG`, `regBIF_PASID_ERR_LOG`, and `regBIF_BX_PF0_BIF_ATOMIC_ERR_LOG` through `regBIF_BX_PF2_BIF_ATOMIC_ERR_LOG`.

Major visible address-block families:

- `RCCPORTDEC` blocks at base `0x10131000`, `0x10131200`, and `0x10131400`: endpoint, downstream, and downstream-port PCIe controls for DEV0/DEV1/DEV2. These include scratch/control/config, interrupt control/status, RX/TX control, requester ID, error control, link-speed control, LTR reporting, PME, DPA capability/control/latency, and DPA substate power allocation aliases.
- `rcc_strap_rcc_strap_internal`: a small strap block exporting `regRCC_STRAP0_RCC_DEV0_EPF0_STRAP0` and `regRCC_DEV0_EPF5_STRAP4`.
- `bif_rst_bif_rst_regblk`: hard/self reset controls, BIF misc reset controls, per-device/per-function FLR reset controls, reset/power/D-state interrupt status and masks, PF FLR reset, device PF D-state values, D3hot-to-D0 reset controls, and per-port D-state values.
- `bif_misc_bif_misc_regblk`: scratch/interrupt-line controls, outstanding VC allocation, BIFC misc and LC timer controls, DMA attribute override/control registers, BME/PASID/error logging, SDP/SMN/NBIF power-management controls, performance counters, virtual wire controls, timeout detection, credit allocation, Z10 controls, BDF controls, and high/low performance counter halves.
- `nbif_sion_SIONDEC`: SION CL0/CL1/CL2 arbitration and credit tables, including read-response, write-response, request burst targets/time slots, request/data/read-response/write-response pool credit allocation, and global SION control registers.
- `bif_ras_bif_ras_regblk`: BIFL RAS central control/status, leaf controls/statuses, IOHUB RAS interrupt handling control, and VWR-from-IOHUB reporting.
- `BIFDEC1`, `SYSDEC`, `SYSPFVFDEC`, and `BIFPFVFDEC1` aperture variants: repeated RCC DEV0 endpoint/downstream definitions plus BIF_BX system, PF, BIF, strap, and PF/VF registers for `BX0`, `BX1`, and `BX2`.
- `GDCDEC` and `GDC_LINEAR_REGION`: GDC0/GDC1/GDC2 doorbell and queue-related offsets, including A2S queue arbitration, NBIF GFX doorbell status, SDMA/IH/VCN/RLC/CSDMA/VPE doorbell ranges, ATDMA misc control, and doorbell fence control.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated register-map ordering by hardware address block.

The typical downstream flow is compile-time expansion:

1. Driver code includes this offset header and the matching `nbio_7_11_0_sh_mask.h` field header.
2. AMDGPU/SOC15 register helpers receive a register macro and its `_BASE_IDX` companion, often by token-pasting convention.
3. The helper combines the base index and offset to read, write, poll, or update the selected MMIO register.
4. Field-level interpretation comes from sibling shift/mask macros or hardware knowledge, not from this offset header.

This chunk can still affect runtime behavior indirectly. A wrong offset or base index would redirect later PCIe, reset, RAS, doorbell, mailbox, flush, power-management, or performance-counter accesses to the wrong hardware register.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes itself. It defines static hardware register identities for NBIO 7.11.0.

State represented by consumers includes:

- PCIe endpoint/downstream-port configuration and status for RCC device ports.
- Function-level reset, D3hot/D0 reset, PF FLR, reset interrupt, power interrupt, and D-state status/control state.
- BIF/NBIF miscellaneous control state: DMA attributes, BME/PASID error state, SMN master controls, SDP controls, timeout detection, power-break/Z10 state, virtual-wire state, and BDF controls.
- SION arbitration and credit allocation state across client groups.
- BIF RAS central/leaf status and interrupt-reporting controls.
- BIF_BX host/system-facing registers: PCIE index/data windows, BIOS/SBIOS scratch registers, interrupt controls, GFX MMIO remap CAM tables, resets, BACO exit timing, memory type, address LUTs, HDP flush/invalidate controls, ring-buffer registers, mailbox buffers, doorbell aperture controls, and GPUIOV sizing.
- GDC doorbell range state for SDMA, IH, VCN, RLC, CSDMA, and VPE clients.

The visible base-index values are not uniform. Many NBIF0 main-aperture blocks use base index `5`; `GDC0/GDC1` use base index `3`; `BX1` and related `:1` BIFDEC blocks use base indices `0`, `1`, and `2`; `BX2` returns to base index `5` with large `0x2ffc....` offsets. These differences are part of the generated register contract, not incidental formatting.

## Dependencies

- This chunk depends on the header context before line 7349 for the license, include guard opening, earlier address blocks, and the beginning of the `RCC_EP_DEV0_0` block.
- The final `#endif` at line 9406 closes an include guard opened outside this chunk.
- Consumers depend on AMDGPU register access infrastructure that pairs `reg...` offset macros with `reg..._BASE_IDX` macros. Typical helper families include SOC15/NBIO register read/write/update helpers that use exact generated macro names.
- Field semantics are external to this file. Consumers need `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h` or hardware register specifications to interpret individual bitfields safely.
- Related generated headers such as `nbio_7_11_0_default.h` and neighboring NBIO version headers may provide default values or comparable register maps, but this file is the NBIO 7.11.0 offset contract.

## Risks And Invariants

- Manual edits are high risk because these constants mirror ASIC register decode tables. A one-value drift can compile cleanly while sending MMIO accesses to the wrong register.
- The chunk starts mid-block. `regRCC_EP_DEV0_0_EP_PCIEP_RESERVED_BASE_IDX` appears at line 7349 without its offset macro in this chunk, so standalone pair-count checks will see an expected boundary imbalance.
- Most register offsets have a matching `_BASE_IDX`; the five visible exceptions listed above should be treated carefully during validation. They may be generated intentional omissions, but they break the otherwise regular offset/base-index pairing pattern.
- Duplicate numeric offsets within DPA and alias groups appear intentional. Examples include DPA latency/control/substate aliases sharing the same offset for RCC EP blocks, and PF/BIF aliases across aperture-specific blocks. Deduplicating by numeric value would remove source-level API names used by callers.
- Repeated blocks are similar but not identical across `DEV0`, `DEV1`, `DEV2`, `BX0`, `BX1`, and `BX2`. Mechanical normalization could erase real aperture differences, especially base-index values and large remapped `0x2ffc....` offsets.
- Address-block comments do not affect compilation, but they are important generated metadata for reviewers and tooling. Moving definitions across comments can misrepresent the hardware decode region even if macro values are unchanged.
- The `#endif` is required for the full header. Dropping or duplicating it during merge would break include behavior.

## Unresolved Cross-Chunk References

- Prior chunk: the beginning of the `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC` block, including the offset macro paired with `regRCC_EP_DEV0_0_EP_PCIEP_RESERVED_BASE_IDX`.
- Earlier chunks: the include guard opening and earlier NBIO address blocks needed to understand the full file ordering and all base-index regions.
- External sibling headers: shift/mask definitions and default values are outside this chunk, so bit-level meanings, reset values, legal values, and side effects cannot be derived from this report alone.
- Driver consumers are outside this chunk. This report identifies the register-offset API but does not prove which macros are actively used by NBIO, PCIe, BACO, RAS, doorbell, mailbox, or virtualization paths.
- Hardware generation source data is not visible. Repeated aliases, missing base-index companions, and reserved/address gaps should be verified against the authoritative register database rather than inferred from local pattern matching.

