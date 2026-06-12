# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f5c1edaf9e8a_0001: lines 1-2410
- chunk_78e3ecf8da5e_0002: lines 2411-4859
- chunk_eca07e60cb12_0003: lines 4860-7357
- chunk_1bb67fcd3587_0004: lines 7358-9787
- chunk_8a2f02c79b93_0005: lines 9788-12212
- chunk_e9da0a8980b9_0006: lines 12213-14630
- chunk_9f9e99c75992_0007: lines 14631-17038
- chunk_d2502952a4d9_0008: lines 17039-19469
- chunk_38cad87e273f_0009: lines 19470-21886
- chunk_86f3c417d544_0010: lines 21887-24233
- chunk_8b40321810f3_0011: lines 24234-26576
- chunk_a6da85621106_0012: lines 26577-28926
- chunk_6fc8ab39b37c_0013: lines 28927-31273
- chunk_07fc81dfe45a_0014: lines 31274-31871

## Synthesized Findings

### chunk_f5c1edaf9e8a_0001 lines 1-2410

# Chunk Research: chunk_f5c1edaf9e8a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 1-2410

## Scope

This chunk is the opening slice of the generated NBIO 7.2.0 register-offset header. It starts with the AMD MIT-style license, opens the `_nbio_7_2_0_OFFSET_HEADER` include guard, and defines PCI/PCIe configuration-space offset macros for NBIF root-complex, endpoint-function, and BIFPLR port register blocks.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. All visible address blocks declare `base address: 0x0`; the macro values are offsets within the relevant PCI/PCIe configuration block rather than full MMIO addresses.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named mostly as `cfgBIF_CFG_*` and `cfgBIFPLR*_*`.
- This chunk contains 2,345 visible `#define` lines: the include guard plus 2,344 register-offset constants.
- Unlike many SOC15 MMIO offset headers, the visible macros in this range do not have paired `*_BASE_IDX` constants. Consumers treat these as configuration-space offsets or feed them through NBIO/PCIe access helpers that supply the addressing context externally.
- Visible address blocks and coverage:
  - `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, lines 25-211: 185 `cfgBIF_CFG_DEV0_RC_*` root-complex offsets, from vendor/device/command/status through PCIe 16GT and margining lane status.
  - `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, lines 214-400: 185 `cfgBIF_CFG_DEV1_RC_*` root-complex offsets with the same shape as device 0.
  - `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, lines 403-755: 351 `cfgBIF_CFG_DEV0_EPF0_*` endpoint-function offsets, including BARs, MSI/MSI-X, PCIe capabilities, AER, SR-IOV/ARI/ATS/PASID/PRI/TPH, power-budgeting, atomic operation, reset-related ACS, and large GPU IOV vendor-specific regions.
  - `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, lines 758-1110: 351 `cfgBIF_CFG_DEV0_EPF1_*` endpoint-function offsets mirroring EPF0.
  - `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` through `EPF6`, lines 1113-2075: five 189-macro endpoint-function blocks. These share the standard PCI/PCIe capability set through TPH steering table entries but omit the larger GPU IOV tail present in EPF0/EPF1.
  - `nbio_pcie0_bifplr0_cfgdecp`, lines 2078-2351: 272 `cfgBIFPLR0_*` offsets for PCIe root-port/link-layer configuration, including bridge config registers, PCIe capabilities, AER, secondary PCIe capability, ACS, DLF, 16GT PHY controls, margining, CCIX, and ESM equalization controls.
  - `nbio_pcie0_bifplr1_cfgdecp`, lines 2354-2410: the first 55 `cfgBIFPLR1_*` offsets, from basic bridge config through `cfgBIFPLR1_MSI_CAP_LIST`. The rest of BIFPLR1 is outside this chunk.

Major visible register families include:

- Conventional PCI configuration header fields: vendor/device IDs, command/status, class/revision, cache/latency/header/BIST, BARs, ROM base, capability pointer, interrupt pin/line, bridge windows, and bridge control.
- Power management, MSI, MSI-X, SSID, and MSI-map capability offsets.
- PCIe capability and extended capability offsets: device/link/slot/root capability and control/status registers, VC resources, device serial number, AER status/mask/severity/logging, secondary PCIe capability, ACS, DLF, 16GT PHY, and lane margining controls.
- Endpoint-only extended features: SR-IOV, ARI, ATS, PASID, PRI, TPH requester controls and steering tables, power budgeting, atomic operations, reset controls, and GPU IOV vendor-specific scheduling/state areas.
- BIFPLR root-port features: root-port PIO error logging, ESM capability/control/status, CCIX capability/control/status, and lane equalization controls for 20GT and 25GT modes.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by other driver code to calculate register or configuration-space offsets.

The typical consuming flow is:

1. A C source file includes `nbio/nbio_7_2_0_offset.h` and often the matching `nbio/nbio_7_2_0_sh_mask.h`.
2. Code names a register offset macro directly, or token-pasting register helper macros expand a symbolic register name into one of these constants.
3. NBIO, SOC15, or PCIe-port access helpers combine the offset with the active hardware instance, base table, aperture, or configuration-space access path.
4. The resulting register access programs NBIO, PCIe root-port, endpoint-function, interrupt, doorbell, memory aperture, or link capability state.

Because this header is data-only, it influences control flow indirectly. An incorrect offset can cause later read/modify/write paths to inspect or program the wrong hardware register, which can change NBIO initialization, PCIe enumeration behavior, doorbell setup, SR-IOV configuration, AER/error handling, or link training support.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define the address map used by consumers to access NBIO and PCIe configuration state.
- State affected by consumers includes PCI command/status bits, BARs and bridge windows, interrupt routing, power-management state, MSI/MSI-X message configuration, PCIe link/device/root controls, AER status and logs, ACS policy, SR-IOV/ARI/ATS/PASID/PRI/TPH controls, GPU IOV scheduling registers, lane equalization/margining data, CCIX/ESM status, and root-port PIO exception logs.
- Duplicate numeric offsets are sometimes intentional aliases based on PCI capability layout. Examples visible in this chunk include MSI address/data overlays such as `*_MSI_MSG_ADDR_HI` and `*_MSI_MSG_DATA` both using `0x00a8`, plus endpoint MSI mask/pending aliases at `0x00ac` and `0x00b0`.
- The root-complex, endpoint-function, and BIFPLR blocks reuse many offset values under different macro prefixes. The prefix selects the logical device/function/port block; the numeric offset alone is not enough to identify the target.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header with `nbio_7_2_0_sh_mask.h` and uses NBIO register definitions for revision ID, memory access, doorbell aperture/ranges, interrupt control, HDP remapping, and related NBIO setup.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` includes this header as part of DCN 3.0.1 resource setup.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header as part of DCN 3.1 resource setup.
- The matching field-definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`; it supplies `__SHIFT` and `_MASK` constants for fields in the registers whose offsets are defined here.
- Register access depends on AMDGPU/SOC15 helper macros and NBIO-specific accessors such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `REG_SET_FIELD`.
- Neighbor generated NBIO headers such as `nbio_7_0_offset.h`, `nbio_7_4_offset.h`, `nbio_7_7_0_offset.h`, `nbio_7_9_0_offset.h`, and `nbio_7_11_0_offset.h` define related ASIC register maps. Similar names across versions must not be assumed interchangeable.

## Risks And Invariants

- The primary invariant is exact generated-register-map fidelity. Numeric offsets, prefixes, and suffix spelling are part of the driver API.
- This file is generated-style hardware description data; manual edits are high risk because wrong values can compile cleanly while targeting the wrong PCI configuration register.
- Macro names are consumed directly and may also be formed by token-pasting helpers. Renaming or normalizing prefixes such as `cfgBIF_CFG_DEV0_EPF0_*` or `cfgBIFPLR0_*` can break compilation.
- Repeated offsets across blocks are expected. A duplicate-offset scanner must scope checks by address block and must account for legal overlays inside MSI/MSI-X and PCI capability layouts.
- EPF0 and EPF1 have a longer GPU IOV vendor-specific tail than EPF2-EPF6 in this chunk. Treating all endpoint-function blocks as structurally identical would lose real ASIC differences.
- The chunk opens the include guard but does not close it. The full header continues well past line 2410, so this requested range is not a standalone compilable header slice.
- The range ends in the middle of `nbio_pcie0_bifplr1_cfgdecp`; chunk-local completeness checks will falsely report a truncated BIFPLR1 block unless they account for the next chunk.
- All visible address block comments list base address `0x0`, but that does not mean all registers share one global physical base. Consumers provide the block context through configuration-space or SOC15/NBIO access paths.

## Unresolved Cross-Chunk References

- Lines after 2410 contain the remainder of `cfgBIFPLR1_*`, later `cfgBIFPLR2` through `cfgBIFPLR6` blocks, additional NBIF/RCC/GDC/SYSHUB/misc/RAS/SION/register-block sections, higher-base remapped address blocks, and the closing `#endif`.
- The chunk stops at `cfgBIFPLR1_MSI_CAP_LIST`; the corresponding MSI control/address/data, SSID, MSI-map, PCIe extended capabilities, AER, secondary PCIe, ACS, DLF, margining, CCIX, and ESM definitions for BIFPLR1 are outside this range.
- Field-level semantics require `nbio_7_2_0_sh_mask.h`; this offset chunk cannot determine bit meanings, read/write permissions, reset values, or side effects by itself.
- Absolute address formation depends on AMDGPU SOC15/NBIO base tables and access macros outside this header.
- The generator input or hardware register database for NBIO 7.2.0 is not present in the chunk, so the authoritative reason for gaps, aliases, and per-function block differences remains external.


### chunk_78e3ecf8da5e_0002 lines 2411-4859

# Chunk Research: chunk_78e3ecf8da5e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 2411-4859

## Scope

This chunk is a generated AMD NBIO 7.2.0 register-offset header segment. It contains only preprocessor constants: 2,365 `#define` entries in the requested range. There are no functions, structs, enums, executable statements, initialization routines, or direct control-flow constructs.

The range starts inside the `nbio_pcie0_bifplr1_cfgdecp` address block that begins before this chunk, then completes the `cfgBIFPLR1` PCI/PCIe configuration-space offset map and repeats the same BIFPLR layout for `cfgBIFPLR2` through `cfgBIFPLR6`. It then defines several NBIF/BIF/RCC/GDC MMIO-style register offset blocks, ending inside the `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` root-complex PCI config-space map at `regBIF_CFG_DEV0_RC0_SECONDARY_STATUS_BASE_IDX`.

## APIs And Exported Surface

The exported API is a macro namespace for register-address selection. Consumers include this header and use these constants with AMDGPU register access helpers, usually alongside sibling `*_sh_mask.h` headers that describe bit positions.

The two main macro forms are:

- `cfg*` constants, such as `cfgBIFPLR1_MSI_MSG_CNTL`, which encode PCI/PCIe configuration-space offsets without a visible `_BASE_IDX` companion in this range.
- `reg*` constants, such as `regGDC0_NBIF_GFX_DOORBELL_STATUS`, paired with `reg*_BASE_IDX` constants that select the register base/index aperture used by the driver register access layer.

Visible `cfgBIFPLR1` through `cfgBIFPLR6` families cover repeated PCIe port/root-port style configuration maps:

- Standard PCI header and bridge fields: vendor/device IDs, command/status, class/revision, bus numbers, I/O and memory window limits, ROM base, interrupt fields, and bridge control.
- PCI power-management and MSI/MSI-map capability offsets.
- PCIe base capability offsets: device, link, slot, root, and capability-2/link-2/slot-2 registers.
- Extended PCIe capability offsets: vendor-specific, VC, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substates, DPC/RP PIO, ESM, data-link feature, 16GT PHY, lane equalization, lane margining, CCIX, and CCIX transfer registers.

Visible `reg*` blocks expose lower-level NBIF/BIF/RCC/GDC register offsets:

- `regBIF_BX_PF0_*` and `regBIF_BX0_*` define PF/system decoder registers for indirect MMIO/RSMU/PCIe index-data access, BIOS scratch registers, interrupt controls, MMIO register CAM/remap registers, BME/atomic error status, doorbell aperture controls, HDP coherency flush/invalidate controls, transaction-pending status, address LUT controls, and BIF ring-buffer registers.
- `regRCC_STRAP0_*` defines RCC strap offsets for BIF-wide, port, and endpoint-function strap registers.
- `regRCC_DEV0_*` defines endpoint/downstream/device RCC control/status and error-reporting offsets, including config write-enable controls, interrupt controls, reset/status registers, hotplug status, port-indexing controls, and GFX MSI-X table/PBA offsets.
- `regGDC0_*`, `regOBFF_*`, and `regHST_*` define GDC, syshub clock, OBFF emulation, host-clock, doorbell-range, ATDMA, SDP, and DPM counter/control offsets.
- `regGDCSOC_*`, `regGDCSHUB_*`, and `regGDCNIC_*` define GDC RAS central/leaf error response, control, and status offsets.
- `regSHUB_*` defines SHUB/GDC reset-control offsets.
- `regBIF_CFG_DEV0_RC0_*` begins a root-complex PCI config-space map and includes the standard header through secondary-status offsets in this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows hardware address layout:

1. Continue `cfgBIFPLR1` from MSI/SSID and extended PCIe capabilities through CCIX transfer offsets.
2. Define full, mechanically repeated `cfgBIFPLR2` through `cfgBIFPLR6` PCIe configuration offset maps.
3. Switch to NBIF/BIF PF and system-decoder register blocks, then RCC strap, endpoint, downstream, device, and MSI-X blocks.
4. Switch to GDC, syshub, GDC RAS, and GDC reset address blocks.
5. Start the `regBIF_CFG_DEV0_RC0` root-complex config-space block and stop mid-map at `SECONDARY_STATUS`.

All behavior comes from external C code that uses these offsets to read, write, or compose register accesses.

## State And Data Model

This chunk models hardware state indirectly. It does not create or mutate software state. Each macro names an address or config-space offset where hardware or firmware maintains state.

Important state domains represented here include:

