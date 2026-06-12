# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_db1b4a7e9d9f_0001: lines 1-2945
- chunk_87fa74d90c5f_0002: lines 2946-5831
- chunk_c1c1ee9e80e0_0003: lines 5832-8641
- chunk_fe6038f52b53_0004: lines 8642-11465
- chunk_069c33731a34_0005: lines 11466-14274
- chunk_32e1bde12030_0006: lines 14275-17085
- chunk_b1d898f7de06_0007: lines 17086-19901
- chunk_c684b6cff9de_0008: lines 19902-22340

## Synthesized Findings

### chunk_db1b4a7e9d9f_0001 lines 1-2945

# Chunk Research: chunk_db1b4a7e9d9f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 1-2945

## Scope

This chunk is the opening slice of the generated NBIO 6.1 register-default header. It contains the AMD MIT-style license, opens the `_nbio_6_1_DEFAULT_HEADER` include guard, and defines default reset/programming values for PCI configuration-space and MMIO/SMN NBIO registers.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. The visible address blocks cover `cfg` PCIe configuration defaults for PSW upstream/root-style config, device 0 endpoint functions, SWDS bridge config, VF0-VF15 config, then `mm` and `smn` defaults for BIF/SYSHUB/RCC/GDC/SION/reset/RAS/register-shadow blocks. The chunk ends inside `nbio_nbif_rcc_dwn_dev0_RCCPORTDEC`: `smnRCC_DWN_DEV0_1_DN_PCIE_BUS_CNTL_DEFAULT` is included at line 2945, while the following `smnRCC_DWN_DEV0_1_DN_PCIE_CFG_CNTL_DEFAULT` is outside this requested range.

## APIs And Data Defined

- The public surface is a large set of `#define <register>_DEFAULT <hex-value>` constants. The macros are intended as generated register reset/default values, not register offsets or bit masks.
- Lines 1-2945 contain 2,780 `#define` directives, including the include guard. No duplicate macro names appear inside this range.
- Prefix families are significant: early `cfg...` macros describe PCI configuration-space defaults, `mm...` macros describe MMIO/default aliases, and `smn...` macros describe SMN-addressed defaults.
- Most defaults are `0x00000000`, but non-zero defaults encode reset state for PCIe capabilities, interrupt line defaults, link capability/status, error masks/severity, lane equalization, reset controls, clock/QoS controls, doorbell apertures, BACO timers, VDDGFX ranges, HDP remap flush registers, DPA power allocation, MSI-X vector controls, and strap values.

Major visible groups include:

- `cfgPSWUSCFG0_*` for the PSW upstream/root-style PCIe configuration block. It defines standard PCI header fields, bridge ranges, PCIe capability chains, VC, serial number, AER, secondary PCIe, ACS, MC, LTR, ARI, L1 PM, and ESM defaults.
- `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*` for physical endpoint functions. These include BARs, MSI/MSI-X, PCIe vendor-specific and VC capabilities, AER, BAR enhanced capability, power budget, DPA, secondary PCIe, ACS, ATS, page request, PASID, TPH, MC, LTR, ARI, single-root I/O virtualization, TPH steering tables, and resizable BAR defaults.
- `cfgBIF_CFG_DEV0_SWDS0_*` and later `smnBIF_CFG_DEV0_SWDS1_*` for switch/downstream bridge-like configuration defaults. These have bridge header fields, bridge interrupt pin defaults, PCIe capability defaults, VC/AER/secondary/ACS blocks, and lane equalization defaults.
- `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through `cfgBIF_CFG_DEV0_EPF0_VF15_0_*` for 16 virtual functions. Each VF block follows the same 79-macro template: PCI header fields, BARs, MSI/MSI-X, vendor-specific capability, AER, TLP prefix logs, ATS, and ARI defaults.
- `mm...` blocks for indexed MMIO windows, SYSHUB index/data, RCC endpoint/downstream/downstream-port defaults, PF RCC defaults, BIF PF defaults, GDC defaults, and MSI-X vector table defaults.
- `smnSYSHUB_MMREG_DIRECT_*` for direct SYSHUB clock-domain, QoS, cache-line, clock-gating, scratch, and NIC400 function-mode defaults.
- `smnSION_*` for repeated SION client credit/burst/timeslot defaults across CL0-CL5, all zero in this chunk.
- `smnSHUB_*` reset defaults and `smnGDC_RAS_LEAF*_CTRL_DEFAULT` RAS leaf controls.
- `smnRCC_*`, `smnBIF_BX_PF1_*`, and `smnRCC_EP_DEV0_1_*` blocks mirroring many of the earlier `mm` defaults with PF1 or SMN-specific naming.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants that consumers use when initializing, restoring, comparing, or documenting NBIO register state.

The typical consuming flow is:

1. NBIO 6.1 or ASIC-specific AMDGPU code includes `nbio_6_1_default.h` alongside matching NBIO offset and shift/mask headers.
2. Code or generated tables refer to a `*_DEFAULT` macro for a register's expected reset/default value.
3. Driver initialization, reset, power-management, virtualization, error-handling, or diagnostic paths use the offset/mask headers to address fields and these default macros as known baseline values.

This chunk therefore affects execution indirectly. A wrong default can cause later code to program an unsafe initial value, mis-detect a register as changed from reset state, mask or classify PCIe errors incorrectly, or restore NBIO state with the wrong bridge/function/PF/VF defaults.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants model NBIO hardware reset/default state for PCIe config, BIF, RCC, SYSHUB, GDC, SION, reset, doorbell, mailbox, BACO, HDP flush, GPUIOV, MSI/MSI-X, RAS, and shadow-register blocks.
- Important non-zero state encoded here includes PCIe capability list links such as `0x0000a000`, PCIe capability IDs such as `0x00000002` and bridge-style `0x00000062`, link capability/status defaults, AER mask/severity values, lane equalization values, SR-IOV system page size, DPA power-allocation tables, strap defaults `0x30000000`, reset-enable defaults, VDDGFX address windows, global doorbell apertures, and SYSHUB QoS/cache-line defaults.
- Endpoint, VF, and bridge templates are highly regular but not identical. For example PF endpoint blocks carry SR-IOV/PASID/TPH/resizable-BAR defaults that VF blocks do not, while SWDS bridge blocks use bridge-oriented header/range fields and bridge link/status defaults.
- The split between `cfg`, `mm`, and `smn` macro names is part of the API because consumers and generated code commonly infer address space or register-family context from the prefix.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- Matching generated headers in the same directory are `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and `nbio_6_1_smn.h`. This default header supplies values only; offsets, addresses, masks, and shifts are external.
- Runtime register access depends on AMDGPU MMIO/SMN helpers and NBIO-specific code outside this chunk. This header does not show which defaults are actively written versus used only for comparison or documentation.
- Neighbor ASIC default headers such as `nbio_2_3_default.h` and `nbio_7_0_default.h` contain related generated contracts but must not be assumed equivalent to NBIO 6.1.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. These values are hardware contracts; manual edits can silently break PCIe config, error reporting, virtualization, reset, power, or doorbell behavior.
- Macro names are API. Token-pasting or table-generation consumers can break at compile time if a name, prefix, PF/VF number, or suffix changes even when the numeric value is unchanged.
- The repeated PF/VF/SWDS templates make copy-paste mistakes easy to miss. A value that is correct for `EPF0`, `EPF1`, `VF0-VF15`, `SWDS0`, or `SWDS1` may be wrong in another otherwise similar block.
- Many zero defaults are meaningful. Treating zero-valued macros as absent or uninitialized would lose valid reset-state information.
- Non-zero capability-chain values encode ordering/next-pointer information. Changing a single enhanced capability list default can make the generated PCIe capability topology inconsistent with offsets and masks in the companion headers.
- Chunk-local analysis must account for the open include guard and the cut inside an address block. This range is not a syntactically complete standalone header.
- The address block comments are generated metadata and useful for grouping; downstream research should preserve them when comparing this chunk with offset/sh-mask/smn headers.

## Unresolved Cross-Chunk References

- The rest of `nbio_6_1_default.h` after line 2945 contains the remainder of `nbio_nbif_rcc_dwn_dev0_RCCPORTDEC`, additional SMN/RCC/BIF/NBIO blocks, and the closing `#endif`.
- Field-level meaning for each non-zero default requires `nbio_6_1_sh_mask.h`; this chunk only exposes whole-register default values.
- Address resolution requires `nbio_6_1_offset.h` and `nbio_6_1_smn.h`; this chunk does not contain register addresses.
- Actual consumers that decide when defaults are written, checked, or ignored are outside this chunk, mainly NBIO 6.1 AMDGPU and Vega10 power-management code.
- The generator/source database for these defaults is not visible here, so the authoritative reason for block ordering, omitted capability sections in VF/SWDS blocks, and prefix transitions from `cfg` to `mm` to `smn` remains external.


### chunk_87fa74d90c5f_0002 lines 2946-5831

# Chunk Research: chunk_87fa74d90c5f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 2946-5831

## Scope

