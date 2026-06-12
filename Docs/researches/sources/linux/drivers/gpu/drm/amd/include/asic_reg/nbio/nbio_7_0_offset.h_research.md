# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d33f54acd32b_0001: lines 1-2429
- chunk_c6208f9b77af_0002: lines 2430-4642

## Synthesized Findings

### chunk_d33f54acd32b_0001 lines 1-2429

# Chunk Research: chunk_d33f54acd32b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`
Line range: 1-2429

## Scope

This chunk is the opening slice of the generated AMD NBIO 7.0 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_7_0_OFFSET_HEADER` include guard, and exports register-offset constants for NBIO northbridge, IOMMU L2, NBIF PCI configuration functions, endpoint functions, root-complex functions, dummy PCI config blocks, and the beginning of the first PCIe PLR configuration block.

The range is data-only. It defines no C functions, structs, enums, inline helpers, variables, runtime branches, or local includes. Its public API is the set of preprocessor symbols consumed by AMDGPU/NBIO code and by matching generated field/default headers. Within lines 1-2429 there are 2,083 active register-offset `#define` macros plus the include-guard macro.

## APIs And Register Surface

- Header guard: `_nbio_7_0_OFFSET_HEADER` is opened at the top of the file and is not closed in this chunk.
- Northbridge config block `nbio_iohub_nb_nbcfg_nb_cfgdec` defines `cfgNB_NBCFG0_*` symbols for PCI identity/status fields, adapter/capability pointers, SMN index/data windows 0-6, scratch registers, PCI arbitration, DRAM slot base/top, performance counter control, and index/data mutex registers.
- IOMMU L2 config block `nbio_iohub_iommu_l2_iommul2cfg` defines `cfgIOMMU_L2_0_*` symbols for the IOMMU PCI header, capability base/range/misc registers, MSI registers, MMIO control/range registers, DSFX/DSSX/DSCX dummy controls, poison/DVM/stall controls, and SMMU identification registers.
- Root-complex config blocks `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` define `cfgBIF_CFG_DEV[0|1]_RC0_*` bridge/root-port symbols. They cover PCI identity, bridge windows, interrupt and bridge controls, PMI, PCIe capability groups, MSI, SSID/MSI-map, vendor-specific and VC enhanced capabilities, AER, TLP prefix logs, BAR capability registers, power budget, DPA, secondary PCIe, lane equalization, ACS, multicast, LTR, ARI, L1 PM substate, DPC/RP-PIO, and ESM offsets.
- Dummy PCI config blocks `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec` and `nbio_iohub_nb_pciedummy1_pciedummy_cfgdec` define small `cfgNB_PCIEDUMMY[0|1]_0_*` layouts for device/vendor ID, status/command, class/revision, header type, and header type word aliases.
- Endpoint function block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` defines generic unprefixed `cfg*` symbols for EPF0. It includes standard PCI header/BARs, MSI/MSI-X, PCIe core capabilities, AER, Resizable BAR-like capability offsets, power budget, DPA, secondary PCIe/lane equalization, ACS, ATS, PRI/page request, PASID, TPH requester, multicast, LTR, ARI, SR-IOV, and AMD GPUIOV vendor-specific mailbox/scheduling/framebuffer offsets. The chunk also preserves many commented-out `cfgBIF_CFG_DEV0_EPF0_*` aliases; those comments are documentation only and do not define API symbols.
- Endpoint function blocks `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` through `dev0_epf7`, and `nbio_nbif0_bif_cfg_dev1_epf0` through `dev1_epf2`, define prefixed `cfgBIF_CFG_DEV*_EPF*_0_*` symbols. These repeat subsets of the endpoint layout, with EPF1 carrying the richer ATS/PRI/PASID/TPH/MC/LTR/ARI/SR-IOV/GPUIOV-style surface and later EPFs carrying compact standard endpoint, MSI/MSI-X, SATA, AER, BAR, power/DPA, ACS, and ARI groups.
- The final visible block, `nbio_pcie0_bifplr0_cfgdecp`, starts `cfgBIFPLR0_0_*` bridge/root-port style symbols from PCI identity through AER/TLP prefix logs. Its enhanced capabilities continue after line 2429.

## Address Blocks In This Chunk

- Lines 26-76: `nbio_iohub_nb_nbcfg_nb_cfgdec`, 47 active register macros.
- Lines 77-125: `nbio_iohub_iommu_l2_iommul2cfg`, 45 active register macros.
- Lines 126-251: `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, 122 active register macros.
- Lines 252-377: `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, 122 active register macros.
- Lines 378-386 and 387-395: two small PCI dummy config blocks, 5 active macros each.
- Lines 396-901: `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, 251 active macros.
- Lines 902-1156: `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, 251 active macros.
- Lines 1157-1918: `dev0_epf2` through `dev0_epf7`, 123 active macros per block.
- Lines 1919-2074: `dev1_epf0`, 152 active macros.
- Lines 2075-2328: `dev1_epf1` and `dev1_epf2`, 123 active macros per block.
- Lines 2329-2429: start of `nbio_pcie0_bifplr0_cfgdecp`, 99 active macros in this chunk.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard:

1. The preprocessor checks `_nbio_7_0_OFFSET_HEADER`.
2. If not already defined, the guard macro and all visible register-offset constants are defined.
3. The closing `#endif` is outside this chunk, so this range cannot be compiled as a standalone header fragment.