- PCIe configuration and capability state for multiple BIFPLR instances, including link/device/slot/root status, power-management state, MSI routing, AER status/logging, DPC/RP PIO error state, L1 PM substate controls, lane equalization, lane margining, 16GT PHY state, ESM, and CCIX state.
- NBIF/BIF access-path state, including index/data apertures, BIOS scratch communication fields, interrupt controls, MMIO CAM/remap windows, memory-type/address LUT controls, and ring-buffer pointers.
- Doorbell and HDP coherency state, including doorbell aperture selection/ranges and flush/invalidate request/done registers.
- RCC strap and endpoint/device state, including strap-derived configuration, hotplug, interrupt, error-reporting, reset/status, and MSI-X vector table/PBA state.
- GDC/syshub clock and reset state, including SDP controls, SHUB clock DPM counters/weights, host-clock controls, OBFF emulation, RAS leaf/central status, and reset controls.

`_BASE_IDX` values are part of the data model for `reg*` consumers. This chunk shows base indices `0`, `1`, `2`, `3`, and `5`, implying multiple register aperture classes even when the local offset is small or repeated.

## Dependencies

This chunk depends on file-level context outside the requested range:

- The include guard, generated-file disclaimer, and any surrounding file comments are outside this chunk.
- The beginning of `nbio_pcie0_bifplr1_cfgdecp` is before line 2411.
- The rest of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` continues after line 4859.
- Field-level shift/mask definitions are not present here; consumers need the matching NBIO 7.2.0 `*_sh_mask.h` headers to safely update individual bits.
- Register access semantics come from AMDGPU driver helpers and AMD hardware specifications. This header only supplies numeric offsets and base-index selectors.

There are no local includes, function calls, type references, or compile-time conditionals in this chunk.

## Risks And Review Notes

- This is generated hardware metadata. Manual edits are high risk because a wrong offset or `_BASE_IDX` can direct a read/write to the wrong PCI config register, MMIO aperture, doorbell control, reset register, or RAS status register.
- The repeated `cfgBIFPLR1` through `cfgBIFPLR6` maps are pattern-heavy. They are easy to audit mechanically, but a single drifted offset in one instance could affect only one PCIe port and be difficult to catch with broad testing.
- Several names intentionally alias the same offset, for example MSI data/address variants and control/status pairs that share dword offsets. Consumers must combine these offsets with correct field masks and access widths.
- Operationally sensitive registers are present: reset controls, link controls/status, AER/DPC/RAS error controls, HDP flush/invalidate controls, doorbell apertures, MSI-X vector controls, and config write-enable controls. Incorrect writes can affect device enumeration, interrupt delivery, memory coherency, or link stability.
- `_BASE_IDX` is as important as the offset for `reg*` macros. Reusing a local offset with the wrong base index would silently target a different register space.
- The root-complex `regBIF_CFG_DEV0_RC0_*` block uses dword-style offsets such as `0x0007` for both `IO_BASE_LIMIT` and `SECONDARY_STATUS`; this is normal for packed PCI config registers but increases the risk of incorrect access width or field selection by consumers.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of `nbio_pcie0_bifplr1_cfgdecp`, including `cfgBIFPLR1_VENDOR_ID` through `cfgBIFPLR1_MSI_CAP_LIST`; this chunk begins at `cfgBIFPLR1_MSI_MSG_CNTL`.
- Previous chunk: contains the preceding `cfgBIFPLR0` map, useful for comparing the repeated BIFPLR pattern against `cfgBIFPLR1` through `cfgBIFPLR6`.
- Next chunk: continues `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` starting with `regBIF_CFG_DEV0_RC0_MEM_BASE_LIMIT` and the rest of the root-complex PCI/PCIe capability map.
- Sibling shift/mask chunks: needed to determine field widths, write-one-to-clear status bits, read-only status fields, and control-bit packing for the offsets named here.
- External AMDGPU source files: required to identify which of these offsets are actively used by runtime code versus generated but unused register definitions.


### chunk_eca07e60cb12_0003 lines 4860-7357

# Chunk Research: chunk_eca07e60cb12_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 4860-7357

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 register-offset header. It contains C preprocessor constants for AMD NBIO/NBIF/BIF/RCC PCIe-related registers and their paired `*_BASE_IDX` address-segment selectors.

The range is data-only header content. It has no structs, functions, inline helpers, enums, executable statements, include guard boundaries, or runtime logic. It starts inside the `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` register block, at `regBIF_CFG_DEV0_RC0_MEM_BASE_LIMIT`, and ends inside `nbio_nbif0_bif_misc_bif_misc_regblk`, at `regBIFC_GSI_CNTL_BASE_IDX`.

Visible complete and partial address blocks include:

- Partial `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, base `0x10100000`: 168 visible Dev0 PCIe root-complex config-space dword-offset macros from memory/window registers through PCIe lane margining status.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, base `0x10101000`: 185 Dev1 root-complex config registers.
- `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, base `0x10102000`: 185 Dev2 root-complex config registers.
- BIF/BX system and PF windows at base `0x10120000`: indexed MMIO registers, scratch/doorbell-style registers, bus-number decoding, GFX MMIO aperture/CAM controls, BME status/control, virtual function controls, FLR controls, and mailbox registers.
- RCC strap and port-control blocks for BIFDEC1 at base `0x10120000`: `RCC_STRAP1`, `RCC_EP_DEV0_1`, `RCC_DWN_DEV0_1`, `RCC_DWNP_DEV0_1`, and `RCC_DEV0_1`.
- Internal RCC strap block at base `0x10100000`: a large repeated strap register group for ports/devices/functions, including Dev0/Dev1/Dev2 port straps and EPF straps.
- RCCPORTDEC blocks for Dev0, Dev1, and Dev2 at bases `0x10131000`, `0x10131200`, and `0x10131400`: each has common RCC, endpoint, downstream, and downstream-port register subsets.
- Partial NBIF miscellaneous block at base `0x10100000`: NBIF strap BIOS control, interrupt-line control, BIFC misc/control/error/performance/DMA-attribute registers through `regBIFC_GSI_CNTL`.

## APIs And Data Defined

- The chunk defines 2,398 preprocessor macros: 1,199 register-offset macros and 1,199 paired `*_BASE_IDX` macros.
- All visible `*_BASE_IDX` definitions use value `5`, meaning consumers must combine these offsets with base segment index 5 in the generated NBIO base-address table.
- Public macro names use the generated `reg...` convention, for example `regBIF_CFG_DEV1_RC0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `regBIF_BX1_PCIE_INDEX`, `regRCC_STRAP2_RCC_DEV1_PORT_STRAP0`, `regRCC_EP_DEV2_EP_PCIE_CNTL`, and `regBIFC_DMA_ATTR_OVERRIDE_DEV2_F6_F7`.
- Numeric values are register offsets or encoded generated offsets. The root-complex config blocks use compact dword offsets such as `0x0008`, `0x001a`, and `0x00ec`; BIF/BX, RCC, and BIFC blocks use larger offsets such as `0x8800`, `0x8d4a`, `0xc548`, and `0xe829`.
- Several macro names intentionally share the same numeric offset because they refer to subfields or aliased PCI config dwords. Examples visible in this chunk include device control/status sharing `0x0018`, link control/status sharing `0x001a`, MSI address/data aliases, DPA substate allocation aliases, and equalization or lane-status pairs packed into common dwords.
- Dev1 and Dev2 root-complex config definitions mirror the Dev0 shape: standard PCI/PCIe capability registers, MSI and MSI map capabilities, vendor-specific and VC enhanced capability registers, AER registers, secondary PCIe capability, link/lane equalization, lane margining, ACS, ARI, PASID, ATS, PRI, TPH requestor, DPC, and L1 PM substates.
- RCC endpoint and downstream blocks expose per-port PCIe controls such as scratch, main control, interrupt control/status, RX/TX controls, bus/config controls, LTR controls, strap registers, DPA capability/control/allocation, PME control, requester ID, error control, link-speed control, and link-control fields.

## Control Flow

There is no runtime control flow in this chunk. It affects the driver only when included by C sources that token-paste or directly reference these macros to build register addresses.

The typical consuming flow is:

1. An AMD GPU NBIO or display resource source includes `nbio/nbio_7_2_0_offset.h` with the matching mask/shift header.
2. Register access macros or tables reference a symbolic register name and its `reg..._BASE_IDX` companion.
3. The driver combines the offset with the base address selected by base index `5`.
4. MMIO or config-space helper code reads, writes, or updates the resulting hardware register.

Because this file is a generated offset contract, control-flow impact is indirect but high leverage. An incorrect constant can make later initialization, PCIe link management, error handling, interrupt routing, DMA attribute programming, or performance counter code operate on the wrong hardware address while the C code still compiles.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state locations for NBIO/NBIF PCIe root-complex config space, BIF/BX routing windows, RCC strap/configuration registers, endpoint/downstream-port controls, and BIFC misc/interrupt/DMA/performance registers.
- Consumer-visible hardware state includes PCI command/status and bridge windows, PCIe capabilities and link status, MSI and AER state, ACS/ARI/PASID/ATS/PRI/TPH/DPC/L1 PM capabilities, lane equalization/margining state, RCC straps, port link controls, requester ID restore, LTR controls, PME and DPA controls, BME/error logs, DMA attribute overrides, host arbitration, and GSI control.
- The paired base-index macros are part of the address data. In this chunk, the invariant is simple: every visible register macro has a visible `*_BASE_IDX` companion with value `5`.
- Shared offsets are meaningful packed-register aliases, not mutable state duplication by this header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_offset.h` for NBIO 7.2 register access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` also include this NBIO offset header.
- The matching bitfield header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`; this chunk supplies offsets only, while field masks and shifts live there.
- Absolute addresses depend on the generated NBIO base-address data and register-access macros used by AMDGPU/DC code. This chunk only supplies offsets and base segment indices.
- Neighbor ASIC headers such as `nbio_7_7_0_offset.h`, `nbio_7_9_0_offset.h`, and `nbif_6_3_1_offset.h` contain similar generated maps, but NBIO 7.2.0 consumers must use this file's exact names and values.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. Changing a numeric offset, base index, device instance, or prefix can silently redirect MMIO/config accesses.
- Offset and base-index macros must remain paired. In this chunk, the visible pair count is balanced, but the file range itself is not a standalone header and starts/ends inside larger address blocks.
- All visible base indices are `5`; a stray value would likely select the wrong NBIO segment even if the offset is correct.
- Token-pasting consumers require exact macro spelling. Renaming `regRCC_EP_DEV0_2_...` to match a visually similar Dev1/Dev2 pattern, or changing `_1` versus `_2` placement, can break compilation or target another port.
- Duplicate offsets are expected for PCI config dword aliases and packed fields. Automated duplicate-offset checks must account for aliases such as command/status, control/status, DPA allocations, lane equalization, and lane margining status macros.
- The Dev0/Dev1/Dev2 and BIFDEC1/RCCPORTDEC blocks are highly repetitive. Copy/paste or generator errors may be hard to spot because the shape compiles even when an instance number or base address is wrong.
- Register semantics cannot be inferred completely from offset names. Access width, write-one-to-clear behavior, strap timing, reset domain, and field meanings require the mask/shift header and hardware documentation.

## Unresolved Cross-Chunk References

- Lines before 4860 contain the start of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, including the address-block comment, base address, and earlier Dev0 root-complex config registers from vendor/device ID through I/O base/secondary status.
- Lines after 7357 continue `nbio_nbif0_bif_misc_bif_misc_regblk` with additional BIFC/NBIF miscellaneous registers beyond `regBIFC_GSI_CNTL`.
- The file's include guard, license, early `cfg...` config-space byte-offset macros, later endpoint/function config blocks, and closing `#endif` are outside this range.
- The matching `nbio_7_2_0_sh_mask.h` field definitions are outside this chunk, so bit-level behavior is unresolved here.
- The actual read/write call sites and initialization sequences in `nbio_v7_2.c` and DC resource files are outside this chunk; this report only identifies the offset API they consume.


### chunk_1bb67fcd3587_0004 lines 7358-9787

# Chunk Research: chunk_1bb67fcd3587_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 7358-9787

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register-offset header slice. It contains C preprocessor constants only: no functions, structs, enums, conditionals, storage, or executable statements are defined in this range.

The API surface is `#define reg... <offset>` macros plus one `#define reg..._BASE_IDX 5` companion for every visible register macro. The requested span contains 2,402 `reg*` macro lines: 1,201 register-offset names and 1,201 matching base-index names. All visible base-index values are `5`.

The range starts in the middle of a previous address block at `regBIFC_PCIEFUNC_CNTL` and then covers whole or partial blocks for NBIF reset, RAS, SION, and PCIe configuration space for device 0 endpoint functions EPF0 through part of EPF3.

## APIs And Data Defined

The exported compile-time namespace maps AMDGPU/NBIO symbolic register names to register offsets. Consumers normally combine these offsets and `*_BASE_IDX` values with SOC15/NBIO register helpers and sibling shift/mask definitions.

Visible address-block regions:

- Lines 7358-7521 continue the prior block, with 81 register offsets from `regBIFC_PCIEFUNC_CNTL` at `0xe82a` through `regBIFC_EARLY_WAKEUP_CNTL` at `0xe8d2`. This tail covers BIFC PCIe function control, PASID check/status, SDP controls, ATHUB activity, BIFC performance counters, NBIF program/slave/power-gating controls, SMN master controls, sel-fring controls, GMI WRR weights, power-break request, atomic/PASID/DMA error logs, OBFF/urgent interrupt/endpoint pending controls, virtual-wire controls, LCLK clock/deep-sleep controls, SHUB timeout detection, SDP/SST pool-credit allocations, hysteresis, BDF controls, and early wakeup.
- Lines 7522-7710 define `nbio_nbif0_bif_rst_bif_rst_regblk` at base address `0x10100000`, with 93 register offsets from `regHARD_RST_CTRL` at `0xe000` through `regBIF_PORT2_DSTATE_VALUE` at `0xe232`. This block covers global/self reset controls, graphics/VPU reset, reset miscellaneous controls, FLR reset controls for DEV0/DEV1/DEV2 PF0-PF7, reset/power/D-state interrupt status and masks, PF FLR reset trigger, per-function D-state values, D3hot-to-D0 reset controls, and per-port D-state values.
- Lines 7712-7738 define `nbio_nbif0_bif_ras_bif_ras_regblk` at base address `0x10100000`, with 12 register offsets from `regBIFL_RAS_CENTRAL_CNTL` at `0xe400` through `regBIFL_RAS_VWR_FROM_IOHUB` at `0xe7ff`. This is the BIF RAS control/status surface, including central status/control, four leaf control/status pairs, RAS interrupt handling control, and virtual-wire reporting from IOHUB.
- Lines 7740-7866 define `nbio_nbif0_nbif_sion_SIONDEC` at base address `0x10100000`, with 62 register offsets from `regSION_CL0_RdRsp_BurstTarget_REG0` at `0xe900` through `regSION_CNTL_REG1` at `0xe93d`. The block is a regular SION fabric/QoS map for client groups `CL0`, `CL1`, and `CL2`, including read/write response and request burst targets, time slots, request/data/read-response/write-response pool-credit allocation, plus global `SION_CNTL_REG0/1`.
- Lines 7868-8572 define `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` at base address `0x10140000`, with 351 register offsets from `regBIF_CFG_DEV0_EPF0_0_VENDOR_ID` at `0x10000` through `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW8` at `0x1019c`. This is the largest visible PCIe config-space endpoint-function block and includes conventional PCI header registers, power management, PCIe capabilities, MSI/MSI-X, vendor-specific capability, VC, device serial number, AER, BAR and power-budget capabilities, DPA, secondary PCIe, lane equalization, ATS/PRI/PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16GT PHY/link/lane controls, lane margining, VF resizable BARs, and GPUIOV scheduling/mailbox/framebuffer allocation registers.
- Lines 8574-9278 define `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` at base address `0x10141000`, with 351 register offsets from `regBIF_CFG_DEV0_EPF1_0_VENDOR_ID` at `0x10400` through `regBIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW8` at `0x1059c`. Its register set mirrors EPF0 with an offset window shifted by `0x400`.
- Lines 9280-9660 define `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` at base address `0x10142000`, with 189 register offsets from `regBIF_CFG_DEV0_EPF2_0_VENDOR_ID` at `0x10800` through `regBIF_CFG_DEV0_EPF2_0_PCIE_TPH_ST_TABLE_63` at `0x108fe`. This endpoint-function block has the standard PCI header, PM/PCIe/MSI/MSI-X, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, TPH requester, and TPH steering table macros visible here, but lacks the later GPUIOV/16GT/lane-margining/VF-resize surface visible for EPF0/EPF1 in this chunk.
- Lines 9662-9787 start `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` at base address `0x10143000`, with 62 register offsets from `regBIF_CFG_DEV0_EPF3_0_VENDOR_ID` at `0x10c00` through `regBIF_CFG_DEV0_EPF3_0_MSIX_MSG_CNTL` at `0x10c30`. The chunk cuts this block shortly after the MSI-X capability header.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish a BIFC/NBIF miscellaneous control and status block that began before line 7358.
2. Emit NBIF reset and D-state control offsets.
3. Emit BIF RAS offsets.
4. Emit SION client/QoS offsets.
5. Emit PCIe configuration-space offsets for DEV0 EPF0, then EPF1, then EPF2, then the beginning of EPF3.

Any runtime sequencing, such as reset handling, FLR handling, PCIe capability programming, error reporting, virtualization setup, or register polling, lives in C consumers outside this header. This file only supplies numeric offsets and base indices.

## State And Data Effects

This header slice has no direct state effects. It does not read or write MMIO, access SMN, allocate memory, mutate driver objects, take locks, or issue barriers.

The constants indirectly identify hardware state surfaces. If used by driver code, they can address reset controls, D-state tracking, RAS status, fabric credit/QoS settings, PCIe config capability registers, AER logs, MSI/MSI-X controls, SR-IOV/GPUIOV virtualization controls, PASID/ATS/PRI-related capabilities, and PCIe link/lane training features.

Several symbolic names intentionally share the same offset because they represent different fields within the same 32-bit register. Examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, MSI address/data/mask variants, DPA status/control, ACS/PASID/ARI cap/control pairs, lane equalization pairs, lane margining control/status pairs, and many TPH steering-table pairs. Consumers must apply the appropriate bit masks and shifts from the companion `nbio_7_2_0_sh_mask.h` header when touching a field.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_offset.h` and is the primary NBIO 7.2 C consumer.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` also include this offset header for display resource code paths on ASICs using this NBIO version.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h` is the sibling field-definition header for masks/shifts that interpret the offsets defined here.
- Higher-level register access is expected to use AMDGPU/SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and field helper macros from surrounding AMDGPU headers. This chunk itself invokes none of them.
- Neighbor generated NBIO offset headers such as `nbio_7_7_0_offset.h` and `nbio_7_9_0_offset.h` contain similar register families, but their base-index values and visible register sets can differ. This file is the NBIO 7.2.0 contract.

## Risks And Invariants

- Every visible register offset has a matching `*_BASE_IDX` macro, and every visible base index is `5`. A missing or changed base index would break SOC15-style register resolution even if the offset number still compiled.
- The chunk starts and ends mid-block. Lines 7358-7521 need the previous chunk for the owning address-block comment, and the EPF3 config block continues after line 9787.
- EPF0 and EPF1 are structurally symmetric in this span and appear offset by `0x400`. Generated drift between corresponding EPF0/EPF1 names could silently misaddress virtualization, PCIe capability, or lane-training registers.
- EPF2 is intentionally smaller in this visible span than EPF0/EPF1. Consumers must not assume GPUIOV, SR-IOV, 16GT, lane-margining, or VF-resize macros exist for every endpoint function just because they exist for EPF0/EPF1.
- Many PCI config macros alias the same offset. Treating aliases as separate registers instead of separate fields can cause read-modify-write bugs or clobber unrelated fields.
- Reset, FLR, D3hot-to-D0, interrupt status, RAS status, AER status, MSI/MSI-X, and mailbox/status-style registers may have side effects or write-one-to-clear semantics defined by hardware, not by this offset header. Offset availability does not imply that arbitrary writes are safe.
- The BIFC, RAS, SION, and PCIe config names are generated hardware ABI. Renaming or normalizing capitalization, endpoint prefixes, client indexes, or GPUIOV schedule suffixes would break consumers that include these exact macro names.
- Cross-generation comparison is risky: NBIO 7.9.0, for example, uses different base-index values for similar-looking registers. Same symbolic suffixes across ASIC versions are not interchangeable.

## Unresolved Cross-Chunk References

- The address-block comment and earlier registers for the block containing lines 7358-7521 are before this chunk. The previous chunk is needed to name that block and assess its full register range.
- The EPF3 PCIe configuration block continues after line 9787, including the remaining MSI-X registers and later PCIe capability/AER/BAR/TPH or virtualization-related entries if generated for this function.
- Field meanings, bit positions, access types, and side-effect rules are not present in this offset header and must be resolved through `nbio_7_2_0_sh_mask.h` plus hardware metadata or driver code.
- Runtime users in `nbio_v7_2.c` and DC resource files determine which of these offsets are actively read or written; this chunk does not reveal those call paths.
- The complete generated file is needed to compare all NBIF blocks and all endpoint functions for full symmetry, missing functions, or intentional ASIC-specific omissions.


### chunk_8a2f02c79b93_0005 lines 9788-12212

# Chunk Research: chunk_8a2f02c79b93_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 9788-12212

## Scope

This chunk is a generated AMD NBIO 7.2.0 register-offset header slice. It contains only preprocessor `#define` constants and address-block comments for BIF/PCIe configuration-space registers. There are no C functions, structs, enums, includes, conditionals, or executable statements in this line range.

The chunk starts in the middle of the `DEV0_EPF3` endpoint-function block at `regBIF_CFG_DEV0_EPF3_0_MSIX_TABLE` and continues through:

- The tail of `DEV0_EPF3`, from MSI-X table/PBA through PCIe vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, and TPH requester/ST table offsets.
- Complete `DEV0_EPF4`, `DEV0_EPF5`, `DEV0_EPF6`, and `DEV0_EPF7` address blocks.
- Complete `DEV1_EPF0` address block.
- The beginning of `DEV1_EPF1`, ending at `regBIF_CFG_DEV1_EPF1_0_PCIE_CAP`.

Visible address-block comments in this chunk identify these MMIO/config blocks:

- `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, base address `0x10144000`, macros beginning at offset `0x11000`.
- `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, base address `0x10145000`, macros beginning at offset `0x11400`.
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, base address `0x10146000`, macros beginning at offset `0x11800`.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, base address `0x10147000`, macros beginning at offset `0x11c00`.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, base address `0x10148000`, macros beginning at offset `0x12000`.
- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base address `0x10149000`, macros beginning at offset `0x12400`.

All visible `_BASE_IDX` macros in this chunk are constant `5`, matching the register aperture/index used by these NBIO BIF configuration offsets.

## APIs and Data Surface

The public surface is a large set of C preprocessor symbols consumed by AMDGPU/NBIO code and register-access helper macros elsewhere in the driver tree. Each register symbol has the form:

- `regBIF_CFG_DEV<N>_EPF<M>_0_<REGISTER_NAME>`: register offset value.
- `regBIF_CFG_DEV<N>_EPF<M>_0_<REGISTER_NAME>_BASE_IDX`: register base-index selector, always `5` in this slice.

The macros model PCI configuration and PCIe extended capability registers for endpoint functions:

- Standard PCI config header fields: vendor/device ID, command/status, revision/class, cache line/latency/header/BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, and latency/grant fields.
- Vendor, PM, PCIe, MSI, and MSI-X capabilities.
- PCIe vendor-specific capability and AER registers: uncorrectable/correctable status and masks, severity, AER control, header logs, and TLP prefix logs.
- BAR enhanced capability registers for BAR1 through BAR6.
- Power Budgeting and Dynamic Power Allocation registers.
- ACS, PASID, ARI, and TPH requester capability/register offsets.
- TPH ST table entries `0` through `63`, where pairs of table entries often share the same dword offset.

`DEV1_EPF0` has a larger visible surface than the `DEV0_EPF4` through `DEV0_EPF7` blocks. In addition to the common endpoint-function register set, it includes:

- PCIe VC extended capability and VC0/VC1 resource registers at offsets around `0x12044`.
- Secondary PCIe extended capability, link control 3, and lane error/equalization controls at offsets around `0x1209c`.
- LTR capability at offsets around `0x120c8`.
- DLF and 16GT PHY capability/status/control/parity/equalization registers at offsets around `0x12100`.
- PCIe lane margining capability and per-lane margining control/status registers for lanes `0` through `15`, ending at offset `0x12121`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of this header exposes constants to translation units that include it. Any functional behavior comes from external register accessor code that selects a macro and its `_BASE_IDX` companion to calculate or route MMIO/register-space accesses.

The only structural flow is generated ordering:

1. Continue the previous `DEV0_EPF3` address block.
2. Emit sequential endpoint-function blocks for `DEV0_EPF4` through `DEV0_EPF7`, each separated by an `addressBlock` comment and a base-address comment.
3. Emit `DEV1_EPF0`, which extends beyond the common endpoint block into VC, secondary PCIe, DLF, 16GT PHY, and margining capability offsets.
4. Begin `DEV1_EPF1` and stop mid-capability list.

## State and Layout

The state represented here is static hardware register layout, not mutable software state. Macro names encode the device/function namespace, and macro values encode the dword-style register offset used by AMD register access infrastructure.

Important layout traits visible in this chunk:

- Endpoint-function blocks advance in regular `0x400` macro-offset steps: `DEV0_EPF4` starts at `0x11000`, `DEV0_EPF5` at `0x11400`, `DEV0_EPF6` at `0x11800`, `DEV0_EPF7` at `0x11c00`, `DEV1_EPF0` at `0x12000`, and `DEV1_EPF1` at `0x12400`.
- Multiple logical fields intentionally share one dword offset because the PCI config-space register contains several fields. Examples include vendor/device ID sharing `+0x00`, command/status sharing `+0x01`, class-code fields sharing `+0x02`, DPA status/control sharing one offset, ACS cap/control sharing one offset, and PASID/ARI cap/control sharing one offset.
- TPH ST table macros map two numbered entries per dword offset, e.g. table `0` and `1` share the first TPH table offset, continuing through table `62` and `63`.
- `DEV1_EPF0` lane-oriented registers encode multiple lanes per dword for some equalization controls, while margining control/status pairs share one offset per lane.

## Dependencies

This chunk depends on external conventions rather than local declarations:

- The include guard and file-level license/header are outside or above this slice.
- Register access helpers elsewhere must understand `reg...` offset macros and matching `_BASE_IDX` macros.
- Bitfield meaning, masks, shifts, and reset values are not defined here; those are expected in related generated headers or hardware documentation.
- Consumers must know whether these offsets are dword-based, byte-based, or otherwise transformed by AMDGPU register macros. The naming and values match the surrounding generated `asic_reg` style, but this chunk alone does not define the accessor semantics.

## Risks

- Because this is generated register ABI data, manual edits are high-risk. A wrong offset or `_BASE_IDX` can direct driver code to the wrong PCIe/NBIO register.
- Shared offsets are intentional and must not be deduplicated or treated as conflicting definitions. They represent separate fields within the same config dword.
- The chunk starts and ends inside address blocks, so reviewing only this slice can miss the full capability-chain context for `DEV0_EPF3` and `DEV1_EPF1`.
- `DEV1_EPF0` has extra capability groups not present in the visible `DEV0_EPF4` through `DEV0_EPF7` blocks. Code that assumes all EPF blocks have identical macro surfaces may fail for these endpoint/function variants.
- The uniform `_BASE_IDX` value of `5` is a dependency on the surrounding NBIO register indexing model; changing it locally would desynchronize this block from register-access infrastructure.

## Unresolved Cross-Chunk References

- `DEV0_EPF3` begins before line 9788. The address-block comment, base address, and standard header/capability macros for that endpoint-function block are in the previous chunk.
- `DEV1_EPF1` continues after line 12212. This chunk only includes its standard PCI config header through `PCIE_CAP`; its device/link/MSI/MSI-X/AER/BAR/DPA/ACS/PASID/ARI/TPH and possible later capability macros are in the next chunk.
- The related mask/shift headers for these offsets are not visible here, so field widths and bit meanings for registers such as AER status, DPA, ACS, PASID, ARI, TPH, 16GT PHY, and margining must be resolved from other generated files or AMD hardware docs.
- Call sites that use these symbols are outside this chunk. Actual semantics such as read/write ordering, reset handling, and error recovery behavior cannot be proven from this macro-only slice.


### chunk_e9da0a8980b9_0006 lines 12213-14630

# Chunk Research: chunk_e9da0a8980b9_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`  
Line range: 12213-14630

## Scope and Role