This chunk is a generated AMD NBIO 6.1 default-register header segment. It contains preprocessor exports only: `#define` constants whose names end in `_DEFAULT` and whose values are reset/default hex words for NBIO, BIF, PCIe, MSI-X, and DWC PCIe PHY registers. There are no C functions, structs, enums, runtime branches, loops, or writable storage in this line range.

The chunk defines 2,793 default macros. It begins with the final `smnRCC_DWN_DEV0_1_DN_PCIE_CFG_CNTL_DEFAULT` define from the previous address block, then introduces complete and partial address-block groups through `// addressBlock:` comments.

## API Surface

The public API provided by this chunk is the macro namespace made visible to any C file that includes `nbio_6_1_default.h`.

Primary exported families in this range:

- `smnRCC_DWNP_DEV0_1_*_DEFAULT`: downstream-plus RCC PCIe defaults for error, RX, link speed, link control, straps, and LTR message state.
- `smnRCC_STRAP2_RCC_DEV0_EPF0_STRAP0_DEFAULT`: RCC strap default for device 0 endpoint function 0.
- `smnSUM_INDEX_DEFAULT` and `smnSUM_DATA_DEFAULT`: indirect summary/index-data defaults.
- `smnMISC_*`, `smnBIFC_*`, `smnNBIF_*`, and `smnSMN_MST_*`: BIF miscellaneous control, virtual wire, clock gating, deep-sleep, SDP, GSI, performance counter, and SMN master defaults.
- `smnRCC_PFC_AMDGFX*_*_DEFAULT`: PFC LTR, PME restore, sticky restore, and auxiliary power defaults for `AMDGFX` and `AMDGFXAZ`.
- `smnHARD_RST_CTRL_DEFAULT`, `smnRSMU_SOFT_RST_CTRL_DEFAULT`, `smnDEV0_PF*_FLR_RST_CTRL_DEFAULT`, and related `smnBIF_*_INTR_*_DEFAULT`: reset, FLR, D3hot/D0, power, and interrupt defaults.
- `smnBIF_RAS_*_DEFAULT`: RAS leaf and IOHUB virtual-wire defaults.
- `smnBIF_CFG_DEV0_EPF0_1_*_DEFAULT` and `smnBIF_CFG_DEV0_EPF1_1_*_DEFAULT`: large PCI configuration-space default sets for endpoint functions 0 and 1, including IDs, BARs, MSI/MSI-X capability fields, PCIe capability and enhanced capability fields, AER, ACS/ARI/ATS/SR-IOV, power management, LTR, and vendor-specific regions.
- `smnBIF_CFG_DEV0_EPF0_VF*_1_*_DEFAULT`: repeated virtual-function PCI config defaults for VF0 through VF15.
- `smnPCIEMSIX_VECT*_ADDR_LO/HI_DEFAULT`, `smnPCIEMSIX_VECT*_MSG_DATA_DEFAULT`, and `smnPCIEMSIX_VECT*_CONTROL_DEFAULT`: MSI-X table defaults for vectors 0 through 31, plus `smnPCIEMSIX_PBA_DEFAULT`.
- `smnPCIEP_*`, `smnPCIE_TX_*`, `smnPCIE_RX_*`, `smnPCIE_LC_*`, `smnPSWUSP0_PCIE_*`: upstream switch/port PCIe protocol, credit, link training, lane, ASPM/L1 substate, ECC, and error-injection defaults.
- `smnPCIE_*`, `smnSWRST_*`, `smnCPM_CONTROL_DEFAULT`, `smnSMN_APERTURE_ID_*_DEFAULT`, `smnRSMU_*_DEFAULT`, and `smnLNC*_*_DEFAULT`: general PCIe directory, PRBS/perf-counter, software reset, clock/power management, RSMU, and link-counting defaults.
- `smnDWC_E12MP_PHY_X4_NS_X4_0_*_DEFAULT`: DWC E12MP x4 PHY defaults. This chunk covers the supervisor digital/analog PLL and rtune area, all of lane 0, all of lane 1, all of lane 2, and the beginning of lane 3 digital ASIC override/ASIC input defaults.

Representative nonzero defaults visible here include PCIe capability list pointers and capability words, link capabilities/control defaults, FLR and D3 reset control defaults, PCIe link-control training defaults, software-reset control defaults, PHY PLL/SSC timing defaults, and repeated PHY lane power/CDR/adaptation calibration defaults.

## Control Flow

There is no executable control flow in this chunk. Compile-time behavior is limited to preprocessing:

- Including `nbio_6_1_default.h` makes these macro names available after the header guard at the top of the full file.
- The address-block comments group generated constants but do not affect compilation.
- Consumers combine these `_DEFAULT` macros with corresponding register offsets from `nbio_6_1_offset.h` and masks/shifts from `nbio_6_1_sh_mask.h` when they need reset values or compare against documented defaults.

Runtime control flow that uses the NBIO register namespace lives outside this header, notably in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, which includes the default, offset, mask, and SMN headers together. This chunk itself does not read or write hardware.

## State Model

The state represented here is declarative hardware reset/default state, not mutable software state.

- Every macro is an integer literal, generally a 32-bit hex word.
- Many default values are zero, indicating reset-cleared status, disabled capabilities, unprogrammed addresses, or empty counters.
- Repeated VF and PHY lane blocks are structurally significant: the VF0-VF15 defaults use the same PCI config layout, while PHY lane blocks reuse the same control/status naming with lane indices.
- Some defaults encode packed fields that are only meaningful with matching mask/shift definitions. Examples include PCIe link capabilities, VC resource control, FLR reset controls, software reset controls, clock/power management, PHY PLL power timing, CDR, DPLL, adaptation, slicer, and TX/RX power-state fields.

## Dependencies

Direct dependencies are compile-time and naming-contract based:

- Full-file header guard and copyright/license text are outside this chunk at the top of `nbio_6_1_default.h`.
- Register offsets are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`.
- Field masks and shifts are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes this header with the matching offset, mask, and SMN headers for NBIO 6.1 device logic.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` also includes this default header as part of the Vega10 register include bundle.

The address-block groupings visible in this chunk are generated metadata. They must stay aligned with the matching offset and mask headers, even though this chunk itself does not include or validate those files.

## Address-Block Map

Major block coverage in this chunk:

- Lines 2946-2948: tail of `nbio_nbif_rcc_dwn_dev0_RCCPORTDEC` from the previous chunk, one visible downstream config default.
- Lines 2949-2957: `nbio_nbif_rcc_dwnp_dev0_RCCPORTDEC`, 6 defaults.
- Lines 2958-2961: `nbio_nbif_rcc_strap_rcc_strap_internal`, 1 default.
- Lines 2962-2966: `nbio_nbif_bif_bx_pf_SUMDEC`, 2 defaults.
- Lines 2967-3017: `nbio_nbif_bif_misc_bif_misc_regblk`, 48 defaults.
- Lines 3018-3041: two RCC PFC blocks for `amdgfx` and `amdgfxaz`, 18 defaults total.
- Lines 3042-3091: `nbio_nbif_bif_rst_bif_rst_regblk`, 47 defaults.
- Lines 3092-3100: `nbio_nbif_bif_ras_bif_ras_regblk`, 6 defaults.
- Lines 3101-3608: endpoint function config blocks for EPF0 and EPF1, 251 defaults each.
- Lines 3609-4920: virtual-function config blocks VF0 through VF15, 79 defaults each.
- Lines 4921-5055: MSI-X table/PBA defaults, 129 defaults total.
- Lines 5056-5125: `nbio_pcie_pswusp0_pciedir_p`, 67 defaults.
- Lines 5126-5253: `nbio_pcie_pciedir`, 125 defaults.
- Lines 5254-5831: beginning of the DWC E12MP PHY x4 memory-map block, 577 defaults visible in this chunk.

## Risks

- Generated header drift is the main risk. If a default value is manually edited without updating the corresponding offset/mask/register-definition headers, consumers may silently use an incorrect reset value.
- Duplicate-looking names across PCIe config, port, and PHY blocks are easy to confuse. The prefix and address-block context are part of the API contract.
- Packed nonzero literals are opaque without mask definitions. Reviewing values such as `0xda800006`, `0x94009880`, `0x5600ff00`, or PHY calibration words requires cross-checking `nbio_6_1_sh_mask.h` and hardware register documentation.
- Repeated VF and PHY lane patterns create copy/paste risk: a single lane or VF default may intentionally differ, but the chunk itself has no validation mechanism.
- This file is included by kernel driver code; macro renames or removals are compile-time API changes even though this header contains no executable code.

## Unresolved Cross-Chunk References

- The chunk starts mid-block. Lines before 2946 contain the beginning of `nbio_nbif_rcc_dwn_dev0_RCCPORTDEC`, so the complete downstream RCC default set must be reconstructed from the previous chunk.
- The DWC E12MP PHY address block begins at line 5254 and continues beyond line 5831. This chunk reaches only the start of lane 3; the remainder of lane 3 and later PHY/register families are in following chunks.
- The full header guard and file-level include context are outside this range, so this report assumes the top-level guard from the full file remains intact.
- Semantic decoding of packed defaults depends on `nbio_6_1_sh_mask.h`, `nbio_6_1_offset.h`, and possibly generated ASIC register documentation outside this chunk.