The implied consumer flow is external: ASIC-specific AMDGPU/NBIO code includes this offset header, pairs these constants with field masks/defaults from sibling generated headers, and passes the symbols to PCI configuration or SOC15/NBIO register access paths.

## State Model

This chunk stores no mutable software state. It encodes hardware register-map state as constants:

- `cfg*` values are PCI configuration-space byte offsets, including byte-sized fields such as revision/prog-interface/class bytes, 16-bit capability/control fields, and 32-bit enhanced-capability registers.
- Repeated numeric values across blocks are intentional because each PCI function, root complex, or endpoint has its own config-space aperture with the same relative layout.
- Several different names intentionally share one offset inside a block when PCI layout aliases depend on register width or mode. MSI examples include `*_MSI_MSG_ADDR_HI` and `*_MSI_MSG_DATA` both at `0x00a8`, and `*_MSI_MASK_64` and `*_MSI_PENDING` both at `0x00b0` in endpoint blocks.
- DPA substate allocation fields are byte-spaced from `0x0260` through `0x0267`, so consumers must preserve field width rather than treating all offsets as naturally aligned 32-bit registers.
- EPF0 exposes unprefixed `cfg*` names, while neighboring blocks expose fully prefixed names. That asymmetry is part of the generated API and may be relied on by token-pasting code or legacy include users.

## Dependencies

- The header has no `#include` directives and depends only on C preprocessor semantics.
- Correct interpretation depends on sibling generated NBIO 7.0 headers, especially `nbio_7_0_sh_mask.h` for field shifts/masks and `nbio_7_0_default.h` for reset/default values where present.
- Runtime use depends on AMDGPU/NBIO PCI config and register access helpers outside this header. This chunk only supplies offsets; it does not select the bus/device/function, aperture, base address, access width, locking, or sequencing.
- Similar generated symbols exist in other ASIC/IP-version headers such as `nbio_6_1_offset.h`, `nbio_7_4_offset.h`, `nbio_2_3_offset.h`, and NBIF-specific offset headers. Consumers must include the header matching the selected hardware generation.
- Later lines in this same file introduce MMIO-style `mm*`, `_BASE_IDX`, and indirect `ix*` symbols. Those are not visible in this chunk except by cross-chunk continuation.

## Risks And Invariants