This chunk is part of a generated AMDGPU NBIO 7.2.0 register offset header. It does not define executable control flow, structs, or functions. Its public surface is a set of C preprocessor constants used by AMDGPU register-access code to address PCIe/NBIO configuration-space registers.

Within this line range there are 2,398 `#define` entries: 1,199 register offset macros and 1,199 matching `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `5`, tying these offsets to the same register base index used elsewhere by AMDGPU register access helpers.

## Address Blocks Covered

The chunk begins in the middle of the preceding `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp` block. Visible `DEV1_EPF1` entries cover PCIe capability, MSI/MSI-X, AER, BAR, power budget, DPA, ACS, PASID, ARI, and TPH steering-table offsets from `0x1241a` through `0x124fe` before the next block starts.

Complete and partial block boundaries visible in this chunk:

- Lines 12522-13088: `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base address comment `0x10150000`, macros prefixed `regBIF_CFG_DEV2_EPF0_0_`.
- Lines 13090-13470: `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, base address comment `0x10151000`, macros prefixed `regBIF_CFG_DEV2_EPF1_0_`.
- Lines 13472-13852: `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp`, base address comment `0x10152000`, macros prefixed `regBIF_CFG_DEV2_EPF2_0_`.
- Lines 13854-14400: `nbio_pcie0_bifplr0_cfgdecp`, base address comment `0x11100000`, macros prefixed `regBIFPLR0_0_`.
- Lines 14402-14630: start of `nbio_pcie0_bifplr1_cfgdecp`, base address comment `0x11101000`, macros prefixed `regBIFPLR1_0_`; this block continues beyond the requested range.

## APIs and Data Contract

The exported API is macro-only:

- Register offset macros such as `regBIF_CFG_DEV2_EPF0_0_VENDOR_ID`, `regBIFPLR0_0_PCIE_ROOT_ERR_STATUS`, and `regBIFPLR1_0_PCIE_LANE_10_EQUALIZATION_CNTL`.
- Companion base-index macros such as `regBIF_CFG_DEV2_EPF0_0_VENDOR_ID_BASE_IDX`, each mapping to integer `5`.
- Commented `addressBlock` and `base address` markers that document the hardware block represented by following macro prefixes but are not consumed by the C preprocessor.

The config endpoint blocks encode PCI/PCIe configuration-space capability layouts for device 2 endpoint functions 0, 1, and 2. Their offsets follow repeating PCI capability structure patterns:

- Standard PCI header fields: vendor/device IDs, command/status, revision/class, BARs, ROM base, capability pointer, and interrupt fields.
- Power-management and PCIe capabilities: `PMI_*`, `PCIE_CAP*`, `DEVICE_*`, `LINK_*`, and second-generation `*_CAP2`, `*_CNTL2`, `*_STATUS2`.
- Interrupt capabilities: MSI and MSI-X address/data/mask/pending/table/PBA registers.
- PCIe extended capabilities: vendor-specific, AER, BAR capabilities, power budget, DPA, ACS, PASID, ARI, TPH requester, and 64 TPH steering-table entries.

The `DEV2_EPF0` block additionally includes PCIe VC, LTR, secondary PCIe capability, lane equalization, 16 GT physical-layer capability, and per-lane margining offsets. `DEV2_EPF1` and `DEV2_EPF2` in this chunk are smaller endpoint-function maps and do not expose the same VC/LTR/16 GT/margining set in the visible range.

The `BIFPLR0` block represents a PCIe root-port/bridge-like layout. It includes bridge header registers, I/O and memory windows, root/slot controls, MSI and MSI mapping, vendor-specific capability registers, virtual-channel resources, device serial number, AER root error reporting, secondary link controls, ACS, multicast capability, L1 PM substate, DPC, RP PIO error registers, ESM capability registers, data-link feature registers, 16 GT PHY/equalization, per-lane margining, CCIX/ESM and 20/25 GT lane equalization, and CCIX transaction control.

The `BIFPLR1` block starts with the same root-port/bridge style as `BIFPLR0`. In the visible portion it reaches from standard bridge header and PCIe capability fields through AER/TLP prefix registers and the beginning of secondary capability lane equalization.

## Control Flow and State

There is no runtime control flow in this chunk. All values are compile-time constants.

The state represented here is hardware address state, not software-owned mutable state:

- Offset values identify registers relative to an AMDGPU register addressing domain.
- `_BASE_IDX` values select the register base index expected by AMDGPU address calculation macros or helpers.
- Multiple symbolic names intentionally share the same dword offset where PCI configuration fields occupy different bit ranges within the same register. Examples visible in this chunk include `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, MSI address/data overlays, `DPA_STATUS`/`DPA_CNTL`, ACS capability/control pairs, and many per-lane table entries.

## Dependencies and Consumers

This header depends only on the C preprocessor. It has no includes and no local type dependencies in this chunk.

Downstream dependencies are implicit:

- AMDGPU NBIO/PCIe code may include this header directly or through generated ASIC register bundles.
- Access helpers likely combine a `reg...` offset macro with its `reg..._BASE_IDX` companion to form MMIO/register-space addresses.
- Bitfield definitions for these registers are expected in matching `*_sh_mask.h` headers or adjacent generated files; this offset file alone cannot describe masks, shifts, reset values, or access permissions.

## Risks and Edge Cases

- Manual edits are high risk because macro names encode hardware topology. A single prefix, offset, or base-index mismatch can silently redirect register access to the wrong device/function or PCIe port.
- Shared offsets are expected and should not be de-duplicated. They usually represent separate fields inside one dword or aliases for 32-bit versus 64-bit capability layouts.
- The repeated endpoint-function blocks are similar but not identical. Consumers must not assume that `DEV2_EPF0`, `DEV2_EPF1`, and `DEV2_EPF2` expose every capability at the same completeness level.
- `BIFPLR0` and `BIFPLR1` offsets use large `0x400000`-style values rather than the smaller endpoint config offsets, so code must preserve the distinction between endpoint config-space decode blocks and PCIe port/root-port blocks.
- The chunk cuts through block boundaries at both ends. Any validation or regeneration process must consider the full file to avoid treating partial visible blocks as complete maps.

## Unresolved Cross-Chunk References

- The `DEV1_EPF1` block started before line 12213; its standard PCI header and early capability-list definitions are outside this chunk.
- The `BIFPLR1` block continues after line 14630; later lane equalization, ACS, multicast, L1 PM, DPC, ESM, 16 GT, margining, CCIX, or other root-port extended capability offsets may be defined in the following chunk.
- Header guards, file provenance comments, include ordering, and any adjacent ASIC-family register maps are outside this chunk.
- Bitfield mask/shift definitions and actual register access call sites are not visible here, so the precise read/write semantics of each offset remain unresolved for the per-file merge.


### chunk_9f9e99c75992_0007 lines 14631-17038

# Chunk Research: chunk_9f9e99c75992_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 14631-17038

## Scope

This chunk is a data-only slice of the generated NBIO 7.2.0 register-offset header. It contains C preprocessor `#define` constants for PCIe BIFPLR configuration decode windows, all using base index `5`.

The requested range starts inside the `nbio_pcie0_bifplr1_cfgdecp` address block at `regBIFPLR1_0_PCIE_LANE_10_EQUALIZATION_CNTL_BASE_IDX`, then covers full `nbio_pcie0_bifplr2_cfgdecp`, `nbio_pcie0_bifplr3_cfgdecp`, and `nbio_pcie0_bifplr4_cfgdecp` blocks, and ends partway through `nbio_pcie0_bifplr5_cfgdecp` after `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS`.

The range has 2,408 source lines, of which 2,392 are `#define` lines: 1,196 register-offset macros and 1,196 matching `*_BASE_IDX` macros. There are no functions, structs, enums, inline helpers, executable statements, or include-guard changes in this slice.

## APIs And Data Defined

The exported API surface is a set of macro constants named like `regBIFPLR<N>_0_<REGISTER>` and `regBIFPLR<N>_0_<REGISTER>_BASE_IDX`.

- `regBIFPLR1_0_*`: visible tail only, 158 offset macros from `0x4004a4` through `0x400532`, plus matching base-index macros. This continues a block that began before line 14631.
- `regBIFPLR2_0_*`: complete visible block, 272 offset macros from `0x400800` through `0x400932`, plus matching base-index macros. The address-block comment immediately before it names `nbio_pcie0_bifplr2_cfgdecp` with base address `0x11102000`.
- `regBIFPLR3_0_*`: complete visible block, 272 offset macros from `0x400c00` through `0x400d32`, plus matching base-index macros. It mirrors the BIFPLR2 register layout at the next stride.
- `regBIFPLR4_0_*`: complete visible block, 272 offset macros from `0x401000` through `0x401132`, plus matching base-index macros. It mirrors the BIFPLR2/BIFPLR3 layout at the next stride.
- `regBIFPLR5_0_*`: partial visible block, 222 offset macros from `0x401400` through `0x40151d`, plus 221 complete base-index macros and one offset whose base-index macro falls just after the requested range.

Major register families visible in the full BIFPLR2-4 blocks include:

- PCI configuration header and bridge window fields: vendor/device IDs, command/status, class/revision bytes, cache/latency/header/BIST, bus numbers, I/O and memory base/limit windows, ROM base, interrupt fields, bridge control, and vendor/adapter identifiers.
- Power management and PCIe capability structures: PMI, PCIe cap, device/link/slot/root capability/control/status registers, second-generation device/link/slot capability/control/status registers, MSI, SSID, and MSI-map capability registers.
- PCIe enhanced capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, access control services, multicast, L1 PM substates, downstream port containment, root-port PIO logging, ESM, data link feature, 16 GT/s PHY/link capability, margining, and CCIX/ESM transition capability registers.
- Lane-indexed controls: normal PCIe lane equalization for lanes 0-15, 16 GT/s equalization for lanes 0-15, lane margining control/status for lanes 0-15, and ESM 20 GT/s and 25 GT/s equalization controls for lanes 0-15.

Several macro names intentionally share the same numeric offset because they identify fields packed into the same PCI configuration dword or half-dword. Examples include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, `DEVICE_CNTL` and `DEVICE_STATUS`, `LINK_CNTL` and `LINK_STATUS`, `PMI_CAP_LIST` and `PMI_CAP`, `PCIE_CAP_LIST` and `PCIE_CAP`, and paired lane control/status macros in the margining block.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time register metadata consumed by AMDGPU and display code that performs MMIO or PCIe configuration-space accesses.

The typical consuming flow is:

1. A C source includes `nbio/nbio_7_2_0_offset.h`, often together with `nbio/nbio_7_2_0_sh_mask.h`.
2. Register-table macros or direct register-access expressions paste or name a `regBIFPLR*` offset macro and its corresponding `*_BASE_IDX` macro.
3. The register access layer combines the offset with the NBIO base segment selected by base index `5`.
4. Driver code reads, writes, masks, or logs the resulting hardware register.

This chunk therefore affects control flow indirectly. Incorrect offsets can cause later initialization, PCIe link handling, error reporting, power management, or display resource setup to read or write the wrong NBIO register, which may change hardware behavior even though this header itself has no branches.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its constants describe hardware state locations.

Consumer-visible state includes PCIe bridge configuration, memory and I/O decode windows, power-management state, MSI routing data, root and slot status, advanced error reporting logs and masks, ACS/MC/DPC configuration, L1 PM substate configuration, root-port PIO logs, ESM and data-link status, 16 GT/s link state, lane equalization settings, margining control/status, and CCIX/ESM transition registers.

All visible `*_BASE_IDX` values are `5`, so the base-index invariant is simple in this slice: these offsets belong to the same NBIO register segment. The instance number is carried by the macro prefix and offset range rather than by a differing base index.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_offset.h` for NBIO 7.2 register access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` also include this offset header for display resource code on ASICs using this NBIO register map.
- The matching field mask/shift header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`; this chunk only supplies register offsets and base indexes, not bitfield semantics.
- Address calculation depends on AMDGPU/NBIO register access macros and generated base-address tables outside this chunk. The literal address-block comments provide base-address context, but the macros themselves expose offsets and base index `5`.
- Neighbor generated headers such as `nbio_7_7_0_offset.h` contain similar BIFPLR register layouts; they are useful for comparison but are separate ASIC contracts.

## Risks And Invariants

- Register-map fidelity is the primary invariant. A single numeric change can silently redirect PCIe/NBIO register access.
- Each offset macro is expected to have a corresponding `*_BASE_IDX` macro with the same prefix. The only visible exception is caused by the requested line boundary: `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS` appears at line 17038 and its base-index macro is on the next line outside this chunk.
- Shared offsets are expected for packed PCI configuration fields and capability structures. Duplicate numeric values must not be treated as errors without consulting the matching field masks.
- BIFPLR2, BIFPLR3, and BIFPLR4 are complete repeated instance blocks with a regular `0x400` stride in the visible offset ranges. Copy/paste or regeneration errors in one instance could compile cleanly while targeting another PCIe port's configuration window.
- BIFPLR1 and BIFPLR5 are partial at the requested boundaries. Any chunk-local completeness check must account for continuation before line 14631 and after line 17038.
- Token-pasting consumers depend on exact macro spelling, including the `reg` prefix, `BIFPLR<N>_0` instance component, register suffix, and `_BASE_IDX` suffix.
- Because all visible base indexes are `5`, an accidental base-index change would be high risk and hard to detect by name alone.

## Unresolved Cross-Chunk References

- Lines before 14631 contain the beginning of the `BIFPLR1_0` block, including the address-block comment and earlier configuration/capability registers.
- Line 17039 contains `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS_BASE_IDX`; subsequent lines continue BIFPLR5 lane 12-15 margining, CCIX, ESM 20 GT/s and 25 GT/s equalization, and transition control macros.
- Field-level meanings for the registers named here require the matching `nbio_7_2_0_sh_mask.h` definitions and any PCIe/NBIO programming sequence in consuming driver code.
- Absolute MMIO or configuration-space addresses cannot be fully resolved from this chunk alone because the generated base-address tables and register-access macros are outside the requested range.
- The file contains other repeated `nbio_pcie0_bifplr*` address-block groups elsewhere; this report does not determine whether those are duplicate views, different generated address spaces, or additional replicated register maps beyond this chunk.


### chunk_d2502952a4d9_0008 lines 17039-19469

# Chunk Research: chunk_d2502952a4d9_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, lines 17039-19469.

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register offset header segment. It contains only C preprocessor `#define` constants and address-block comments; there are no functions, structs, enums, executable statements, local variables, or include directives in this range.