### chunk_c1c1ee9e80e0_0003 lines 5832-8641

# Chunk Research: chunk_c1c1ee9e80e0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 5832-8641

## Scope

This chunk is a generated NBIO 6.1 register-default header slice. It is entirely C preprocessor data: 2,810 `#define` constants with no comments, structs, enums, functions, inline helpers, or executable statements.

The range starts inside the default set for `smnDWC_E12MP_PHY_X4_NS_X4_0_LANE3`, after the first lane 3 ASIC override defaults were introduced in the previous chunk. It then covers common-memory tables, raw lane defaults for lanes 0-3, supervisor/common PHY defaults, wildcard `LANEX` defaults, and the beginning of `RAWCMNX` common-memory defaults. The final visible macro is `smnDWC_E12MP_PHY_X4_NS_X4_0_RAWCMNX_DIG_MEM_CMN4_B5_R16_DEFAULT`; the `RAWCMNX_DIG_MEM_CMN4` and later `RAWCMNX_DIG_MEM_CMN5/CMN6` sequences continue in the next chunk.

## APIs And Data Defined

The API surface is a set of public macro constants named `smnDWC_E12MP_PHY_X4_NS_X4_0_<block>_DEFAULT`. Each macro expands to a 32-bit hexadecimal reset/default value for an SMN-visible NBIO/PCIe PHY register or table entry.

Visible macro families by prefix:

- `LANE3`: 156 defaults for lane 3 digital ASIC, TX power, RX power/calibration/CDR/DPLL/adaptation/statistics, digital analog override/status, and analog TX/RX controls.
- `RAWCMN_DIG_MEM_CMN2` through `RAWCMN_DIG_MEM_CMN6`: 1,248 table defaults, mostly dense `B<n>_R<n>` entries. `CMN2` through `CMN5` are complete 256-entry banks in this chunk; `CMN6` is visible from `B0_R0` through `B6_R31`.
- `RAWCMN_DIG_*`: 7 non-memory common control defaults for common control and MPLLA/MPLLB bandwidth/SSC controls.
- `RAWLANE0` through `RAWLANE3`: 472 defaults. Each lane has the same generated shape: PCS transfer, FSM, AON AFE/DFE/RX/MPLL/RTUNE/init/lane/adaptation, IRQ control, PMA transfer, TX control, and RX control defaults.
- `SUPX`: 73 supervisor/common PHY defaults, including ID code, reference clock override, MPLLA/MPLLB override/ASIC/analog/SSC defaults, RTUNE defaults, switch/power/misc controls, and analog bias-generator related defaults.
- `LANEX`: 165 wildcard lane defaults mirroring the concrete lane shape for generic lane programming: ASIC override/input/output, TX/RX power and calibration, RX CDR/DPLL/adaptation/statistics, digital analog overrides, and analog TX/RX controls.
- `RAWCMNX_DIG_MEM_CMN2` through part of `RAWCMNX_DIG_MEM_CMN4`: 689 wildcard/common-memory table defaults. `CMN2` and `CMN3` are complete 256-entry banks; `CMN4` is visible through `B5_R16` and continues past this chunk.

Common value patterns are meaningful generated defaults rather than code constants. There are 744 zero defaults, commonly for disabled overrides/status/counter paths; recurring nonzero values include `0x00000080`, `0x00000001`, `0x000001af`, `0x000001b6`, `0x0000080e`, `0x00000800`, and `0x0000ffff`, especially in table-programming and mask-like entries.

## Control Flow

There is no runtime control flow in this chunk. Including this header only exposes macro constants to later C preprocessing and compilation.

The indirect consuming flow is:

1. NBIO/Vega10 code includes `nbio_6_1_default.h` with the matching NBIO 6.1 offset, shift/mask, and SMN headers.
2. Driver code or generated initialization tables may refer to `*_DEFAULT` macros when comparing against hardware reset values or constructing register programming sequences.
3. The actual MMIO/SMN read-modify-write behavior is implemented elsewhere, usually through AMDGPU register helpers and the matching `mm*`/`smn*` offset macros.

Within the visible tree, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes this header, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` includes it as part of a Vega10 register include aggregation. A repository search found no direct out-of-header references to the sampled chunk macros, so this chunk appears to be a generated public default-value surface that may be used by token-pasting or external/generated consumers rather than handwritten references to individual constants.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes. Its constants represent reset/default state for NBIO 6.1 PCIe/PHY-related hardware blocks.

State represented by the macros includes:

- Lane 3 TX/RX power-state defaults and power-up timing.
- Lane 3 RX VCO calibration, CDR, DPLL, adaptation, slicer, DFE, and statistics defaults.
- Digital-to-analog and analog-to-digital override/input/output defaults for lane 3 and generic `LANEX`.
- Common memory/table entries for `RAWCMN` and wildcard `RAWCMNX` blocks.
- Per-raw-lane PCS/FSM/AON/IRQ/PMA/TX/RX defaults for raw lanes 0-3.
- Supervisor/common PHY PLL, reference clock, RTUNE, switch, analog, and status defaults.

Bad constants in this header do not alter software state directly, but any consumer that programs hardware from these values would alter PCIe PHY link training, power management, analog calibration, status collection, interrupt behavior, or PLL/RTUNE behavior.

## Dependencies

- This header is protected by the include guard opened at the top of `nbio_6_1_default.h`; the guard and license are outside this requested range.
- The matching generated headers are `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`, and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes the default, offset, shift/mask, and SMN headers while implementing NBIO v6.1 operations such as HDP remap, revision ID readout, memory aperture enablement, doorbell ranges, interrupt control, and clock gating.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` aggregates this NBIO default header with THM, MP, and GC register headers for Vega10 powerplay code.
- The generated names depend on AMD register database naming conventions. Consumers may use exact macro names, prefix families, or token-pasting patterns, so suffix order and prefixes such as `smn`, `DEFAULT`, `RAWCMN`, `RAWCMNX`, `LANE3`, and `LANEX` are part of the API.

## Risks And Invariants

- The main invariant is exact generated-register-default fidelity. Changing a numeric literal can silently change hardware initialization or validation behavior if a consumer uses that macro.
- Macro names are ABI-like for the source tree. Renaming a macro, changing instance `X4_0`, lane number, bank number, row number, or `_DEFAULT` suffix can break token-pasting consumers even when the value is unchanged.
- The chunk begins after the first lane 3 ASIC override defaults. A chunk-local reader cannot treat the visible lane 3 group as complete without consulting lines 5815-5831.
- `RAWCMN_DIG_MEM_CMN*` and `RAWCMNX_DIG_MEM_CMN*` entries are dense generated tables. Missing, reordered, or duplicated `B<n>_R<n>` names can be hard to detect through compilation alone if consumers reference only selected entries.
- Repeated values are expected. Zero defaults, `0x80`, `0xffff`, and short table opcodes/addresses recur heavily; duplicate-value checks are not useful without register-database context.
- Concrete lane defaults (`RAWLANE0`-`RAWLANE3`) and generic lane defaults (`LANEX`) coexist. Treating `LANEX` as an instance rather than a wildcard/default template may cause incorrect conclusions in merged analysis.
- The line range ends mid-`RAWCMNX_DIG_MEM_CMN4`, so bank-completeness checks must account for continuation in the next chunk.

## Unresolved Cross-Chunk References

- Lines 1-5831 contain the include guard, early NBIO/PCIe defaults, the start of `DWC_E12MP_PHY_X4_NS_X4_0`, lanes before lane 3, and the first lane 3 ASIC override defaults immediately before this chunk.
- Lines 8642-11465 continue `RAWCMNX_DIG_MEM_CMN4` after `B5_R16`, then cover later wildcard common-memory entries and the next major portion of this generated default header.
- Later chunks repeat the same generated DWC E12MP PHY pattern for `X4_1`, `X4_2`, and `X4_3`; cross-instance consistency cannot be fully checked from this chunk alone.
- Field-level meanings for the hex literals require the matching `nbio_6_1_sh_mask.h` definitions and/or the original AMD register database; this chunk only provides default values.
- Runtime use of these defaults is not visible in this chunk. The actual hardware access paths are in NBIO, PCIe, powerplay, and generated initialization consumers outside the requested range.


### chunk_fe6038f52b53_0004 lines 8642-11465

# Chunk Research: chunk_fe6038f52b53_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 8642-11465

## Scope

This chunk is a generated-style AMD NBIO 6.1 default-value header slice. It contains C preprocessor constants only: no functions, structs, enums, conditionals, storage, or executable statements are defined in this range.

The public surface is `#define smn..._DEFAULT <hex-value>` macros for NBIO/DXIO/PCS/DWC E12MP PHY reset/default values. The range has 2,806 default macro definitions and 6 visible `addressBlock` comments. It starts in the middle of the `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMNX_DIG_MEM_CMN4_B5` register-memory table and ends in the middle of `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_DIG_MEM_CMN6_B6`.