- Register-map fidelity is the main invariant. Changing a macro name, numeric offset, or address-block grouping can silently redirect hardware programming, PCI config probing, or capability parsing to the wrong register.
- Repeated offsets are not duplicate bugs by themselves. They usually represent repeated PCI config layouts across functions or legal aliases inside MSI, capability, and bridge windows.
- The generic unprefixed `cfg*` EPF0 API is collision-prone if included with other generated headers that define similarly generic names. The include model must avoid mixing incompatible generated offset headers in the same translation unit unless the original AMDGPU headers support it.
- Commented-out EPF0 prefixed aliases look like generated register definitions but are inactive. Mechanical parsers must distinguish active `#define` lines from `//#define` comments.
- Virtualization and isolation-sensitive capability groups are prominent: SR-IOV, GPUIOV, ATS, PASID, PRI/page request, ACS, MSI/MSI-X, MSI mapping, mailbox, reset, and VF framebuffer allocation offsets. Wrong offsets in these groups can affect VF enumeration, DMA isolation, interrupt routing, or host/guest communication.
- Power and link-management groups such as DPA, LTR, L1 PM substate, lane equalization, DPC/RP-PIO, and ESM are sequencing-sensitive in consumers, but this header does not encode any ordering or polling rules.
- Width matters. Several constants target byte or halfword config fields; using a 32-bit access where the hardware expects byte/word semantics can touch adjacent fields.

## Unresolved Cross-Chunk References

- The include guard closes at the end of the file, outside this chunk.
- The `nbio_pcie0_bifplr0_cfgdecp` block is split at the chunk boundary. Line 2429 ends at `cfgBIFPLR0_0_PCIE_TLP_PREFIX_LOG3`; line 2430 continues with `cfgBIFPLR0_0_PCIE_SECONDARY_ENH_CAP_LIST` and later PLR0 capabilities.
- Later chunks continue with additional PLR blocks, MMIO register offsets, `_BASE_IDX` companions, and indirect register namespaces. Those later definitions are needed to describe the complete NBIO 7.0 offset API.
- Field-level meanings, masks, reset values, valid access widths, and sequencing rules are outside this offset chunk and must be resolved through sibling generated headers plus AMDGPU/NBIO consumer code.
- The chunk does not reveal which generated constants are actively used by the driver versus retained for register-map completeness.


### chunk_c6208f9b77af_0002 lines 2430-4642

# Chunk Research: chunk_c6208f9b77af_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`
Line range: 2430-4642

## Scope

This chunk is the tail of the generated NBIO 7.0 register-offset header. It is C preprocessor data only: it defines symbolic register/config-space offsets and `_BASE_IDX` selectors, plus the final `#endif` for the header guard. There are no functions, structs, enums, inline helpers, or executable statements.

The range begins in the middle of the `cfgBIFPLR0_0` PCIe root-port config-space block, starting at PCIe secondary/link/lane capability offsets. It then defines complete repeated `cfgBIFPLR1_0` through `cfgBIFPLR6_0` PCIe root-port config blocks, debug-port registers, a large IOMMU L2 MMIO register map, NBIF/BIF/RCC/SYSHUB/GDC register groups, a small MSI-X table block, indirect SYSHUB registers, and the header close.

## APIs And Data Defined