The chunk exports 2,387 `#define`s: 1,193 register-address macros plus 1,194 matching `*_BASE_IDX` macros. Nearly all `*_BASE_IDX` values in this range are `5`, indicating the same register-base index for these NBIO/PCIe register apertures.

## APIs And Macro Surface

The public API is a set of register-offset macros following the local AMD convention:

- `reg<REGISTER_NAME>`: an encoded register offset/address value, such as `regBIFPLR6_0_VENDOR_ID` or `regPCIE_CNTL`.
- `reg<REGISTER_NAME>_BASE_IDX`: the register aperture/base index used by AMDGPU register access helpers.

Visible address blocks in this chunk:

- Lines 17039-17140: tail of `nbio_pcie0_bifplr5_cfgdecp`, continuing from the previous chunk. It covers PCIe lane margining for lanes 11-15, CCIX capability/control registers, ESM equalization control at 20GT and 25GT, and CCIX translation capability/control.
- Lines 17142-17688: complete `nbio_pcie0_bifplr6_cfgdecp`, base address `0x11106000`. This is a PCIe bridge/root-port configuration register set with standard PCI configuration IDs/classes, bridge windows, MSI/MSI-X and power management capability registers, PCIe capability/device/link/slot/root controls, AER, ACS/ARI/SRIOV-like capability records, lane margining, CCIX, and ESM equalization controls.
- Lines 17690-19088: seven repeated per-port PCIe directory blocks, `nbio_pcie0_bifp0_pciedir_p` through `nbio_pcie0_bifp6_pciedir_p`, with base addresses `0x11140000` through `0x11146000`. Each block exports the same register layout under `regBIFP0_...` through `regBIFP6_...`.
- Lines 19090-19366: `nbio_pcie0_pciedir`, base address `0x11180000`, exporting global PCIe directory/control, link-controller, flow-control, performance counter, strap, PRBS, software reset, CPM, SMN aperture, lane-count, power-gating, RX margin, and presence-detect registers.
- Lines 19368-19372: `nbio_iohub_nb_fastreg_fastreg_cfgdec`, base address `0x13b07000`, containing `regFASTREG_APERTURE`.
- Lines 19374-19469: beginning of `nbio_iohub_nb_misc_misc_cfgdec`, base address `0x13b10000`, covering NBIO LCLK deep-sleep masking, software interrupt controls, CAM target registers, DMA dropped logs, VDM controls, XBAR stall controls, FASTREG base-address registers, scratch registers, and the first trap status/request register.

The repeated `BIFP0`-`BIFP6` per-port register layout includes these major groups:

- `PCIEP_*`: reserved/scratch/port control, private error injection, NAK and LTR capture, straps, BCH ECC, HPGI, descriptor, and performance-control registers.
- `PCIE_TX_*`: transmit control, requester ID, sequence/replay, ACK latency, DLLP, credits advertised/initialized/status, CCIX port controls, and attribute controls.
- `PCIE_RX_*`: receive control, expected sequence, vendor-specific controls, allocated credits, and CCIX receive control in the global block.
- `PCIE_FC_*`: posted, non-posted, and completion flow-control registers for default VC and VC1.
- `PCIE_AER_*`: private uncorrectable mask and trigger registers in per-port blocks plus common AER mask in the global block.
- `PCIE_LC_*` and `PCIE_LINK_*`: link-controller training, link width/speed, state/status, equalization coefficients, bandwidth changes, L1 PM substates, port ordering, fine-grain clock gating, and save/restore registers.

## Control Flow

There is no direct software control flow in this chunk. The control effect is indirect: AMDGPU code includes this header and passes these constants to register read/write or indexed-register helper macros.

Hardware sequencing implied by the register names includes:

- PCIe bridge discovery/configuration through `BIFPLR6_0_*` config-space register offsets, including capability-list traversal and device/link/slot/root controls.
- Per-port transmit and receive setup through `BIFP[0-6]_PCIE_TX_*`, `PCIE_RX_*`, credit accounting, replay/NAK counters, and DLLP controls.
- Link training and power-management flows through `BIFP[0-6]_PCIE_LC_*`, `PCIE_LINK_MANAGEMENT_*`, and `PCIE_LC_L1_PM_SUBSTATE*`.
- Error and diagnostics paths through AER private masks/triggers, PRBS bit/error counters, last-TLP capture registers, trap request/status registers, dropped-DMA logs, and scratch registers.
- Reset and power/clock behavior through `SWRST_*`, `CPM_*`, `LC_CPM_CONTROL_*`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, and `NBIO_LCLK_DS_MASK`.

## State Modeled By The Macros

The chunk models hardware register state, not software-owned state. Important state categories include:

- PCIe configuration state: vendor/device IDs, command/status, class/revision, bridge window registers, interrupt line/pin, ROM base, capability pointers, and extended capability records in `BIFPLR6_0`.
- PCIe capability and link state: device/link/slot/root controls and status, L1 PM substates, link width and speed controls, link-management status/masks, equalization coefficient controls, and save/restore state.
- Transaction-layer and data-link state: TX requester/sequence/replay/ACK latency controls, RX expected sequence, flow-control credits, NAK counters, last received/transmitted TLP snapshots, and FCU thresholds.
- CCIX and ESM state: CCIX capability/control/status/translation offsets, per-port CCIX registers, and 20GT/25GT ESM lane equalization controls. Several lane macros intentionally alias four lanes to one register offset, reflecting packed per-lane fields within a single register.
- Diagnostics and validation state: PRBS controls/status/user pattern/bit counts/error counts, performance counters across TXCLK and SCLK domains, AER private trigger/mask registers, and trap request/status registers.
- NBIO fabric/misc state: CAM target address/data/mask registers, DMA dropped-log registers for posted and non-posted traffic, VDM controls, XBAR port stall controls, FASTREG aperture/base registers, software NMI/SMI/SCI/GIC/SYNCFLOOD controls, and scratch registers.

## Dependencies

This range depends on the surrounding generated header and AMDGPU register-access infrastructure for useful interpretation:

- The header guard, copyright, and earlier NBIO address blocks are outside this chunk.
- Bitfield masks and shifts for these offsets are not defined here; companion `*_sh_mask.h` headers provide field-level encoding constants.
- Register access helpers in AMDGPU driver code decide how `reg...` and `reg..._BASE_IDX` are translated to MMIO, SMN, or indexed-register accesses. This chunk only supplies numeric constants.
- The per-port blocks rely on naming regularity across `BIFP0` through `BIFP6`; code that chooses a port dynamically must map the selected port to the matching macro family or computed offset.
- Some macro names are shared across ASIC-version headers such as other `nbio_*_offset.h` files. Including the wrong ASIC-generation header would provide plausible but potentially incorrect offsets or base indices.

## Risks And Edge Cases

- Manual edits are high risk because this file is generated-style register data. A one-digit offset typo or wrong `BASE_IDX` can silently redirect hardware register accesses.
- Multiple macro names intentionally map to the same address. Examples include packed PCI config dwords such as vendor/device ID pairs, command/status pairs, and lane equalization groups where several lanes share one register offset. Consumers must use the matching bit masks from other headers to avoid overwriting neighboring fields.
- The chunk starts and ends on address-block boundaries poorly suited to independent semantic analysis. It starts with a lone `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS_BASE_IDX` before the matching address macro in the previous chunk, and it ends after `regTRAP_REQUEST0_BASE_IDX` while the trap request/data/response register family continues afterward.
- Per-port `BIFP0`-`BIFP6` blocks are highly repetitive. Any generated mismatch among port suffix, address stride, or register name would be subtle and likely not caught by C compilation.
- All register offsets are plain preprocessor integer constants. Call sites must use the correct access width, base index, and ASIC-specific access path; the macros do not encode permissions, volatility, reset behavior, or field widths.
- Diagnostic and control registers such as PRBS, software reset, stall controls, AER triggers, trap requests, and CAM target programming may have side effects when written. This header does not distinguish read-only, write-one-to-clear, trigger, or destructive registers.

## Unresolved Cross-Chunk References

- Lines before 17039 complete the `BIFPLR5_0` lane-margining sequence for lanes 0-11 and define the missing `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS` address macro. This chunk only begins at its `BASE_IDX`.
- The `nbio_pcie0_bifplr5_cfgdecp` address-block comment and base address are outside the chunk; only its tail is visible here.
- Lines after 19469 continue the `nbio_iohub_nb_misc_misc_cfgdec` trap register family with `TRAP_REQUEST1` through later request-data and response registers. This chunk only includes `TRAP_STATUS` and `TRAP_REQUEST0`.
- Field-level semantics for all offsets, including exact bit meanings for `PCIE_LC_*`, `SWRST_*`, `CPM_*`, `CAM_*`, `STALL_CONTROL_*`, and `TRAP_*`, must be resolved from companion mask/shift headers or hardware documentation.
- Higher-level call paths that program these registers are not visible in this header chunk, so ordering constraints such as reset sequencing, link retraining, PRBS enable/clear order, or CAM programming order remain cross-file concerns.


### chunk_38cad87e273f_0009 lines 19470-21886

# Chunk Research: chunk_38cad87e273f_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, lines 19470-21886.

## Scope

This chunk is a generated AMD NBIO 7.2.0 register-offset header segment. It contains preprocessor `#define` constants only: register-name to offset mappings plus a paired `<register>_BASE_IDX` macro for each visible register macro. No C functions, structs, enums, inline helpers, or executable logic are defined in this range.

The range contains 1,175 distinct visible register-name macros after collapsing paired `_BASE_IDX` definitions. Every `_BASE_IDX` value observed in this chunk is `5`, so consumers must combine these offsets with base-index `5` according to the register-access conventions used by the surrounding AMDGPU ASIC headers.

## APIs And Macro Surface

The public surface is the macro namespace exposed by this header. Important macro families visible in this chunk include:

- `regTRAP_*`: trap request, request data strobes/data, response control/data, and indexed `regTRAP0_*` through `regTRAP15_*` comparator/control windows.
- `regSB_*` and `regMCA_SMN_INT_*`: secondary-bus bridge configuration and MCA/SMN interrupt request aperture/control registers.
- `regPARITY_*`, `regRAS_*`, `reg*ACTION_CONTROL`, `regSYNCFLOOD_STATUS`, `regNMI_STATUS`, `regPOISON_*`, `regAPML_*`: IO hub RAS, parity, poison, NMI/sync-flood, and APML status/control registers.
- `regBIF_BX_PF2_*` and `regBIF_BX2_*`: NBIF/BIF indirect MM index/data windows, BIOS scratch registers, interrupt controls, MMIO remap CAM registers, BIF reset/power/BACO controls, doorbell controls, VF access status/enables, HDP flush controls, mailbox buffers, and GPUIOV configuration-size registers.
- `regRCC_STRAP3_*`, `regRCC_EP_DEV0_3_*`, `regRCC_DWN_DEV0_3_*`, `regRCC_DWNP_DEV0_3_*`, `regRCC_DEV0_EPF0_1_*`, and `regRCC_DEV0_2/3_*`: RCC strap, endpoint, downstream-port, PF/VF, GPUIOV, requester-id, peer, and link-control registers.
- `regGDC1_*`: GDC/NGDC SDP, SHUB, doorbell-range, ATDMA, S2A, early wake, power-gating, and SHUBCLK DPM controls.
- `regBIFPLR0_1_*` and `regBIFPLR1_1_*`: PCIe config-space register layouts for two BIFPLR instances, including standard PCI/PCIe config header fields, PM/MSI/SSID/MSI-map/vendor/VC/AER/secondary/ACS/MC/L1PM/DPC/RP-PIO/ESM/DLF/16GT/margining/CCIX capability windows.

Several macros are aliases to the same address because they name different fields or logical views inside one config dword. Examples visible in this chunk include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, multiple byte-sized class/revision fields, PCIe control/status pairs, MSI address/data aliases, ACS capability/control aliases, DPC status/source aliases, ESM header/status aliases, and per-lane equalization or margining control/status aliases packed into shared dwords.

## Address Blocks

Visible block comments identify the following address regions:

- Lines 19814-19815: `nbio_iohub_nb_security_security_cfgdec`, base `0x13b18000`; this block has no register macros in the visible range.
- Lines 19818-20115: `nbio_iohub_nb_rascfg_ras_cfgdec`, base `0x13b20000`; RAS/parity/action/poison/APML registers, offsets roughly `0xe88000` through `0xe88372`.
- Lines 20118-20125: `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, base `0xd0000000`; PF MM index/data registers at `0x2ffc0000` and nearby offsets.
- Lines 20128-20223: `nbio_nbif0_bif_bx_SYSDEC`, base `0xd0000000`; BIF PCIE indirect index/data, BIOS scratch, interrupt, and MMIO CAM registers.
- Lines 20226-20227: `nbio_nbif0_syshub_mmreg_syshubdec`, base `0xd0000000`; no register macros in the visible range.
- Lines 20230-20309: `nbio_nbif0_rcc_strap_BIFDEC1`, base `0xd0000000`; RCC strap registers for BIF, dev0 port, and dev0 EPF0/EPF1.
- Lines 20312-20385: `nbio_nbif0_rcc_ep_dev0_BIFDEC1`, base `0xd0000000`; endpoint PCIe scratch/control/status, DPA, PME, TX/RX, error, and link-speed controls.
- Lines 20388-20409: `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, base `0xd0000000`; downstream PCIe reserved/scratch/control/strap registers.
- Lines 20412-20425: `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, base `0xd0000000`; downstream-port PCIe error/RX/link/strap/LTR controls.
- Lines 20428-20459: `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`, base `0xd0003480`; EPF0 error log, doorbell aperture, config memsize/reserved, and IOV function identifier aliases.
- Lines 20462-20547: `nbio_nbif0_rcc_dev0_BIFDEC1`, base `0xd0000000`; RCC error/BACO/reset/VDM/margin/GPUIOV/host VM/config/peer/busnum/link/LTR registers.
- Lines 20550-20695: `nbio_nbif0_bif_bx_BIFDEC1`, base `0xd0000000`; BIF strap, reset, interrupt, doorbell, FB, BACO, LUT, VF, HDP remap, ring-buffer, mailbox-index, GPUIOV size, pad, and power controls.
- Lines 20698-20751: `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, base `0xd0000000`; PF BME/atomic/doorbell/HDP/mailbox/VMHV mailbox controls.
- Lines 20754-20817: `nbio_nbif0_gdc_GDCDEC`, base `0xd0000000`; GDC/NGDC and doorbell-range controls.
- Lines 20820-20923: `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`, base `0xd0000000`; GFX MSI-X vector table aliases and PBA aliases.
- Lines 20926-21471: `nbio_pcie0_bifplr0_cfgdecp`, base `0xfffe00009000`; first PCIe port config/capability space, including PCIe 20GT/25GT CCIX extensions before the next block.
- Lines 21474-21886: `nbio_pcie0_bifplr1_cfgdecp`, base `0xfffe0000a000`; second PCIe port config/capability space through part of its 16GT and margining capability range.