## APIs And Data Defined

The API is a compile-time macro namespace used by AMDGPU NBIO 6.1 code and register tooling:

- `smnDWC_E12MP_PHY_X4_NS_X4_0_*_DEFAULT` values for the tail of the first x4 PHY instance visible in this chunk.
- `smnDXIO_*`, `smnPCS_*`, `smnKPFIFO0_*`, and `smnKPNP_SNPS0_*` default constants for PCS/LCU/KP blocks.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_*_DEFAULT` values for the second x4 PHY instance visible in this chunk.

Major visible regions:

- Lines 8642-9325 continue the `X4_0` DWC E12MP PHY default table. The range begins at `RAWCMNX_DIG_MEM_CMN4_B5_R17`, continues through `CMN4_B6/B7`, full `CMN5_B0` through `CMN5_B7`, full `CMN6_B0` through `CMN6_B6`, and then exposes `RAWLANEX` PCS, FSM, AON, IRQ, PMA-transfer, TX-control, and RX-control defaults.
- Lines 9328-9363 define the `nbio_pipe_pcs_lcu_pcie_pcs_prime_phyx4_pcs_prime_dir` block: DXIO hardware/linkage defaults, PCS lane-group mapping, capability/aperture defaults, and soft-reset/LCU controls.
- Lines 9365-9371 define `nbio_lcu_kpfifo_kpfifo0_kpfifo_dir`: primary TX FIFO HSCID/control lane defaults and PCS/PMA soft reset.
- Lines 9374-9385 define `nbio_lcu_kpnp_kpnp0_kpnp_dir`: KPNP hardware version, PHY info, lane ID/request/status, PMA controls, PHY/lane soft-reset defaults, and reset control.
- Lines 9388-9423 define `nbio_pipe_pcs_pcs_core0_dir`: PCIe x16 PCS identity, global control defaults, and per-lane control values `LANE0_CONTROL` through `LANE15_CONTROL`.
- Lines 9426-9505 define `nbio_pipe_pcs_pcs_pciex16_gaskt_pcs_pciex16_gaskt_dir`: PCS gasket global controls, status, per-lane `CNTRL1`, and per-lane coefficient tables `COEFF1` through `COEFF3`.
- Lines 9508-11465 define most of `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns1_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map`: `X4_1` supervisor PLL/SSC/rtune defaults, complete lane 0 through lane 3 digital and analog defaults, raw common/lane PCS/FSM/AON/IRQ/PMA/TX/RX defaults, and common memory-table rows through `RAWCMN_DIG_MEM_CMN6_B6_R7`.

The DWC PHY lane subblocks are regular and lane-indexed. `LANE0`, `LANE1`, `LANE2`, and `LANE3` each expose ASIC override/input/output defaults, TX/RX power-state and timing values, RX VCO calibration, RX CDR/DPLL/adaptation defaults, RX stat counters/masks, analog TX/RX defaults, and TX/RX equalization/status defaults.

## Control Flow

There is no runtime control flow in this chunk. The order is generated register-map order:

1. Finish part of the `X4_0` DWC PHY default map.
2. Emit PCS/LCU/KPFIFO/KPNP/PCS-core/PCS-gasket default blocks.
3. Emit the `X4_1` DWC PHY default map until the chunk boundary cuts through `RAWCMN_DIG_MEM_CMN6_B6`.

Runtime sequencing lives in consumers such as NBIO initialization, power management, reset, link training, and register dump/debug paths. Those consumers decide whether these reset/default values are only documentation, sanity baselines, or write values for particular hardware programming sequences.

## State And Data Effects

This header slice has no direct state effects. It does not read or write MMIO/SMN registers, allocate memory, mutate driver objects, take locks, or branch.

The constants indirectly describe expected hardware reset/default state for PCIe PCS, DXIO linkage, LCU/KP plumbing, and DWC E12MP PHY common/lane registers. If used for programming or validation, incorrect defaults could affect PCIe lane mapping, link bring-up, PLL/SSC behavior, lane power states, RX adaptation, CDR/DPLL tuning, analog equalization, interrupt masking/clearing, reset behavior, and diagnostic status interpretation.

Most default values are 16-bit-looking payloads in 32-bit macro literals. The matching shift/mask file indicates many DWC E12MP PHY fields are 16-bit `DATA` or low-width bitfields, while PCS global defaults use wider 32-bit values such as `smnPCS_PCIEX16_GLOBAL_CONTROL0_DEFAULT` and lane coefficient defaults.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes `nbio/nbio_6_1_default.h` alongside `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and `nbio_6_1_smn.h`.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` includes this default header through the Vega10 powerplay include umbrella.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h` is the sibling SMN-address namespace that should map the same `smn...` register names to addresses.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h` is the sibling field-definition namespace. It defines masks/shifts for many names present here, including DWC E12MP PHY raw/common/lane fields.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h` is the sibling offset namespace for other NBIO register-access paths.
- Higher-level consumers use AMDGPU register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32`, `WREG32`, and field helpers from the included AMDGPU headers. This chunk itself does not call those helpers.

## Risks And Invariants

- Naming synchronization is the main invariant. A `*_DEFAULT` macro must correspond to the same register token in `nbio_6_1_smn.h` and the same field token in `nbio_6_1_sh_mask.h` where masks exist.
- The chunk boundary is mid-table at both ends. Local analysis must not treat `CMN4_B5` for `X4_0` or `CMN6_B6` for `X4_1` as complete within this report.
- DWC `RAWCMN*`/`RAWLANE*` memory tables are dense generated arrays in `CMN<n>_B<n>_R<n>` form. Off-by-one generation, row truncation, or instance-number drift can compile cleanly while changing PHY microcode/configuration defaults.
- The `X4_0` prefix uses `RAWCMNX` while the `X4_1` prefix uses `RAWCMN` in this visible range. That spelling difference appears generated and should not be normalized without checking the sibling address and mask headers.
- Per-lane groups should remain structurally identical across `LANE0` through `LANE3` unless hardware metadata intentionally differs. Manual edits risk breaking lane symmetry.
- PCS lane defaults encode lane identity and link-training coefficients. Misaligned `LANE<n>` values could affect lane ordering, equalization presets, or link stability.
- IRQ and reset default macros are only values; they do not encode read/write semantics. Consumers must know whether a register is read-only, write-one-to-clear, sticky, or side-effecting from hardware metadata outside this file.
- Default constants are not automatically applied by inclusion. Any code assuming inclusion initializes hardware would be wrong.

## Unresolved Cross-Chunk References

- The beginning of the `X4_0` DWC E12MP PHY map is before line 8642, including its address-block comment and earlier `RAWCMNX_DIG_MEM_CMN4_B5_R0` through `R16` entries.
- The rest of the `X4_1` DWC E12MP PHY map follows line 11465, including the remaining `RAWCMN_DIG_MEM_CMN6_B6` entries, later `CMN6` rows, and subsequent raw common/lane defaults.
- Other DWC PHY instances, if present in the same generated header, are outside this chunk and must be compared separately for instance-level symmetry.
- The exact numeric SMN addresses for these `smn...` names live in `nbio_6_1_smn.h`, not in this default header slice.
- Field-level meanings for these defaults live in `nbio_6_1_sh_mask.h`; this chunk names values but does not explain bit assignments.
- Actual read/write sequencing, hardware reset policy, and any validation against these defaults are in consumer C files such as `nbio_v6_1.c` and powerplay paths, outside this chunk.


### chunk_069c33731a34_0005 lines 11466-14274

# Chunk Research: chunk_069c33731a34_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 11466-14274

## Scope

This chunk is a generated-style AMDGPU NBIO 6.1 register-default header segment. It contains 2,800 C preprocessor `#define` constants ending in `_DEFAULT`; each macro gives the reset/default value for a hardware register in NBIO/LCU PIPE PCS, KPFIFO, KPNP, and DWC E12MP PHY X4 namespaces.

There are no functions, types, inline helpers, runtime variables, branches, loops, or preprocessor conditionals in this line range. The chunk is data-like API surface for other driver code that includes this header and uses these defaults when comparing, initializing, or documenting register state.

## APIs and Exposed Constants

The public API is a flat macro namespace of register default values. The main groups visible in this chunk are:

- `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_*`: the range begins inside the `RAWCMN_DIG_MEM_CMN6_B6` memory-bank table at `R8` through `R31`, then exposes common digital controls such as `DIG_CMN_CTL`, MPLLA/MPLLB bandwidth and spread-spectrum override inputs, and common raw-lane support.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWLANE{0,1,2,3}_*`: four repeated raw lane blocks for PHY instance `X4_1`. Each lane defines defaults for PCS TX/RX override paths, PCS in/out mirrors, adaptation acknowledgements and figures of merit, lane numbering, FSM monitor and fast-calibration controls, always-on AFE/DFE offsets, IRQ request/clear/mask registers, PMA transfer paths, TX/RX FSM controls, LOS/data-enable overrides, and adaptation/off-cancel status.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_SUPX_*`: supervisor/template defaults for PHY instance `X4_1`, including ID/refclock/MPLL override inputs, ASIC input mirrors, analog override outputs, MPLLA/MPLLB power-control timing thresholds, spread-spectrum settings, RTUNE controls, and analog MPLL/background/switch measurement defaults.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_LANEX_*`: a generic/template lane block for `X4_1`, covering ASIC TX/RX override inputs, per-lane TX and RX power states, power-up timing, loopback/BERT registers, RX VCO calibration, CDR/DPLL, adaptation control/status, RX statistics, digital-to-analog TX/RX override outputs, and analog TX/RX measurement/control defaults.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN{2,3,4,5,6}_B*_R*_DEFAULT`: the largest section in the chunk. It is a dense generated memory-bank table for common PHY micro-register defaults. Most symbols encode common-memory bank/register coordinates rather than semantic field names.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWLANEX_*`: generic/template raw-lane defaults mirroring the concrete `RAWLANE0` through `RAWLANE3` groups for PCS, FSM, AON, IRQ, PMA, and TX/RX control.
- `smnKPFIFO1_*`: defaults for `nbio_lcu_kpfifo_kpfifo1_kpfifo_dir`, including PRI TX FIFO HSCID, per-lane FIFO control for lanes 0-3, and PCS/PMA soft reset.
- `smnKPNP_SNPS1_*`: defaults for `nbio_lcu_kpnp_kpnp1_kpnp_dir`, including hardware/PHY/lane identification, lane request control/status, PMA control, PHY and lane soft reset, and reset control.
- `smnDWC_E12MP_PHY_X4_NS_X4_2_SUP_*` and `smnDWC_E12MP_PHY_X4_NS_X4_2_LANE{0,1,2,3}_*`: the beginning of PHY instance `X4_2`. This chunk covers the `SUP` block, full lane blocks for lanes 0-2, and the first part of lane 3 through `DIG_RX_STAT_STAT_CNT_0_DEFAULT`.

Representative nonzero defaults include PHY ID values (`IDCODE_LO` `0x000074cd`, `IDCODE_HI` `0x00000733`), refclock/MPLL overrides, power-state defaults (`TX_PSTATE_*`, `RX_PSTATE_*`), RX CDR controls, DPLL frequency/bounds, DFE/VDAC offset defaults commonly at `0x00000080`, lane soft reset at `0x000000ff`, and many calibration/timing constants.

## Control Flow

There is no executable control flow. Driver control flow using these constants is outside this chunk. The only ordering visible here is the generated declaration order: common raw-memory defaults, concrete lane defaults, generic lane/common templates, small LCU blocks, then the next PHY instance.

The repeated lane blocks imply a structural flow for consumers: code can select a concrete lane register family (`LANE0`-`LANE3` or `RAWLANE0`-`RAWLANE3`) or use template families (`LANEX`, `RAWLANEX`, `RAWCMNX`) if paired with address-generation logic from companion offset headers.

## State and Data Model

The software state modeled here is compile-time macro data only. The actual mutable state is hardware register state in NBIO/LCU/PCS PHY blocks.

The `_DEFAULT` suffix indicates reset or expected default register values. The values are 32-bit hexadecimal literals, mostly `0x00000000` with many nonzero calibration, timing, power-state, CDR, DPLL, spread-spectrum, and analog offset defaults. A quick count in the requested range shows `0x00000000` is the dominant value, followed by repeated analog centering offsets like `0x00000080`, control enables such as `0x00000001`, and generated memory-table words such as `0x000001af` and `0x000001b6`.

The naming convention encodes hierarchy:

- `smn` prefix: system-management-network register macro family.
- `DWC_E12MP_PHY_X4_NS_X4_{1,2}`: DesignWare E12MP PHY X4 instance.
- `SUP`, `SUPX`, `LANE<n>`, `LANEX`, `RAWLANE<n>`, `RAWLANEX`, `RAWCMN`, `RAWCMNX`: concrete versus template/common sub-blocks.
- `DIG`, `ANA`, `PCS`, `PMA`, `ASIC`, `FSM`, `AON`, `IRQ`, `TX`, `RX`, `CDR`, `DPLL`, `ADPTCTL`, `STAT`: functional register group.

## Dependencies

This file depends on companion generated NBIO register headers for offsets, masks, and field definitions. This chunk provides default values only; it does not define register addresses or field layouts. Consumers must pair these macros with the matching register-address macros from NBIO 6.1 offset headers and, where needed, shift/mask headers.

The DWC PHY groups depend on hardware-specific naming consistency across concrete and template blocks. For example, `LANEX`/`RAWLANEX` defaults mirror per-lane groups and must remain aligned with address-generation rules for lane indexing. The `X4_1` and `X4_2` instances also rely on matching generated offsets elsewhere in the same ASIC register set.

The small `KPFIFO1` and `KPNP_SNPS1` groups depend on LCU KPFIFO/KPNP register definitions not visible in this chunk. They appear between two PHY-instance sections and are not part of the DWC macro prefix.

## Risks

Because these are untyped preprocessor macros, the compiler cannot verify that a default is used with the correct register offset or lane instance. A copy/paste or generated-name mismatch could silently program a wrong PHY, lane, common-memory bank, or LCU register.

The highest-risk defaults are not the zero status fields but the nonzero control and calibration values: MPLLA/MPLLB settings, spread-spectrum controls, TX/RX power states and timing thresholds, CDR/DPLL constants, RTUNE and VCO calibration controls, DFE/VDAC offsets, lane reset defaults, and RX adaptation/statistics controls. Incorrect use could affect PCIe/PCS link training, lane power transitions, clocking, analog calibration, reset sequencing, or diagnostics.

The dense `RAWCMNX_DIG_MEM_CMN*_B*_R*` tables are especially opaque. Their names expose bank/register coordinates but not bit semantics, so review requires cross-referencing hardware specs or the matching generated address/mask files. Automated regeneration drift is a practical risk: a single shifted row or truncated bank sequence could be hard to detect in source review.

## Unresolved Cross-Chunk References

The requested range starts at line 11466 inside `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_DIG_MEM_CMN6_B6`; registers `R0` through `R7` for the same bank are immediately before this chunk, and earlier `RAWCMN` banks are outside the range.

The chunk ends at line 14274 in the middle of `smnDWC_E12MP_PHY_X4_NS_X4_2_LANE3_DIG_RX_STAT_*`. The remaining lane 3 RX statistic counters, digital/analog override outputs, analog TX/RX defaults, and the following `X4_2_RAWCMN` memory-bank table continue after this chunk.

The meaning of address-block comments and the register offsets for all macros are outside this slice. Runtime consumers that initialize NBIO PHY defaults, manipulate PCIe lane state, or compare reset values must be found in other driver files.


### chunk_32e1bde12030_0006 lines 14275-17085

# Chunk Research: chunk_32e1bde12030_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 14275-17085

## Scope

This chunk is a generated AMD NBIO 6.1 ASIC default-value header segment. It contains only C preprocessor definitions of reset/default constants; there are no functions, structs, enums, includes, runtime branches, or executable statements in the requested range.

The entire slice stays under the `smnDWC_E12MP_PHY_X4_NS_X4_2_..._DEFAULT` namespace and contributes 2,811 well-formed `#define` macros. The covered hardware area is a Synopsys/DesignWare-style E12MP PCIe PHY x4 instance, specifically the tail of lane 3 definitions, common RAWCMN memory/program tables and PLL controls, raw per-lane digital controls for lanes 0-3, supervisor/common analog controls, lane-generic `LANEX` controls, and the beginning of the `RAWCMNX` common memory/program tables.

The chunk starts mid-block at `smnDWC_E12MP_PHY_X4_NS_X4_2_LANE3_DIG_RX_STAT_STAT_CNT_1_DEFAULT` and ends mid-block at `smnDWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B0_R13_DEFAULT`.

## APIs And Register Families

The visible API is the macro namespace exported to NBIO/PCIE PHY code. Consumers include this generated header and use these names as symbolic default/reset values, normally alongside address constants from `nbio_6_1_offset.h`, SMN constants from `nbio_6_1_smn.h`, and field masks/shifts from `nbio_6_1_sh_mask.h`.

Major macro groups in this chunk:

- `LANE3_DIG_RX_STAT`, `LANE3_DIG_ANA_*`, and `LANE3_ANA_*` at lines 14275-14338. These finish lane 3 receive statistics, digital-to-analog override outputs, analog TX controls, analog RX controls, calibration muxes, ATB measurement registers, termination, slicer, CDR/AFE, and status defaults.
- `RAWCMN_DIG_MEM_CMN2` through `RAWCMN_DIG_MEM_CMN6` at lines 14339-15586. These are dense memory/table rows named `B<n>_R<n>`, mostly complete 8-bank by 32-row tables for CMN2-CMN5, plus CMN6 through bank 6.
- `RAWCMN_DIG_CMN_CTL`, `RAWCMN_DIG_MPLLA_*`, and `RAWCMN_DIG_MPLLB_*` at lines 15587-15593. These expose common control and MPLLA/MPLLB bandwidth and spread-spectrum override defaults.
- `RAWLANE0` through `RAWLANE3` at lines 15594-16065. Each raw lane repeats the same digital subfamilies: PCS override/status/lane-number defaults, FSM override and calibration status defaults, AON analog front-end/adaptation controls, IRQ controls, PMA overrides, TX controls, and RX controls.
- `SUPX_DIG_*` and `SUPX_ANA_*` at lines 16066-16138. These cover supervisor/shared PHY defaults such as ID code, refclk override, MPLLA/MPLLB digital override/status/spread-spectrum controls, ASIC/lane-level interfaces, analog PLL override/status outputs, RTUNE controls, and analog switch/BG controls.
- `LANEX_DIG_*` and `LANEX_ANA_*` at lines 16139-16303. These are lane-generic defaults for ASIC lane override/status, TX power/LBERT controls, RX power states, RX adaptation/filter/equalization/statistics controls, digital analog override outputs, and analog TX/RX measurement and calibration controls.
- `RAWCMNX_DIG_MEM_CMN2` through the beginning of `RAWCMNX_DIG_MEM_CMN5` at lines 16304-17085. CMN2-CMN4 are complete 8-bank by 32-row tables; CMN5 is partial, ending at `B0_R13`.

The defaults are mostly 16-bit-looking hexadecimal constants padded to 32-bit form. The most common values are `0x00000000`, `0x00000001`, `0x00000080`, `0x000001af`, `0x000001b6`, and table/control opcodes such as `0x0000080e`, `0x00000800`, `0x0000ffff`, and `0x000029ad`.

## Control Flow

There is no runtime control flow. The declarative flow is purely lexical:

1. The previous chunk leaves off in the middle of `LANE3_DIG_RX_*` definitions.
2. This chunk completes lane 3 status/analog defaults.
3. It moves through long common memory/program tables (`RAWCMN_DIG_MEM_*`), then common PLL controls.
4. It repeats a regular per-lane register layout for `RAWLANE0`, `RAWLANE1`, `RAWLANE2`, and `RAWLANE3`.
5. It defines shared supervisor/common defaults under `SUPX`.
6. It defines lane-generic `LANEX` defaults.
7. It starts the extended/common `RAWCMNX_DIG_MEM_*` tables and stops partway through `RAWCMNX_DIG_MEM_CMN5`.

The repeated families are patterned rather than algorithmic. C preprocessing does not loop over lanes or banks here; every default is an independent global macro.

## State

This chunk has no mutable program state. Its compile-time state is the set of preprocessor symbols it adds to any translation unit that includes the header.

Important encoded state includes:

- Default/reset values for PHY lane 3 receive statistic counters and status controls, including counters defaulted to zero and status/clock controls such as `CAL_COMP_CLK_CTL_DEFAULT` set to `0x00000019`.
- Analog and digital override defaults for lane 3, raw lanes, supervisor/common PLLs, and lane-generic controls. Most override outputs are zero, while selected calibration or analog defaults are nonzero, for example RX DAC/slicer/IQ controls, TX termination, CDR/AFE, and RX power-state defaults.
- Large embedded memory/program tables under `RAWCMN_DIG_MEM_*` and `RAWCMNX_DIG_MEM_*`. These contain structured rows and banks, not obvious scalar control defaults. Many repeated values such as `0x00000181`, `0x00000182`, `0x00000183`, `0x000001af`, `0x00000800`, `0x00000807`, `0x000029ad`, and branch-like/table-like constants appear across banks.
- Per-lane replicated defaults. `RAWLANE0` through `RAWLANE3` have the same register naming surface and broadly similar default values, but the constants should still be treated as generated per-lane data rather than inferred mechanically.
- Generic `LANEX` defaults that appear to represent lane-template controls distinct from numbered `RAWLANE*` instances.

Because these symbols are global preprocessor names, any wrong default affects all code compiled against this NBIO 6.1 generated header.

## Dependencies

This chunk depends on the surrounding generated ASIC register header set:

- `nbio_6_1_default.h` outside this range provides the copyright, include guard `_nbio_6_1_DEFAULT_HEADER`, earlier NBIO/PCIe/PHY default families, and later defaults after `RAWCMNX_DIG_MEM_CMN5_B0_R13_DEFAULT`.
- `nbio_6_1_sh_mask.h` defines bitfield shifts and masks for the same register names without the `smn` prefix and without `_DEFAULT`. For example, field masks exist for `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_DIG_RX_STAT_STAT_CNT_1`, `RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`, `LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, and `RAWCMNX_DIG_MEM_CMN5_B0_R13`.
- `nbio_6_1_offset.h` and `nbio_6_1_smn.h` are the likely companion sources for addresses or SMN offsets; this default header alone does not tell a consumer where a register lives.
- Runtime AMDGPU/NBIO code must decide when a reset/default constant should be compared, programmed, ignored, or used as documentation. This header itself performs no register access.
- Hardware semantics depend on the generated NBIO 6.1 register database. The names suggest PCIe PHY/SerDes state, PLL, RTUNE, AON, PMA, PCS, IRQ, TX/RX, and table-memory meanings, but the defaults do not explain access permissions or side effects.

## Risks And Edge Cases

- The line range is split across generated blocks. It starts after `LANE3_DIG_RX_STAT_STAT_CNT_0_DEFAULT` in the previous chunk and ends before the rest of `RAWCMNX_DIG_MEM_CMN5` in the next chunk.
- The dense `RAWCMN_DIG_MEM_*` and `RAWCMNX_DIG_MEM_*` rows look like generated microcode/table data. Manual edits, sorting, deduplication, or arithmetic reconstruction would be risky because repeated values may be intentional opcodes, addresses, literals, or table delimiters.
- Repeated lane families are similar but should not be assumed identical. Small generated differences in defaults such as lane numbers, status encodings, or calibration values may be meaningful.
- Several defaults encode reserved/all-ones/all-zero fields, such as `0x0000ffff`, `0x00008000`, `0x000003ff`, and `0x00000cff`. Writing these as operational values without consulting masks and hardware access rules could set reserved bits.
- Prefix naming is easy to confuse: `RAWCMN` and `RAWCMNX` are distinct families, and numbered `RAWLANE0..3` definitions are distinct from generic `LANEX` definitions.
- The file provides defaults, not offsets. A consumer that mistakes these constants for addresses would be incorrect even though the macro names include SMN-style prefixes.
- No compile-time validation checks that every `_DEFAULT` macro has a matching offset or mask definition. Cross-file consistency relies on the generator and build coverage.

## Unresolved Cross-Chunk References

- The beginning of the lane 3 RX statistic block, including earlier `LANE3_DIG_RX_STAT_*` and `LANE3_DIG_RX_ADPTCTL_*` defaults, is in chunk `chunk_069c33731a34_0005`.
- The remainder of `RAWCMNX_DIG_MEM_CMN5`, any subsequent `RAWCMNX` tables, and the file ending are in chunk `chunk_b1d898f7de06_0007` and later chunks.
- The full meaning of table rows like `RAWCMN_DIG_MEM_CMN2_B0_R0` and `RAWCMNX_DIG_MEM_CMN4_B7_R31` is not derivable from this default chunk alone.
- Address mappings and access paths for the macros require companion NBIO 6.1 offset/SMN headers and runtime AMDGPU NBIO/PCIe PHY code outside this chunk.
- Bit-level interpretation requires `nbio_6_1_sh_mask.h`; this chunk only records reset/default values.


### chunk_b1d898f7de06_0007 lines 17086-19901

# Chunk Research: chunk_b1d898f7de06_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 17086-19901

## Scope

This chunk is a generated AMD NBIO 6.1 default-value header slice. It contains 2,807 `#define` macros ending in `_DEFAULT`, each binding a generated register or register-memory symbolic name to a reset/default hexadecimal value. There are no C functions, structs, enums, or executable statements in the range.

The chunk starts mid-table inside `smnDWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B0_*`: lines 17072-17085 define earlier `B0_R0` through `B0_R13`, while this slice begins at `B0_R14`. It ends mid-register group at `smnDWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_IRQ_CTL_RX_PSTATE_IRQ_DEFAULT`; the remaining `RAWLANE1` interrupt clear/mask, PMA, TX, and RX control defaults continue after line 19901.

The visible address-block comments divide the chunk into:

- Continuation of the `X4_2` DWC E12MP PHY register defaults from a previous block.
- `nbio_lcu_kpfifo_kpfifo2_kpfifo_dir` at lines 17679-17685.
- `nbio_lcu_kpnp_kpnp2_kpnp_dir` at lines 17688-17699.
- `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns3_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map` beginning at line 17702.

## APIs and Data Surface

The public surface is preprocessor constants. The naming convention is:

- `smn..._DEFAULT` for SMN-addressed NBIO/PHY defaults.
- `smnDWC_E12MP_PHY_X4_NS_X4_2_*` for the tail of PHY instance `X4_2`.
- `smnDWC_E12MP_PHY_X4_NS_X4_3_*` for the start and large body of PHY instance `X4_3`.
- `smnKPFIFO2_*` and `smnKPNP_SNPS2_*` for KPFIFO/KPNP LCU blocks between the two PHY instance sections.

Major macro groups visible in this slice:

- `X4_2_RAWCMNX_DIG_MEM_CMN5` and `X4_2_RAWCMNX_DIG_MEM_CMN6`: bank/register-array defaults using `B<n>_R<n>` names. This chunk includes the tail of CMN5 and a complete CMN6 run, followed by common control/default overrides for MPLLA/MPLLB and RAW lane aggregate controls.
- `X4_2_RAWLANEX_DIG_*`: aggregate lane defaults for PCS transfer (`PCS_XF`), FSM fast-path/calibration status, always-on (`AON`) adaptation and DFE offset defaults, IRQ controls, PMA transfer overrides, and TX/RX control defaults.
- `KPFIFO2`: primary TX FIFO HSCID and per-lane control defaults plus `PCS_PMA_SOFT_RESET`.
- `KPNP_SNPS2`: KPNP hardware/version/PHY/lane request/status, PMA control, PHY/lane reset, and register reset control defaults.
- `X4_3_SUP_*`: supervisor digital/analog defaults, including ID code, reference clock and MPLL override inputs, ASIC inputs, analog status, MPLLA/MPLLB power-control timing, spread-spectrum clocking parameters, RTUNE config/status/set values, and analog measurement/control defaults.
- `X4_3_LANE0` through `X4_3_LANE3`: per-lane defaults for ASIC TX/RX override and ASIC-in/out paths, TX/RX power states and timing, LBERT controls, RX VCO/CDR/adaptation controls, DFE/slicer offsets, RX statistics, analog TX/RX override outputs, and analog measurement/control registers.
- `X4_3_RAWCMN_DIG_MEM_CMN2` through `CMN6`: dense common-memory bank/register default arrays, mostly `B0..B7` and `R0..R31` patterns depending on the CMN block.
- `X4_3_RAWCMN_DIG_*` and `X4_3_RAWLANE0/1_DIG_*`: common and raw-lane digital defaults for MPLLA/MPLLB bandwidth/SSC overrides, PCS TX/RX transfer overrides, FSM fast calibration/status, AON adaptation offsets, IRQ status/control, PMA transfer overrides, and TX/RX control defaults.

The values are plain integer literals. In this range, `0x00000000` dominates, but there are many nonzero defaults such as ID values, override defaults, DFE offset defaults (`0x00000080`), enabled/reset defaults (`0x00000001`), lane/PMA defaults, and generated memory-table values.

## Control Flow

There is no executable control flow. Including this header only makes macro constants available to the preprocessor.

Runtime flow is introduced by consumers that include this header with companion NBIO register headers. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes:

- `nbio/nbio_6_1_default.h`
- `nbio/nbio_6_1_offset.h`
- `nbio/nbio_6_1_sh_mask.h`
- `nbio/nbio_6_1_smn.h`

`sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` also includes the default, offset, and shift/mask NBIO headers. Actual read/modify/write behavior is therefore outside this chunk and depends on caller code choosing an address macro from the companion headers and optionally comparing against or programming these default constants.

## State and Hardware Meaning

This chunk describes hardware-visible reset/default state, not software-owned mutable state.

The `DWC_E12MP_PHY_X4_NS` names identify Synopsys/DesignWare E12MP x4 PHY-related NBIO blocks. The `X4_2` part appears to be a previous PHY instance continuing into this chunk; the `X4_3` part begins at a new address block and covers supervisor, lane, raw common, and raw lane register regions.

Important state clusters visible here include:

- Common PHY memory tables: `RAWCMNX_DIG_MEM_CMN5/CMN6` for `X4_2` and `RAWCMN_DIG_MEM_CMN2..CMN6` for `X4_3` encode generated bank/register defaults. Their `B<n>_R<n>` naming suggests microcoded or table-like hardware memory/register banks rather than individually documented C fields in this header.
- PLL and clocking state: `MPLLA`/`MPLLB` override, bandwidth, power-control timing, coarse-tune, skip-calibration, and SSC defaults control PHY clock source and spread-spectrum behavior.
- Lane power and calibration state: per-lane `TX_PWRCTL`, `RX_PWRCTL`, `RX_VCOCAL`, `RX_CDR`, and `RX_ADPTCTL` defaults cover lane power states, bring-up timing, VCO/CDR calibration, RX adaptation configuration, DFE taps, slicer levels, and status/statistics registers.
- PCS/PMA transfer state: `PCS_XF_*` and `PMA_XF_*` defaults define how PCS/PMA control and status signals are overridden or passed through on raw-lane paths.
- Always-on adaptation state: `DIG_AON_*` defaults include AFE/CTLE/VGA/DFE offset defaults, phase adjustment, RTUNE values, adaptation-done flags, and per-lane adaptation controls.
- Interrupt/reset state: `DIG_IRQ_CTL_*`, `KPFIFO2_PCS_PMA_SOFT_RESET`, `KPNP_SNPS2_KPNP_PHY_SOFT_RESET`, `KPNP_SNPS2_KPNP_LANE_SOFT_RESET`, and `KPNP_SNPS2_REG_RST_CTRL` expose reset and IRQ-related default values. This chunk only provides defaults; clear/ack side effects are not visible here.

## Dependencies

Direct compile-time dependencies are minimal because these are standalone macro definitions behind the file-level include guard. Practical use depends on:

- `nbio_6_1_smn.h` for SMN address constants matching the `smn...` names.
- `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h` for MMIO/register offset and bitfield shift/mask metadata used by NBIO callers.
- NBIO runtime code such as `nbio_v6_1.c` and PowerPlay/Vega10 include aggregation via `vega10_inc.h`.
- The generator or hardware register database that gives semantic meaning to dense names such as `RAWCMN_DIG_MEM_CMN*_B*_R*`; this header itself has no comments for individual memory-table entries.

The macro names are globally visible after inclusion. There is no namespace isolation beyond the generated prefixes.

## Risks and Gotchas

- The chunk boundaries are not semantic boundaries. It starts in the middle of `X4_2_RAWCMNX_DIG_MEM_CMN5_B0` and ends in the middle of `X4_3_RAWLANE1_DIG_IRQ_CTL`, so adjacent chunks are required for complete per-block accounting.
- `RAWCMNX` and `RAWCMN` are both present. `X4_2` uses `RAWCMNX`/`RAWLANEX` aggregate-style names in this range, while `X4_3` uses `RAWCMN` and numbered `RAWLANE0/1` names. Scripts that normalize names too aggressively can collapse distinct generated blocks.
- Dense `B<n>_R<n>` memory-table names are easy to treat as regular scalar registers, but the regular numbering suggests ordered table contents where sequence and completeness may matter.
- Several default values look like control bits with side effects if written to hardware, such as reset, IRQ clear/status, PMA/PCS override, and calibration controls. The header does not indicate whether a default is safe to write after boot or only documents reset state.
- `0x00000000` is very common, but nonzero values are not rare. Assuming zero defaults for omitted or repeated register groups would silently lose important ID, PLL, adaptation, reset, and offset values.
- Lane groups are repetitive but not necessarily interchangeable. `LANE0..LANE3` and `RAWLANE0/1` have similar-looking fields; incorrect instance substitution could target a valid but wrong lane.
- The generated macro surface can hide semantic differences between status, override input, override output, ASIC input/output, and analog measurement registers because all are represented as identical preprocessor integer constants.

## Unresolved Cross-Chunk References

- Lines before 17086 contain the start of `smnDWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B0_R0` through `R13`; this chunk starts at `R14`.
- The address-block comment for the initial `X4_2` PHY section is outside this line range, so the exact generated block label for the continued `X4_2` material must be taken from a prior chunk.
- Lines after 19901 continue `smnDWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_IRQ_CTL_*` with adaptation IRQs, clear fields, IRQ mask, PMA transfer defaults, TX control, and RX control definitions.
- The companion address and bitfield headers are needed to map these default constants to actual register offsets and field masks. This chunk alone cannot show which defaults are used by active NBIO code paths.
- Hardware enum meanings for MPLL settings, PCS/PMA override encodings, lane power states, RX adaptation values, DFE/slicer offsets, and reset/IRQ semantics are not defined in this header.


### chunk_c684b6cff9de_0008 lines 19902-22340

# Chunk Research: chunk_c684b6cff9de_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 19902-22340

## Scope

This chunk is the tail of the generated NBIO 6.1 default-value header. It contains only preprocessor `#define` constants and generated `// addressBlock:` comments, followed by the file's closing `#endif` for `_nbio_6_1_DEFAULT_HEADER`.