- `cfgBIFPLR0_0_*` tail macros cover PCIe secondary enhanced capability, link control 3, lane error/equalization controls for lanes 0-15, ACS, multicast, L1 PM substate, DPC/root-port PIO logging, and ESM capability/status/control registers at byte offsets `0x0270` through `0x03ec`.
- `cfgBIFPLR1_0_*` through `cfgBIFPLR6_0_*` each define 169 PCI configuration-space offsets for root-port-like BIFPLR instances. Each repeated block includes standard PCI header fields, bridge window registers, interrupt/bridge controls, PMI, PCIe capability, MSI, SSID, MSI mapping, vendor-specific capability, VC resources, device serial number, AER, secondary PCIe capability, lane equalization, ACS, multicast, L1 PM substate, DPC/root-port PIO logs, and ESM registers.
- `mmport_[a-d]_{addr,data_lo,data_hi}` under `nbio_dbgu0_dbgudec` define four debug port address/data register triplets with `_BASE_IDX 1`.
- `mmIOMMU_*` and `mmSMI_*` under `nbio_iohub_iommu_l2mmio_l2mmiocfg` define the largest block in this chunk. It covers IOMMU device table, command/event/PPR/GA log bases, exclusion ranges, EFR/control/status, MSI capability and MSI address/data, MARC base/relocation/length ranges, command/event/PPR/GA buffer head/tail pointers, autoreply/overflow controls, counter configuration, counter bank locks, and counter/PASID/domain/device-id match/report registers for banks 0 and 1.
- `mmMM_INDEX`, `mmMM_DATA`, and `mmMM_INDEX_HI` define an NBIF PF/VF indirect MMIO window.
- `mmSYSHUB_*`, `mmPCIE_INDEX*`, and `mmPCIE_DATA*` define system decode and PCIe indirect-access windows, plus SBIOS/BIOS scratch registers, BIF interrupt controls, and GFX MMIO register CAM/remap controls.
- `mmRCC_*`, `mmEP_PCIE_*`, `mmDN_PCIE_*`, `mmPCIE_*`, and `mmLTR_*` define RCC strap, endpoint, downstream, downstream-port, config aperture, peer, requester ID, LTR, and arbitration/control registers. `mmRCC_IOV_FUNC_IDENTIFIER` is guarded by `#ifndef`, so this header only defines it when a prior include has not already supplied it.
- `mmBIF_*`, `mmBUS_CNTL`, `mmBX_*`, `mmINTERRUPT_*`, `mmBACO_CNTL`, `mmMEM_TYPE_CNTL`, `mmSMU_BIF_*`, `mmDOORBELL_*`, `mmHDP_*`, `mmGPU_HDP_*`, `mmREMAP_*`, and `mmMAILBOX_*` define BIF/NBIF control, reset, interrupt, doorbell, HDP flush/coherency, BACO, VDDGFX aperture, ring-buffer, GPUIOV, and mailbox offsets.
- `mmNGDC_*`, `mmSHUB_REGS_IF_CTL`, `mmATDMA_MISC_CNTL`, `mmS2A_MISC_CNTL`, and `mmGDC_PG_MISC_CNTL` define GDC/SHUB/doorbell-range and miscellaneous control registers.
- `mmGFXMSIX_*` defines three graphics MSI-X vectors, each with address low/high, message data, and control offsets, plus `mmGFXMSIX_PBA`.
- `ixSYSHUB_MMREG_IND_*` defines indirect SYSHUB register offsets for SOCCLK/SHUBCLK deep-sleep and QoS controls, clock-gating/idle/timer state, scratch and client masks, NIC400 function-modification registers, and bus-matrix issue settings.

## Control Flow

There is no runtime control flow in this chunk. The only conditional control is preprocessor-level: `mmRCC_IOV_FUNC_IDENTIFIER` and its `_BASE_IDX` are emitted only if `mmRCC_IOV_FUNC_IDENTIFIER` is not already defined before this point.

The implied consuming flow is compile-time:

1. AMDGPU/NBIO code includes this generated offset header with matching mask/shift headers.
2. Driver code references a `cfg*`, `mm*`, or `ix*` symbol directly, or constructs one through register-table/token-pasting helpers.
3. Register access helpers combine the numeric offset with the selected base aperture indicated by `_BASE_IDX`, or use an indirect index/data pair.
4. Runtime hardware reads/writes then affect PCIe config space, IOMMU state, NBIF/BIF/RCC controls, doorbells, HDP flushes, mailbox state, GDC/SYSHUB state, or MSI-X vector programming.

Because the file is a generated address map, wrong constants change hardware targets without changing C control flow.

## State And Data Effects

- This chunk has no mutable software state and performs no reads or writes by itself.
- `cfgBIFPLR*` constants address PCIe configuration-space state. Consumers can read identity/capability/status registers and program command, bridge windows, MSI, link controls, ACS/multicast, DPC, L1 PM substate, and error-reporting registers.
- IOMMU constants address security and translation-related state: device table base, command/event/PPR/GA queues, exclusion windows, MSI routing, status/error reporting, MARC windows, and performance counters/match filters.
- Indirect windows are stateful from the consumer's perspective. Index registers such as `mmMM_INDEX`, `mmMM_INDEX_HI`, `mmPCIE_INDEX`, `mmPCIE_INDEX2`, `mmSYSHUB_INDEX`, and `mmSYSHUB_INDEX_OVLP` select a target; paired data registers access that target. Ordering and serialization are required outside this header.
- `_BASE_IDX` values select different address-base tables. This chunk uses base indices 0, 1, 2, and 3; the same numeric offset can be valid in different bases for unrelated registers.
- Several duplicate numeric offsets are intentional because different address blocks and base indices reuse local offsets. PCI layout aliases also appear, for example `cfgBIFPLR*_MSI_MSG_ADDR_HI` and `cfgBIFPLR*_MSI_MSG_DATA` both at `0x00a8`.
- The final `#endif` closes the header guard opened before this chunk; this chunk is not a standalone include file.