The chunk also begins before any visible address-block comment, inside a preceding block containing `regTRAP_*`, `regSB_*`, and `regMCA_SMN_INT_*` offsets.

## Control Flow

There is no runtime control flow. Inclusion of this header contributes compile-time symbolic constants. Runtime behavior is supplied by external AMDGPU code that includes the header and passes these macros to register read/write helpers, indirect access helpers, or generated register field macros from companion headers.

The only meaningful ordering in this chunk is the generated register-address ordering. Some families are contiguous sequences (`TRAP0` through `TRAP15`, `PARITY_ERROR_STATUS_*_GRP0` through `GRP7`, BIOS scratch 0-15, LUT 0-15, MSI-X vector entries, PCIe lane 0-15 registers), and consumers may rely on the individual macro names rather than deriving offsets arithmetically.

## State Model

The macros describe hardware state, not software-owned storage. Visible state categories include:

- Trap request/response state and trap comparator/mask windows for addresses and commands.
- Secondary-bus bridge configuration and MCA/SMN interrupt request state.
- RAS/parity status, counters, severity controls, poison masks/status, sync-flood/NMI status, and APML controls.
- BIF/NBIF scratch, interrupt, reset, BACO, power, doorbell, frame-buffer enable, GPUIOV, VF access, mailbox, and HDP coherency/flush state.
- RCC endpoint/downstream/host/peer/IOV routing state, including bus-number capture/list registers and peer frame-buffer offsets.
- GDC/NGDC doorbell-range, SDP/SHUB, ATDMA, power-gating, and SHUBCLK DPM counters/weights.
- PCIe config-space state for BIFPLR0 and BIFPLR1, including standard PCI header fields and extended capabilities for AER, ACS, multicast, L1 PM substates, DPC, RP PIO, ESM, DLF, 16GT link, margining, and CCIX where visible.

Because many names map to the same offset, the effective bit layout depends on companion mask/shift headers or hardware documentation, not this offset header alone.

## Dependencies

This chunk depends on the broader generated AMD ASIC register-header ecosystem:

- Companion headers for bit masks and shifts are required to interpret field-level meaning safely.
- Register access call sites must know that `_BASE_IDX` value `5` selects the correct register aperture/base in the AMDGPU access layer.
- Callers must use the correct access method for each address class. The chunk mixes lower NBIO offsets such as `0xe88000`, indirect/decoded BIF offsets such as `0x2ffc0e55`, and large PCIe config-space offsets such as `0x3fff7bfc2800`.
- The block comments and macro prefixes imply dependencies on NBIO, BIF/NBIF, RCC, GDC, RAS, SMN/MCA, HDP, doorbell, GPUIOV/SR-IOV, MSI/MSI-X, and PCIe capability management code elsewhere in the driver.

## Risks

- The line range starts mid-block at `regTRAP_REQUEST1`; `regTRAP_STATUS` and `regTRAP_REQUEST0` are immediately before this chunk, so a per-file summary must merge with the prior chunk to avoid presenting the trap block as starting at request 1.
- The line range ends mid-`BIFPLR1_1` PCIe margining sequence at `regBIFPLR1_1_LANE_3_MARGINING_LANE_STATUS`; the rest of BIFPLR1 margining and later capability registers continue after this chunk.
- Multiple logical registers intentionally share one offset. Treating macro names as unique storage locations would be wrong for PCI config dword aliases, MSI-X triplicate aliases, EPF0 PF/VF aliases, and packed lane controls.
- Some address constants are wider than 32-bit source literals, notably the `0x3fff7bfc....` PCIe config offsets. Consumers must store offsets in types large enough for the local AMDGPU register-access helpers.
- Empty visible address blocks (`security_cfgdec`, `syshubdec`) should not be mistaken for absent hardware; their registers may be outside this chunk or intentionally omitted in the generated file.
- The header is generated-style data. Manual edits risk desynchronizing names, offsets, and `_BASE_IDX` pairs from hardware definitions.

## Unresolved Cross-Chunk References

- Previous chunk: owns the beginning of the trap/security-adjacent block before line 19470, including the address-block comment for the initial visible `regTRAP_*`, `regSB_*`, and `regMCA_SMN_INT_*` macros and the missing `regTRAP_REQUEST0`/`regTRAP_STATUS` context.
- Next chunk: owns the continuation of `nbio_pcie0_bifplr1_cfgdecp` after line 21886, including the remainder of BIFPLR1 PCIe margining lanes and subsequent extended capabilities.
- Companion mask/shift headers and runtime register-access code are needed to resolve bitfield semantics, valid read/write direction, reset values, side effects, and sequencing constraints for all macros in this chunk.


### chunk_86f3c417d544_0010 lines 21887-24233

# Chunk Research: chunk_86f3c417d544_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 21887-24233

## Scope

This chunk is a generated NBIO 7.2.0 register-offset header slice for PCIe BIFPLR configuration decode blocks. It is data-only preprocessor content: no functions, structs, enums, inline helpers, or executable C statements are defined here.

The range starts inside the `regBIFPLR1_1` block, at lane margining status/control macros, then covers complete address blocks for:

- `nbio_pcie0_bifplr2_cfgdecp`, base address `0xfffe0000b000`, macros `regBIFPLR2_1_*`.
- `nbio_pcie0_bifplr3_cfgdecp`, base address `0xfffe0000c000`, macros `regBIFPLR3_1_*`.
- `nbio_pcie0_bifplr4_cfgdecp`, base address `0xfffe0000d000`, macros `regBIFPLR4_1_*`.
- `nbio_pcie0_bifplr5_cfgdecp`, base address `0xfffe0000e000`, macros `regBIFPLR5_1_*`.

It ends at the beginning of `nbio_pcie0_bifplr6_cfgdecp`, base address `0xfffe0000f000`, after the first PCI configuration header aliases through `regBIFPLR6_1_CACHE_LINE_BASE_IDX`.

## APIs And Data Defined

The public API surface is the set of `#define` constants named `regBIFPLR<n>_1_<REGISTER>` and paired `regBIFPLR<n>_1_<REGISTER>_BASE_IDX` constants. Register macros hold encoded register offsets such as `0x3fff7bfc2c00` for `regBIFPLR2_1_VENDOR_ID`; paired base-index macros are all `5` in this range.

The chunk contains 2,327 visible `#define` lines: 1,163 register-address macros and 1,164 `*_BASE_IDX` macros. The one extra base-index macro is caused by the line range starting at `regBIFPLR1_1_LANE_3_MARGINING_LANE_STATUS_BASE_IDX`, whose register macro is in the previous chunk.

Visible macro groups include:

- Tail of `BIFPLR1_1`: lane 4-15 PCIe margining lane control/status, CCIX capability/header/ESM registers, 20 GT/s and 25 GT/s ESM equalization controls, and CCIX transfer capability/control.
- Complete `BIFPLR2_1` through `BIFPLR5_1` blocks, each with 272 register macros plus 272 base-index macros.
- Beginning of `BIFPLR6_1`: PCI config header aliases for vendor/device ID, command/status, revision/programming/class fields, cache line, latency, header, and BIST.

Each complete `BIFPLR2_1` through `BIFPLR5_1` block repeats the same register-family shape with a different encoded address window. The first and last register macros are:

- `BIFPLR2_1`: `regBIFPLR2_1_VENDOR_ID 0x3fff7bfc2c00` through `regBIFPLR2_1_PCIE_CCIX_TRANS_CNTL 0x3fff7bfc2d32`.
- `BIFPLR3_1`: `regBIFPLR3_1_VENDOR_ID 0x3fff7bfc3000` through `regBIFPLR3_1_PCIE_CCIX_TRANS_CNTL 0x3fff7bfc3132`.
- `BIFPLR4_1`: `regBIFPLR4_1_VENDOR_ID 0x3fff7bfc3400` through `regBIFPLR4_1_PCIE_CCIX_TRANS_CNTL 0x3fff7bfc3532`.
- `BIFPLR5_1`: `regBIFPLR5_1_VENDOR_ID 0x3fff7bfc3800` through `regBIFPLR5_1_PCIE_CCIX_TRANS_CNTL 0x3fff7bfc3932`.

Register families in each full block cover standard and extended PCIe bridge configuration space: vendor/device/class/header fields, bridge bus/window registers, interrupt and bridge control aliases, vendor/PMI/PCIe/MSI/SSID capabilities, vendor-specific enhanced capabilities, virtual channel resources, device serial number, AER status/mask/severity/logging registers, secondary PCIe capability lane equalization controls, ACS, multicast, L1 PM substates, DPC and RP PIO diagnostics, ESM, data link feature, 16 GT/s PHY capability/equalization, margining, CCIX, and 20/25 GT/s ESM equalization controls.

Several symbols intentionally share the same encoded address because they name fields or subregisters within the same PCI configuration dword. Examples visible in the complete blocks include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, class-code fields at the same revision/class dword, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, lane-pair or lane-quartet equalization controls, and margining lane control/status pairs.

## Control Flow

There is no runtime control flow in this chunk. These macros affect driver behavior only when included by C files and consumed by register access helpers or register-table macros.

The typical consuming flow is:

1. A source file includes `nbio/nbio_7_2_0_offset.h` with the matching NBIO 7.2.0 shift/mask header.
2. Code references a symbolic macro such as `regBIFPLR2_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` and its `*_BASE_IDX` partner.
3. AMDGPU register helpers combine the encoded offset and base index with the device's register aperture/base-address machinery.
4. The resulting MMIO/config-space access reads or programs NBIO/PCIe bridge state.

Because this is an address map, bad data here changes downstream control indirectly: a wrong offset or base index can make otherwise correct NBIO logic read the wrong PCIe capability, poll the wrong status field, mask/report the wrong AER or DPC condition, or write training/margining/equalization controls for the wrong port.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines compile-time constants used to address hardware state.

Hardware state reachable through consumers includes PCIe bridge identification and class information, command/status bits, bus and memory window configuration, power-management state, MSI/MSI mapping data, virtual channel resources, AER error state and header logs, lane equalization state, ACS/multicast controls, L1 PM substates, DPC/RP PIO status, ESM state, data link feature registers, margining controls/status, CCIX capability/control state, and 20/25 GT/s ESM lane equalization controls.

The `*_BASE_IDX` value is part of the addressing contract. Every visible base-index macro in this range is `5`, so consumers must preserve the pairing between each `regBIFPLR*_1_*` offset and its base-index macro rather than assuming the numeric address is sufficient on its own.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_offset.h` for NBIO 7.2 register access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` also includes this offset header, so display resource setup may depend on some NBIO register constants.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`; this chunk provides offsets only, not bit masks or shifts.
- Register access depends on AMDGPU/NBIO register helper macros and base-address tables outside this header. This chunk names base index `5`, but does not define what segment index `5` resolves to at runtime.
- Neighbor generated NBIO headers such as `nbio_7_0_offset.h`, `nbio_7_7_0_offset.h`, `nbio_7_9_0_offset.h`, and `nbio_7_11_0_offset.h` are related ASIC register maps but are not interchangeable with the NBIO 7.2.0 contract.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Small numeric changes can silently redirect PCIe/NBIO MMIO or config-space accesses.
- Offset/base-index pairs must stay synchronized. Token-pasting consumers often require both `reg...` and `reg..._BASE_IDX` names to exist with exact spelling.
- Shared encoded addresses are usually intentional PCI config aliases or packed lane-control dwords. Duplicate-value checks must account for these aliases.
- The complete `BIFPLR2_1` through `BIFPLR5_1` blocks are highly regular and differ mostly by address window. Copy/paste or generator drift in one instance would compile cleanly while targeting a different PCIe bridge/port.
- Lane equalization macros intentionally pack multiple lanes into one dword: 16 GT/s and 20/25 GT/s ESM controls group lanes in sets of four, while the secondary PCIe lane equalization controls group pairs. Consumers must not infer one unique dword per lane.
- Margining lane control and status macros share the same address per lane. Access semantics require the matching shift/mask definitions from the companion header.
- This line range is not a standalone header. It omits the include guard, earlier `BIFPLR1_1` definitions, most of `BIFPLR6_1`, later address blocks, and the closing `#endif`.

## Unresolved Cross-Chunk References

- The register macro for `regBIFPLR1_1_LANE_3_MARGINING_LANE_STATUS_BASE_IDX` is in the previous chunk. This range starts with the base-index line only.
- Earlier `BIFPLR1_1` PCIe config, capability, AER, DPC, ESM, 16 GT/s equalization, and lane 0-3 margining definitions are outside this chunk.
- The rest of `BIFPLR6_1` after `regBIFPLR6_1_CACHE_LINE_BASE_IDX` is in the next chunk, beginning with `LATENCY`, `HEADER`, `BIST`, bridge window registers, capabilities, and later PCIe extended capabilities.
- Field-level meaning for every register requires `nbio_7_2_0_sh_mask.h`, which is outside this chunk.
- The generated source database for these addresses is not visible here, so the authoritative reason for address gaps and aliases must be inferred from PCIe capability layout and neighboring generated blocks.


### chunk_8b40321810f3_0011 lines 24234-26576

# Chunk Research: chunk_8b40321810f3_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 24234-26576

## Scope

This chunk is a generated-style C header fragment that exposes register offset macros for AMD NBIO 7.2.0 PCIe/NBIO configuration spaces. It contains no functions, types, inline logic, or executable statements. Its API surface is the set of `#define` constants named `reg...` and companion `..._BASE_IDX` constants.

The requested range begins inside an existing `nbio_pcie0_bifplr6_cfgdecp` address block and ends inside the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block.

## Address Blocks And Macro Families