The range starts in the middle of the DWC E12MP PHY X4 namespace for `smnDWC_E12MP_PHY_X4_NS_X4_3_*`. It then completes several PHY default families, defines LCU KPFIFO/KPNP defaults, enumerates per-VF NBIF/BIF defaults for VF0 through VF15, and ends with Syshub indirect MMREG defaults. There are no C functions, structs, enums, inline helpers, assignments, loops, or runtime branches in this range.

## APIs And Data Defined

The chunk exports 2,332 compile-time default-value macros:

- `smnDWC_E12MP_PHY_X4_NS_X4_3_*_DEFAULT` macros dominate the chunk. They cover the remainder of `RAWLANE1`, complete `RAWLANE2` and `RAWLANE3`, generic `RAWLANEX`, `LANEX`, `SUPX`, and a large `RAWCMNX_DIG_MEM_*` table. These constants describe default PHY digital/analog, PCS/PMA, AON, FSM, IRQ, TX/RX control, calibration, PLL, retune, and microcode/memory table values.
- `smnKPFIFO3_*_DEFAULT` macros under `nbio_lcu_kpfifo_kpfifo3_kpfifo_dir` define six default values for primary TX FIFO HSCID, lane 0-3 FIFO controls, and PCS/PMA soft reset.
- `smnKPNP_SNPS3_*_DEFAULT` and `smnKPNP_SNPS3_REG_RST_CTRL_DEFAULT` macros under `nbio_lcu_kpnp_kpnp3_kpnp_dir` define eleven KPNP PHY information, lane request, PMA control, and reset defaults.
- `mmBIF_BX_DEV0_EPF0_VF{0..15}_*_DEFAULT` macros define a repeated default contract for all 16 virtual functions of device 0 endpoint function 0. Each VF has a `SYSPFVFDEC` group with `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`, plus a `BIFPFVFDEC1` group with BME/atomic status, doorbell self-ring GPA aperture, HDP coherency flush, GPU HDP flush request/done, transaction pending, transmit/receive mailbox buffer dwords, mailbox control/interrupt control, and `BIF_VMHV_MAILBOX`.
- `ixSYSHUB_MMREG_IND_*_DEFAULT` macros under `syshub_mmreg_ind_syshubind` define Syshub clock-gating, dynamic shutdown, QoS, client-control, idle/timer/scratch/mask, DMA/HST clock-domain, and NIC400 fabric defaults.

Most default values are zero. Notable non-zero defaults in this chunk include:

- DWC PHY lane/PCS/PMA/control values such as `PCS_XF_TX_OVRD_IN` `0x0000005b`, `PCS_XF_TX_OVRD_IN_1` `0x00000f07`, `PCS_XF_RX_OVRD_IN` `0x0000008c`, `PMA_XF_LANE_OVRD_IN/OUT` `0x00000003`, `TX_CTL_TX_FSM_CTL` `0x000000de`, `RX_CTL_RX_LOS_MASK_CTL` `0x00000107`, and `RX_CTL_RX_DATA_EN_OVRD_CTL` `0x00007d09`.
- AON analog offset defaults, frequently `0x00000080`, RX IQ/slicer controls `0x00000007`, DFE tap defaults `0x00000800`, and IRQ reset-return request defaults `0x00000001`.
- KPNP PMA/reset defaults: `PMA_CONTROL1` `0x000000b1`, `PMA_CONTROL2` `0x00000004`, `LANE_SOFT_RESET` `0x000000ff`, and `REG_RST_CTRL` `0x00000001`.
- Per-VF `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` is consistently `0x00000100`; most other VF defaults are zero.
- Syshub defaults such as `DMA_CLK*_SW*_SYSHUB_QOS_CNTL` `0x0000001e`, DMA client controls `0x20200000`, `SYSHUB_CG_CNTL` `0x00082000`, `SYSHUB_HP_TIMER` and `DS_CTRL2_*` `0x00000100`, `SYSHUB_MGCG_CTRL_*` `0x00000080`, and `SYSHUB_SCRATCH` `0x00000040`.

These macros are values only. Offsets, masks, shifts, and SMN addressing live in sibling generated headers such as `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and `nbio_6_1_smn.h`.

## Control Flow

There is no runtime control flow. The only preprocessor control-flow element visible in this chunk is the closing `#endif` at the end of the file.

The practical consumer flow is indirect:

1. AMDGPU or PowerPlay code includes `nbio_6_1_default.h`, usually alongside offset and mask headers.
2. Consumers select a `_DEFAULT` macro when they need a generated reset/default value for NBIO 6.1 hardware.
3. Runtime register access code combines those values with register offsets, masks, and hardware access paths defined outside this chunk.

The repeated VF groups imply no loop in the header itself. Any loops over VF indices, PHY lanes, mailbox dwords, or Syshub clients must be implemented by consuming code or generated tables elsewhere.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes. It affects compilation by adding macro names to the translation unit's preprocessor namespace.

The hardware state represented by the constants includes:

- PCIe/SerDes PHY state for DWC E12MP raw lanes and generic lane/common blocks, including reset, power, calibration, TX/RX adaptation, PCS/PMA override, interrupt, PLL, and internal memory-table defaults.
- LCU FIFO and KPNP PHY reset/control defaults.
- SR-IOV/virtual-function-facing BIF state for VF0-VF15, including MM index/data windows, doorbell GPA aperture control, HDP flush tracking, transaction pending, and PF/VF mailbox buffers.
- Syshub fabric, clock-domain, QoS, client-control, clock-gating, idle/timer, and NIC400 defaults.

Changing these constants would not directly mutate hardware at include time, but it can change later driver writes or comparisons if consumers use the generated defaults for initialization, reset validation, debugging, or register table construction.

## Dependencies

- The include guard `_nbio_6_1_DEFAULT_HEADER` is opened earlier in the same file and closed by this chunk.
- Direct include sites found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`. The same consumers include or pair this file with `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h`.
- Additional NBIO 6.1 users, such as `mxgpu_ai.c`, `psp_v3_1.c`, and display resource code, include the offset and mask headers but not necessarily this default header directly.
- Macro name prefixes encode the access/address space expected by consumers: `smn*` for SMN-style NBIO/PHY symbols, `mm*` for MMIO register default symbols, and `ix*` for indexed Syshub MMREG defaults.
- The generated address-block comments are metadata for humans and tooling. The latter part of the chunk has explicit markers for KPFIFO, KPNP, each VF `SYSPFVFDEC`/`BIFPFVFDEC1` block, and Syshub; the DWC PHY part begins before a visible marker in this range.
- Direct `rg` checks for representative macros in this chunk found definitions in generated headers but no ordinary source use for the sampled DWC, KPNP, VF10 doorbell, or Syshub defaults. This suggests many entries are exported for generated completeness, table generation, diagnostics, or out-of-tree users rather than active in-tree C references.

## Risks And Invariants

- Numeric fidelity is the main invariant. These values are hardware reset/default contracts for a specific NBIO generation; changing one can silently misinitialize or misvalidate the wrong hardware behavior.
- Macro spelling is also API. Token-pasting, generated tables, or external users may rely on exact names such as `RAWLANEX`, `VF15`, `DOORBELL_SELFRING_GPA_APER_CNTL`, or `SYSHUB_MMREG_IND`.
- The line range starts mid-family. Lines before 19902 define earlier `RAWLANE1` defaults; reviewing this chunk alone does not provide the complete lane-1 default set.
- The DWC PHY block contains highly patterned but not semantically interchangeable data. Repetition across `RAWLANE2`, `RAWLANE3`, and `RAWLANEX` should not be mechanically normalized without checking the upstream hardware register database.
- The `RAWCMNX_DIG_MEM_CMN*` table contains dense opaque constants that likely encode PHY firmware/microsequencer or register-memory defaults. Their values should be treated as atomic generated data rather than inferred C logic.
- Per-VF blocks must remain aligned across VF0-VF15. A missing or shifted macro in one VF group could break generated lookup patterns even if ordinary C source does not reference it directly.
- The final `#endif` is structurally important. Removing or moving it would break the include guard and can cause compile failures or duplicate macro diagnostics.
- Manual edits risk divergence from AMD's generated register database and from related NBIO generation headers, including `nbio_2_3_default.h` and `nbio_7_0_default.h`, where some similarly named defaults also appear.

## Unresolved Cross-Chunk References

- Earlier chunks define the include guard opening, license, earlier NBIO 6.1 default families, and the beginning of `smnDWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_*`.
- The exact address-block marker for the DWC PHY family is outside this line range; this chunk starts after that marker and inside the lane-1 IRQ/PMA/TX/RX defaults.
- The offset, shift/mask, and SMN address definitions corresponding to these defaults are in sibling generated headers outside this chunk.
- Runtime code that decides when to program defaults, compare reset values, manage SR-IOV VF mailboxes, handle HDP flushes, or control Syshub clock/QoS state is outside this header.
- Any hardware documentation explaining opaque DWC `RAWCMNX_DIG_MEM_*` constants, PHY calibration values, and Syshub/NIC400 fabric semantics is not present in this chunk.
- There is no following content in this source file after the Syshub defaults and closing `#endif`; cross-chunk continuation only exists backward.