## Dependencies

- Primary consumers are AMDGPU NBIO 7.0, PCIe, BIF/RCC, IOMMU, SR-IOV/GPUIOV, GDC/SYSHUB, doorbell, HDP flush, mailbox, interrupt, reset, and power-management code.
- Bit semantics depend on the matching NBIO 7.0 mask/shift headers and hardware-generated register database; this offset header supplies addresses only.
- Register access depends on AMDGPU helper APIs that understand `cfg*` PCI config offsets, `mm*` MMIO offsets plus `_BASE_IDX`, and `ix*` indirect SYSHUB offsets.
- The BIFPLR blocks depend on standard PCI/PCIe capability layout for header, bridge, MSI, AER, ACS, multicast, DPC, L1 PM substate, and lane equalization register interpretation.
- Neighbor chunks before line 2430 define the license, include guard, earlier address blocks, and the beginning of `cfgBIFPLR0_0`. There is no later chunk for this file because line 4642 is the file end.
- Any token-pasting register tables depend on exact macro names and instance numbering such as `cfgBIFPLR6_0_*`, `mmIOMMU_MMIO_COUNTER_BANK_1_CNT_3_1`, and `ixSYSHUB_MMREG_IND_NIC400_4_AMIB_0_FN_MOD`.

## Risks And Invariants

- Generated-map fidelity is the key invariant. Editing a literal or `_BASE_IDX` can silently redirect MMIO/config access to a different hardware register.
- Do not deduplicate by numeric offset alone. Offsets are local to address blocks and base indices, and some aliases are PCI-defined overlays.
- The six complete `cfgBIFPLR1_0` through `cfgBIFPLR6_0` blocks are highly regular. A consumer may assume identical layout across these instances, but the chunk begins with only the tail of `cfgBIFPLR0_0`, so chunk-local comparisons must account for the cross-chunk start.
- IOMMU counter registers switch base index by bank: bank 0 counters use `_BASE_IDX 2` with high offsets around `0xf2e0`-`0xf3ab`, while bank 1 counters use `_BASE_IDX 3` with low offsets around `0x0000`-`0x00cb`. Treating the numeric offset without the base index is unsafe.
- Access width matters. `cfgBIFPLR*` includes byte, word, and dword PCI config offsets; many `mm*` offsets are register-index units tied to AMDGPU access helpers rather than byte addresses.
- `mmRCC_IOV_FUNC_IDENTIFIER` being conditionally defined means include order can affect whether this file contributes that macro. Consumers should not rely on this header overriding an existing definition.
- BIF/RCC/HDP/doorbell/mailbox registers can affect reset state, interrupt delivery, coherency flushes, virtualization routing, and host/GPU communication. Incorrect writes have larger side effects than ordinary status reads.
- The closing `#endif` means any automated chunk extraction that omits earlier guard context cannot be compiled as-is.

## Unresolved Cross-Chunk References

- The source lines before 2430 contain the header prologue and the start of `cfgBIFPLR0_0`; this chunk only sees that block's extended-capability tail.
- Field masks, shifts, reset values, and access permissions for every register are outside this chunk.
- Actual call sites and helper semantics for `_BASE_IDX`, indexed `mm*` windows, and indirect `ixSYSHUB_MMREG_IND_*` registers are outside this chunk.
- The mapping from `_BASE_IDX` values 0-3 to concrete MMIO apertures is not visible here.
- The hardware meaning of reserved-looking names such as `mmNGDC_RESERVED_*`, `mmEP_PCIEP_RESERVED`, and several NIC400 function-modification registers requires neighboring generated headers or hardware documentation.