The first visible family is the tail of `regBIFPLR6_1_*`, whose block header is immediately before this chunk. Visible macros cover PCI/PCIe bridge configuration and extended capabilities at offsets around `0x3fff7bfc3c03` through `0x3fff7bfc3d32`. This includes bridge status and resource windows, MSI, PCIe capability registers, VC resources, device serial number, AER, ACS, DPC, data link feature, lane equalization, lane margining, CCIX/ESM capability registers, and 20GT/25GT ESM per-lane equalization controls.

Three complete root-complex address blocks appear next:

- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, base address `0xfffe00041000`, macros prefixed `regBIF_CFG_DEV0_RC1_`.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, base address `0xfffe00042000`, macros prefixed `regBIF_CFG_DEV1_RC1_`.
- `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, base address `0xfffe00043000`, macros prefixed `regBIF_CFG_DEV2_RC1_`.

The three RC blocks have a repeated layout. Each declares standard PCI config header aliases (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header fields), bridge windows, MSI, PCIe capability, VC, AER/root error, lane error/equalization, ACS, data link feature, 16GT link controls/status/parity, 16GT lane equalization, and margining port/lane control/status registers.

The last visible family starts `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, base address `0xfffe12100000`, macros prefixed `regBIF_CFG_DEV0_EPF0_1_`. This chunk includes its standard endpoint PCI/PCIe config space, MSI/MSI-X, VC/AER/lane/ACS/DPC/data-link/link-speed/margining/CCIX portions, then endpoint-specific ATS, Page Request, PASID, SR-IOV, VF BAR resize, and GPU IOV vendor-specific registers. The visible GPU IOV area includes mailbox/context/FB-region controls, per-VF frame-buffer registers from `VF0_FB` through `VF30_FB`, and scheduler windows for `UVDSCH`, `VCESCH`, `GFXSCH`, and the beginning of `UVD1SCH` through `UVD1SCH_DW3`.

## API Surface

Consumers include this header to reference hardware register offsets by symbolic macro name. Each register macro maps to a numeric offset constant; each `..._BASE_IDX` macro maps to base index `5` in this chunk. Typical downstream APIs are AMDGPU register access helpers/macros that combine a `reg...` offset and base index with an NBIO instance or MMIO/config accessor.

Several macro names intentionally alias the same offset because PCI configuration dwords contain multiple fields. Examples include `COMMAND` and `STATUS` sharing a dword, `DEVICE_CNTL` and `DEVICE_STATUS` sharing a dword, MSI message address/data aliases, ACS cap/control aliases, SR-IOV initial/total VF aliases, and lane control/status aliases. Callers are expected to pair these offsets with field masks/shifts from corresponding generated header files, not infer field layout from this file alone.

## Control Flow

There is no runtime control flow. The only compile-time behavior is macro substitution. Inclusion order matters only insofar as these names must be visible before use and must not be redefined differently by another header.

The logical flow in the generated table is address-block ordering:

1. Finish `BIFPLR6_1` bridge/port register offset declarations.
2. Declare three similar root-complex configuration blocks for device 0, 1, and 2.
3. Begin endpoint function 0 configuration for device 0, including virtualization extensions.

## State And Hardware Semantics

The macros represent addresses into hardware-backed PCIe/NBIO configuration state. The actual mutable state is in hardware registers, not in this header. Reads and writes through these symbols can affect link training/status, error reporting, interrupt routing, bridge apertures, virtual channels, ACS/DPC behavior, margining/equalization, ATS/PASID/page request behavior, SR-IOV VF exposure, VF BAR sizing, and GPU IOV partition/scheduler state.

The visible state is highly structured:

- Root-complex blocks are replicated at predictable address strides: `DEV0_RC1`, `DEV1_RC1`, and `DEV2_RC1` use equivalent layouts at progressively higher offsets.
- Endpoint `EPF0_1` starts a larger virtualization-oriented surface, with SR-IOV and GPU IOV controls after the base PCIe capability region.
- Per-lane macros often share dwords across adjacent lanes or across control/status fields, so field masks from sibling mask/shift headers are required for safe bit-level access.

## Dependencies

This header depends on the generated AMD ASIC register naming convention used under `drivers/gpu/drm/amd/include/asic_reg/`. It is normally paired with corresponding mask/shift headers for bitfields and with AMDGPU/NBIO code that knows which base index maps to which register aperture.

External semantic dependencies include PCI/PCIe configuration-space layout and AMD-specific NBIO register definitions. The file itself does not include or define accessors; it only provides constants consumed by other driver code.

## Risks

The main risk is treating overlapping dword macros as independent registers. Many names share the same offset and require field-level masks to avoid clobbering unrelated bits.

Another risk is using macros from the wrong replicated block. `BIFPLR6_1`, `DEV*_RC1`, and `DEV0_EPF0_1` names are structurally similar but target different hardware blocks and base addresses.

All visible `..._BASE_IDX` values are `5`; if a consumer assumes a different base index or bypasses the generated base-index mechanism, accesses may resolve to the wrong MMIO/config aperture.

The chunk ends in the middle of the `EPF0_1` GPU IOV scheduler-register sequence. Any analysis of the complete scheduler surface, trailing endpoint-function registers, or subsequent endpoint functions requires the next chunk.

## Unresolved Cross-Chunk References

The `BIFPLR6_1` address-block header and its first PCI config macros are before line 24234, so the full start address-block context is partially cross-chunk.

The `EPF0_1` block continues after line 26576. The visible tail stops at `regBIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3`, so later `UVD1SCH` dwords and any following EPF0 or EPF1 definitions are unresolved here.

Bitfield definitions are not present in this offset header. Any definitive statement about register fields, write-one-to-clear behavior, reserved bits, or side effects requires the matching mask/shift headers and downstream accessor sites.


### chunk_a6da85621106_0012 lines 26577-28926

# Chunk Research: chunk_a6da85621106_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 26577-28926

## Scope

This chunk is part of a generated AMD NBIO 7.2.0 register-offset header. It contains preprocessor constants for PCI/PCIe configuration-space registers under `BIF_CFG_DEV0` endpoint-function address blocks. The chunk starts inside the tail of the `EPF0` block, contains complete `EPF1` through `EPF5` blocks, and ends inside the early portion of the `EPF6` block.

Visible address blocks:

| Lines | Address block | Base address comment | Macro prefix | Coverage in chunk |
| --- | --- | --- | --- | --- |
| 26577-26587 | previous `EPF0` block | from prior chunk | `regBIF_CFG_DEV0_EPF0_1_...` | Tail only: `GPUIOV_UVD1SCH_DW3_BASE_IDX` through `GPUIOV_UVD1SCH_DW8` |
| 26590-27293 | `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` | `0xfffe12101000` | `regBIF_CFG_DEV0_EPF1_1_...` | Complete block |
| 27296-27675 | `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` | `0xfffe12102000` | `regBIF_CFG_DEV0_EPF2_1_...` | Complete block |
| 27678-28057 | `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` | `0xfffe12103000` | `regBIF_CFG_DEV0_EPF3_1_...` | Complete block |
| 28060-28439 | `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp` | `0xfffe12104000` | `regBIF_CFG_DEV0_EPF4_1_...` | Complete block |
| 28442-28821 | `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` | `0xfffe12105000` | `regBIF_CFG_DEV0_EPF5_1_...` | Complete block |
| 28824-28926 | `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` | `0xfffe12106000` | `regBIF_CFG_DEV0_EPF6_1_...` | Partial block through `MSI_MSG_ADDR_LO` |

The chunk has 2,326 `#define` lines: 1,163 register-name macros and 1,163 companion `_BASE_IDX` macros. All visible `_BASE_IDX` values are `5`. There are 792 unique hexadecimal offset values, with many intentional aliases where several named fields share the same PCI configuration dword.

## APIs

The public API is a flat preprocessor macro namespace. Each register-style macro maps a symbolic AMD register name to a numeric register offset, and each immediately paired `_BASE_IDX` macro maps the same symbolic name to base-index selector `5`.

Common PCI configuration header macros visible across the complete and partial EPF blocks include:

- Identification and command/status dwords: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`.
- Header and BAR-related fields: `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, `CAP_PTR`.
- Interrupt and capability-list fields: `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, `MAX_LATENCY`, `VENDOR_CAP_LIST`, `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and second-generation `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, `MSI_MSG_DATA`, `MSI_EXT_MSG_DATA`, mask and pending aliases, plus `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA` where the block is complete enough to include them.
- AER fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and TLP prefix logs.

`EPF1` is the most feature-rich complete block in this chunk. In addition to the shared PCI/PCIe header, MSI/MSI-X, AER, BAR, power-budget, and DPA macros, it includes:

- Virtual Channel macros: `PCIE_VC_ENH_CAP_LIST`, `PCIE_PORT_VC_*`, `PCIE_VC0_RESOURCE_*`, and `PCIE_VC1_RESOURCE_*`.
- Device serial number macros: `PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`, `PCIE_DEV_SERIAL_NUM_DW1`, `PCIE_DEV_SERIAL_NUM_DW2`.
- Secondary PCIe and lane equalization macros through `PCIE_LANE_15_EQUALIZATION_CNTL`.
- ACS, ATS, Page Request, PASID, Multicast, LTR, ARI, SR-IOV, TPH requester, Data Link Feature, and 16 GT/s PHY capability macros.
- Vendor-specific GPU IOV scheduler macros continuing through `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW8`.

`EPF2` through `EPF5` expose a narrower repeated capability set. They include standard PCI/PCIe, MSI/MSI-X, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, TPH requester, and `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63`. They also include USB-style compatibility names `SBRN`, `FLADJ`, and `DBESL_DBESLD` at the same dword offset before the PCIe capability list.

The visible start of `EPF6` matches the early shape of `EPF2` through `EPF5`: standard PCI config header, `SBRN`/`FLADJ`/`DBESL_DBESLD`, PCIe capability dwords, and the beginning of MSI capability macros through `MSI_MSG_ADDR_LO`.

## Control Flow

There is no executable control flow in this chunk. The file contributes compile-time constants only. Runtime behavior emerges only in code that includes this header and passes these macros to AMDGPU register access helpers or generated register-access tables.

The only ordering semantics visible here are structural:

- Address blocks are emitted in ascending endpoint-function order: `EPF1`, `EPF2`, `EPF3`, `EPF4`, `EPF5`, then `EPF6`.
- Within each complete block, offsets generally follow PCI configuration-space order from header dwords, through capability lists, enhanced capabilities, vendor-specific regions, and TPH steering table entries.
- Aliased register names share the same offset where the PCI config dword contains multiple fields. Examples visible throughout the chunk include `VENDOR_ID` and `DEVICE_ID` sharing the first dword, `COMMAND` and `STATUS` sharing the next, and `LINK_CNTL` and `LINK_STATUS` sharing one dword.

## State

The state represented by this chunk is static hardware register metadata:

- Macro values are register offsets such as `0x3fff80800400` for `EPF1` `VENDOR_ID` and `0x3fff80801829` for the visible `EPF6` `MSI_MSG_ADDR_LO`.
- Companion `_BASE_IDX` macros all resolve to base index `5`, which is part of the AMD register-addressing scheme used by generated ASIC headers.
- Endpoint-function offset windows advance by `0x400` in the encoded register offset space: `EPF1` starts at `0x3fff80800400`, `EPF2` at `0x3fff80800800`, `EPF3` at `0x3fff80800c00`, `EPF4` at `0x3fff80801000`, `EPF5` at `0x3fff80801400`, and `EPF6` at `0x3fff80801800`.
- The comments give MMIO-style base addresses that advance by `0x1000` per endpoint function from `0xfffe12101000` through `0xfffe12106000`.

No mutable C objects, storage duration, locks, or initialization state are defined in this chunk.

## Dependencies

This chunk depends on the surrounding generated header for include guards, broader macro continuity, and adjacent endpoint-function blocks. It also depends on consumers knowing the AMD register naming convention:

- `reg...` macros name encoded register offsets.
- `_BASE_IDX` macros select the correct base index for register access helpers.
- Multiple macro names can legally map to the same offset because they address fields within the same dword.

The chunk has no local `#include` directives and defines no types or functions. Downstream dependencies are expected to be AMDGPU driver code or generated register helpers that include `nbio_7_2_0_offset.h` and pair these offsets with matching shift/mask definitions from related ASIC register headers.

## Risks

- The chunk boundaries are not semantic boundaries. It begins with a dangling `_BASE_IDX` for `EPF0` `GPUIOV_UVD1SCH_DW3`, whose register macro is defined before this chunk, and ends with `EPF6` `MSI_MSG_ADDR_LO` without its `_BASE_IDX` companion in this chunk.
- Any parser that assumes every register macro and `_BASE_IDX` macro pair are both present inside the same chunk will mis-handle the first and last visible definitions.
- Alias offsets are intentional. Deduplication by numeric value would lose field-level names such as `COMMAND` versus `STATUS`, `DEVICE_CNTL` versus `DEVICE_STATUS`, and several MSI 32-bit/64-bit aliases.
- `EPF1` has a substantially larger capability surface than `EPF2` through `EPF5`; code generation or validation that assumes identical endpoint-function layouts would produce false mismatches.
- The file appears generated. Manual edits risk desynchronizing this offset header from corresponding shift/mask headers or from vendor register databases.
- The very large hexadecimal constants exceed 32-bit width, so consumers must preserve the existing literal form and use types/macros compatible with the rest of the AMDGPU register infrastructure.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to complete the `EPF0` `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3` pair and to describe the full `EPF0` address block that this chunk only closes.
- The following chunk is needed to complete `EPF6` from `MSI_MSG_ADDR_LO_BASE_IDX` onward, including the rest of MSI/MSI-X and later enhanced capabilities.
- Related shift/mask definitions are not present in this offset header chunk; any bitfield-level interpretation must be resolved against companion generated headers.
- Include guards, license/header metadata, and any global comments explaining base-index semantics are outside this line range.


### chunk_6fc8ab39b37c_0013 lines 28927-31273

# Chunk Research: chunk_6fc8ab39b37c_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 28927-31273

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 register-offset header. It contains preprocessor constants for PCIe/BIF configuration-space registers under `nbio_nbif0_bif_cfg_*` address blocks. The range is data-only C preprocessor content: no functions, structs, enums, inline helpers, conditionals, or executable statements are defined here.

The requested range starts inside the `DEV0_EPF6_1` block, immediately after the `regBIF_CFG_DEV0_EPF6_1_MSI_MSG_ADDR_LO` offset macro from the previous chunk. It then includes complete visible blocks for `DEV0_EPF7_1`, `DEV1_EPF0_1`, `DEV1_EPF1_1`, and `DEV2_EPF0_1`, and ends inside the `DEV2_EPF1_1` block at `regBIF_CFG_DEV2_EPF1_1_PCIE_TLP_PREFIX_LOG3_BASE_IDX`.

Visible address-block comments identify these block starts:

- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, base address `0xfffe12107000`, lines 29206-29587.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, base address `0xfffe12300000`, lines 29588-30155.
- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base address `0xfffe12301000`, lines 30156-30537.
- `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base address `0xfffe12500000`, lines 30538-31105.
- `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, base address `0xfffe12501000`, starts at line 31106 and continues past this chunk.

## APIs And Data Defined

- The public macro surface consists of `#define` constants named `regBIF_CFG_DEV*_EPF*_1_*` and matching `regBIF_CFG_DEV*_EPF*_1_*_BASE_IDX` constants.
- Non-`BASE_IDX` macros hold generated NBIO register offsets, using large hexadecimal values such as `0x3fff80801c00`, `0x3fff80880000`, `0x3fff80880400`, `0x3fff80900000`, and `0x3fff80900400`.
- Every visible `*_BASE_IDX` macro in this chunk has value `5`, selecting the same generated register base segment for these NBIO/BIF configuration-space offsets.
- The chunk has 2,327 visible `#define` lines: 1,163 offset macros and 1,164 `BASE_IDX` macros. The one extra base-index macro is caused by the chunk beginning with `regBIF_CFG_DEV0_EPF6_1_MSI_MSG_ADDR_LO_BASE_IDX` while the matching offset macro is before line 28927.
- Visible prefix counts are: 277 macros for the trailing `DEV0_EPF6_1` fragment, 378 for `DEV0_EPF7_1`, 564 for `DEV1_EPF0_1`, 378 for `DEV1_EPF1_1`, 564 for `DEV2_EPF0_1`, and 166 for the initial `DEV2_EPF1_1` fragment.

Major register families visible in these blocks include:

- Standard PCI configuration header fields: vendor/device IDs, command/status, revision/class fields, cache/latency/header/BIST, BARs, cardbus pointer, subsystem/adapter ID, ROM BAR, capability pointer, interrupt line/pin, and min/max latency fields.
- Power-management and PCIe capability fields: PMI capability/status, SBRN/FLADJ/DBESL, PCIe capability list and capability/control/status registers, device/link capability and control/status registers, and secondary capability/control/status fields.
- MSI and MSI-X capability fields: MSI control, message address/data/mask/pending registers, 64-bit variants, MSI-X control, table, and pending-bit-array registers.
- PCIe extended capability groups: vendor-specific, advanced error reporting, BAR capability/control, power budgeting, dynamic power allocation, ACS, PASID, ARI, and TPH requester capability and steering table entries.
- EPF0-only extensions in the complete `DEV1_EPF0_1` and `DEV2_EPF0_1` blocks: virtual-channel capability/resource registers, lane error status, lane equalization controls, 16GT lane equalization controls, PCIe margining capability, port margining status, and per-lane margining control/status for lanes 0-15.

Many macro names intentionally share the same offset because they describe different fields within the same dword. Examples include vendor ID/device ID at the same offset, command/status at the same offset, multiple revision/class bytes at the same offset, control/status pairs such as `DEVICE_CNTL`/`DEVICE_STATUS`, and TPH steering-table entries where two symbolic entries share one dword.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants that later NBIO and PCIe code can use to form MMIO or indirect-register accesses.

The typical consuming flow is:

1. AMDGPU/NBIO code includes `nbio_7_2_0_offset.h` together with matching shift/mask definitions for NBIO 7.2.0.
2. Register-access helper macros token-paste or reference a symbolic `regBIF_CFG_*` name and its `*_BASE_IDX` companion.
3. The helper combines the offset with base segment index `5` or an ASIC-specific register-base table.
4. The resulting address is used to read or write PCIe/NBIO configuration registers for endpoint functions and devices.

This chunk therefore affects behavior indirectly. A wrong macro value can make later initialization, PCIe capability handling, error reporting, virtualization, lane equalization, or margining code touch the wrong hardware register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data used by consumers to derive NBIO register addresses.
- Hardware state affected by consumers includes endpoint-function PCI configuration space, BAR visibility/control, MSI/MSI-X state, PCIe power-management capability state, advanced error reporting logs and masks, ACS/PASID/ARI capability controls, TPH requester state, virtual-channel resources, lane equalization state, and PCIe margining control/status state.
- The repeated `*_BASE_IDX 5` values are part of address calculation. Keeping the offset but changing the base index would redirect all access through a different generated segment.
- Some offsets are aliases by design. Consumers need field masks from companion headers to update only the intended bitfields within shared dwords.

## Dependencies

- This header is generated ASIC register-map input for AMDGPU NBIO support. It depends on the surrounding include guard and neighboring generated definitions elsewhere in `nbio_7_2_0_offset.h`.
- Field-level interpretation depends on the matching NBIO 7.2.0 shift/mask header, typically `nbio_7_2_0_sh_mask.h`, which is outside this chunk.
- Runtime users depend on AMDGPU register access helpers and NBIO IP code that know how to combine `reg*` offsets with `*_BASE_IDX` values and generated base-address data.
- The visible `BIF_CFG_DEV*_EPF*_1` blocks are tightly related to adjacent chunks defining earlier `DEV0_EPF*` blocks and the continuation of `DEV2_EPF1_1` after line 31273.
- The exact ASIC source database or generator that produced these offsets is not visible in this range, so comments and numeric constants are treated as generated ground truth.

## Risks And Invariants

- Generated-register-map fidelity is the main invariant. Editing a single offset or base index can silently redirect low-level PCIe/NBIO accesses.
- Offset and `BASE_IDX` macros must stay paired for token-pasting consumers. This chunk begins with a base-index macro whose offset macro is in the previous chunk, so chunk-local pair checks need cross-boundary awareness.
- Exact macro spelling is an API contract. Renaming `DEV`, `EPF`, capability, lane, or suffix components would break compile-time references even if the numeric address is unchanged.
- Duplicate offsets are expected because multiple symbolic fields share one dword. Duplicate-value linting must distinguish aliases from accidental copy/paste errors.
- EPF0 blocks have a larger shape than EPF1/EPF7-style blocks in this range. `DEV1_EPF0_1` and `DEV2_EPF0_1` include virtual-channel, lane equalization, and margining definitions that are not present in the complete `DEV0_EPF7_1` and `DEV1_EPF1_1` blocks shown here.
- The chunk ends inside `DEV2_EPF1_1`, before later BAR, power-budget, DPA, ACS, PASID, ARI, TPH steering-table, and any later capability definitions that likely mirror earlier EPF1-style blocks. Treating line 31273 as a complete block boundary would lose those definitions.
- The `base address` comments and `regBIF_CFG_*` numeric values are related but not trivially identical; consumers should rely on the generated access scheme rather than recomputing addresses manually from comments.

## Unresolved Cross-Chunk References

- The `DEV0_EPF6_1` block starts before line 28927; the offset macro for the first visible base-index pair is outside this requested range.
- The `DEV2_EPF1_1` block continues after line 31273; this chunk ends after the TLP prefix log registers and before the rest of that endpoint-function capability map.
- Earlier and later chunks are needed to confirm whether all `DEV*_EPF*_1` blocks follow the same generated stride and whether EPF0-only VC/lane/margining sections appear for other devices.
- Field masks, shifts, and access semantics for the registers named here are outside this offset-only chunk.
- Runtime call sites that read or write these offsets are outside the requested range, so exact consumers and sequencing cannot be confirmed from this chunk alone.


### chunk_07fc81dfe45a_0014 lines 31274-31871

# Chunk Research: chunk_07fc81dfe45a_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 31274-31871

## Scope

This chunk is the tail of a generated AMD NBIO 7.2.0 register offset header. It contains C preprocessor constants for NBIO/BIF PCIe configuration-space register offsets, not executable driver logic.

The range starts inside the `DEV2_EPF1_1` endpoint/function block at `PCIE_BAR_ENH_CAP_LIST`, completes the remainder of the visible `DEV2_EPF1_1` enhanced-capability offsets through `PCIE_TPH_ST_TABLE_63`, then starts the `DEV2_EPF2_1` address block and covers its full visible PCI/PCIe configuration layout through `PCIE_TPH_ST_TABLE_63`. The last meaningful source line in this range is the file-level `#endif` for the offset-header include guard.

## APIs And Data Defined

- Public API surface is 590 `#define` macros: 295 register offset macros and 295 matching `_BASE_IDX` macros.
- Every visible `_BASE_IDX` macro has value `5`, binding these offsets to the same generated register-base index used by AMD register access helpers.
- The offset macro naming contract is `regBIF_CFG_DEV2_EPF<function>_1_<REGISTER_OR_FIELD>`, with endpoint/function instances `DEV2_EPF1_1` and `DEV2_EPF2_1`.
- Numeric offsets are 64-bit-looking hexadecimal constants in the generated NBIO register namespace, for example `DEV2_EPF1_1` offsets around `0x3fff80900480`-`0x3fff809004fe` and `DEV2_EPF2_1` offsets around `0x3fff80900800`-`0x3fff809008fe`.

Major visible groups:

- `DEV2_EPF1_1` continuation: PCIe BAR enhanced capability registers for BAR1-BAR6, power-budgeting capability/data registers, Dynamic Power Allocation registers, ACS, PASID, ARI, TPH Requester capability/control, and all 64 TPH steering table entries.
- `DEV2_EPF2_1` standard PCI config header: vendor/device ID, command/status, class-code and revision fields, cache/latency/header/BIST fields, BAR1-BAR6, CardBus CIS pointer, adapter/ROM/cap pointer, and interrupt/min-grant/max-latency fields.
- `DEV2_EPF2_1` conventional and PCIe capabilities: vendor capability, power-management interface, PCIe capability/device/link capability and control/status fields, MSI, MSI-X, vendor-specific enhanced capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, TPH Requester capability/control, and all 64 TPH steering table entries.
- Some names intentionally share the same offset because multiple PCI config fields live in one DWORD. Examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, `DPA_STATUS`/`DPA_CNTL`, `ACS_CAP`/`ACS_CNTL`, and pairs of `PCIE_TPH_ST_TABLE_N` entries.

## Control Flow

There is no runtime control flow in this chunk. The header only exposes compile-time symbolic addresses.

The typical consuming flow is:

1. NBIO 7.2 driver code includes `nbio_7_2_0_offset.h`, usually with the matching `nbio_7_2_0_sh_mask.h`.
2. Register helper macros use a `reg...` offset and its `reg..._BASE_IDX` companion to form an indexed MMIO or config-space access.
3. The matching shift/mask header supplies field positions for packing and extracting values at those offsets.
4. Runtime code performs reads, writes, or read-modify-write operations against NBIO PCIe configuration registers.

This chunk affects runtime behavior only indirectly. Incorrect constants here would redirect consumers to the wrong PCIe config register or the wrong endpoint/function address window while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable state and performs no I/O by itself.
- Consumer reads using these offsets observe PCI identity/configuration, capability state, error-reporting state, interrupt/MSI/MSI-X state, power-management state, DPA allocation state, ACS/PASID/ARI state, and TPH steering-table state for NBIO `DEV2_EPF1_1` and `DEV2_EPF2_1`.
- Consumer writes using these offsets may affect PCI command/status bits, BAR and enhanced BAR control, MSI/MSI-X programming, AER masks/severity/status clearing, power budgeting, DPA control/allocation, ACS/PASID/ARI enablement, and TPH Requester/steering-table programming.
- The repeated offset aliases are part of the PCI configuration-space packing model. Consumers must combine these offsets with the matching bit masks from `nbio_7_2_0_sh_mask.h`; using the offset alone is not enough to distinguish packed fields.

## Dependencies

- Direct include users found in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` also includes `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`, which defines the field shifts and masks corresponding to these offsets.
- The generated offset macros depend on AMD register-access conventions that pair `reg...` offset names with `reg..._BASE_IDX` names.
- Adjacent generated NBIO revisions, such as `nbio_7_7_0_offset.h`, contain similar blocks, but these constants are the NBIO 7.2.0-specific contract.

## Risks And Invariants

- Generated-map fidelity is the main invariant. A wrong offset or base index can silently target the wrong NBIO register, endpoint function, or packed PCI config DWORD.
- Macro spelling is part of the API. Token-pasting register helpers and register tables require the exact `regBIF_CFG_DEV2_EPF...` prefix and `_BASE_IDX` suffix.
- Shared offsets are expected for packed PCI fields and are not duplicate-definition bugs. Reviewers must distinguish intentional aliases from accidental copy/paste errors.
- TPH steering table entries are packed two entries per offset in this chunk: even/odd table symbols share one DWORD and require lower/upper-entry masks from the shift/mask header.
- `DEV2_EPF1_1` and `DEV2_EPF2_1` are structurally similar but map to different offset ranges. Copying an EPF1 macro into EPF2 code, or the reverse, can address the wrong PCIe function while preserving plausible register names.
- Registers with names containing `STATUS`, `MASK`, `SEVERITY`, `CNTL`, `PENDING`, `ALLOC`, or MSI/MSI-X fields are side-effect sensitive in typical PCIe hardware. This header does not define access width, reset value, write-one-to-clear behavior, or sequencing constraints.
- The source range includes the final `#endif`; any merged report should preserve that the requested chunk reaches the end of the generated offset header.

## Unresolved Cross-Chunk References

- Lines before 31274 contain the beginning and middle of the `DEV2_EPF1_1` block, including standard PCI config, MSI/MSI-X, vendor-specific, and AER offsets that precede the BAR enhanced capability registers visible here.
- The matching field-level semantics for every visible register live in `nbio_7_2_0_sh_mask.h`, outside this offset-header chunk.
- Runtime policy and sequencing for programming BARs, MSI/MSI-X, AER, DPA, ACS, PASID, ARI, and TPH are in consuming driver code and hardware documentation, not in this generated header.
- The address-block comment at lines 31488-31489 identifies `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` with base address `0xfffe12502000`; the corresponding `DEV2_EPF1_1` address-block declaration is before this chunk.
- No lines after this chunk contain additional register macros for this file; line 31871 closes the include guard.

