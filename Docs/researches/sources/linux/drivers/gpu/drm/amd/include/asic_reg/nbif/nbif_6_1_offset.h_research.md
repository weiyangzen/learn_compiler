# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_offset.h

## Purpose

`nbif_6_1_offset.h` is a generated AMDGPU register-offset header for the NBIF 6.1 block. It assigns symbolic names to PCI configuration-space, MMIO, indirect-indexed, strap, reset, RAS, GPUIOV, SYSHUB, GDC, SION, and MSI-X table offsets used by driver code and companion register bitfield headers. The file contains no executable logic; its value is the stable mapping between hardware register names and numeric offsets for this ASIC generation.

The header is protected by `_nbif_6_1_OFFSET_HEADER` and is intended to be included by low-level AMDGPU code that reads or writes NBIF-related registers through existing register access helpers. Many entries carry `// duplicate`, indicating aliases or generated duplicates shared across address blocks, access paths, or register views.

## Important APIs and Data Structures

The primary "API" is the macro namespace:

- `cfg*` macros define byte offsets in PCI endpoint configuration space, including standard PCI IDs, BARs, PM, PCIe capabilities, MSI/MSI-X, AER, ACS, ATS, PASID, SR-IOV, and AMD GPUIOV vendor-specific capability locations.
- `mm*` macros define MMIO register indices. Most have a paired `<name>_BASE_IDX` macro that selects the AMDGPU register base aperture, commonly `0` for legacy BIF/PF/VF windows and `3` for large MMIO/SMN-style ranges.
- `ix*` macros define indirect or indexed register offsets used with index/data portals such as `mmPCIE_INDEX`/`mmPCIE_DATA`, `mmSYSHUB_INDEX`/`mmSYSHUB_DATA`, and other ASIC-specific access paths.
- Section comments declare generated address blocks and base addresses, for example `bif_cfg_dev0_epf0_bifcfgdecp`, `bif_bx_pf_SYSDEC`, `bif_rst_bif_rst_regblk`, `bif_misc_bif_misc_regblk`, `pciemsix_amdgfx_MSIXTDEC`, and `syshub_mmreg_ind_syshubind`.

Notable register groups include:

- PCIe endpoint configuration and extended capabilities from `cfgVENDOR_ID` through SR-IOV and GPUIOV vendor-specific capability registers.
- Bridge and shadow/SUM index-data windows such as `mmSUB_BUS_NUMBER_LATENCY`, `ixSHADOW_COMMAND`, `ixSUC_INDEX`, `ixSUM_INDEX`, and matching data registers.
- GDC and SION traffic-control registers, including A2S/S2A controls, doorbell ranges, burst targets, time slots, and pool-credit allocation registers.
- SYSHUB direct and indirect register aliases for clock, QoS, clock-gating, idle, timer, and scratch controls.
- BIF system, endpoint, downstream, PF/VF, mailbox, doorbell, coherency flush, BACO, power, and transaction-pending registers.
- RCC configuration, straps, peer ranges, requester ID restore, PFC restore, and IOV function identifier registers.
- Reset and interrupt status/mask registers for PF FLR, VF FLR, D3 hot to D0, power, and device state handling.
- MSI-X vector-table and pending-bit-array offsets, both as MMIO-style `mmGFXMSIX_*` aliases and independent `ixPCIEMSIX_*` table entries.

## Control Flow

There is no runtime control flow in this file. The preprocessor control flow is limited to:

- The top-level include guard, which prevents repeated macro definitions.
- A local `#ifndef mmRCC_IOV_FUNC_IDENTIFIER` guard around `mmRCC_IOV_FUNC_IDENTIFIER` and its base-index macro, which avoids redefining the symbol when another included register header has already supplied the same generated name.

At runtime, control flow belongs to consumers that choose an access method:

- Direct MMIO users combine an `mm*` register index and its `_BASE_IDX` with AMDGPU register read/write helpers.
- Indirect users write an `ix*` offset into an index register and then read or write the paired data register.
- PCI configuration users pass `cfg*` offsets into PCI config-space accessors or into ASIC-specific config decode paths.
- MSI-X setup code may use vector-table offsets to program address, data, and control fields for each vector.

## Dependencies

This header has no C type, function, or library dependencies. It depends on the broader AMDGPU register-header convention:

- Companion headers normally provide bit masks, shifts, and field values for the symbolic offsets defined here.
- Driver code is expected to know whether a macro is byte-addressed, dword-indexed, directly mapped, or indirect-indexed for its access path.
- The `_BASE_IDX` values depend on AMDGPU register-access infrastructure that maps logical base indices to MMIO apertures.

Because the header is generated from AMD hardware register descriptions, its correctness depends on those source descriptions and on the generator preserving address block aliases without collapsing meaningful duplicate names.

## Integration Points

This file integrates with the AMDGPU DRM driver's ASIC-specific register access layer. It provides names used by code that initializes PCIe/NBIF behavior, configures doorbells, handles virtualization and SR-IOV/GPUIOV paths, manages BACO and power-state transitions, services FLR and D3/D0 reset events, and reads diagnostic or RAS state.

Important integration surfaces include:

- PCIe capability setup and discovery through `cfgPCIE_*`, `cfgMSI_*`, `cfgMSIX_*`, `cfgPCIE_SRIOV_*`, and related capability offsets.
- Doorbell and mailbox programming through `mmBIF_DOORBELL_*`, `mmDOORBELL_SELFRING_*`, `mmMAILBOX_*`, and GPUIOV vendor-specific config entries.
- Coherency and flush coordination through `mmHDP_REG_COHERENCY_FLUSH_CNTL`, `mmHDP_MEM_COHERENCY_FLUSH_CNTL`, `mmGPU_HDP_FLUSH_REQ`, and `mmGPU_HDP_FLUSH_DONE`.
- Reset and power-management paths through `ixHARD_RST_CTRL`, `ixBIF_PF_FLR_RST`, `ixBIF_PF0_VF_FLR_RST`, `ixDEV0_PF*_D3HOTD0_RST_CTRL`, and interrupt status/mask registers.
- SYSHUB/GDC/SION tuning and diagnostics through direct and indirect `ixSYSHUB*`, `mmA2S_*`, `ixSION_*`, and `ixGDC_RAS_*` definitions.
- MSI-X vector programming through `ixPCIEMSIX_VECT0_*` through `ixPCIEMSIX_VECT31_*` and `ixPCIEMSIX_PBA`.

## Risks

The main risk is incorrect register addressing. A wrong offset, base index, or access path can silently read unrelated hardware state or write a destructive control register. The dense duplicate aliases make this especially easy when a consumer picks a similarly named `cfg`, `mm`, or `ix` macro without matching it to the required access mechanism.

Several registers intentionally share numeric offsets because they represent overlapping PCI capability fields, width-dependent MSI layouts, generated aliases, or packed subfields. Consumers must not infer uniqueness from macro names. Examples include MSI data/mask aliases and DPA substate fields sharing offsets with other endpoint-power registers.

The header also mixes different units and windows. PCI config-space `cfg*` values are byte offsets, many `mm*` values are register indices, some high `mm*` values carry base index `3`, and `ix*` values are typically indirect offsets relative to their address block. Treating these as interchangeable would break hardware access.

Because this file lacks bit definitions, using it alone is insufficient for safe programming of fields. Callers need the matching mask/shift header and hardware sequencing rules from the relevant AMDGPU component.

## Test and Build Signals

There are no standalone tests for this header and no functions to exercise directly. Useful validation signals are:

- A kernel or AMDGPU driver build that includes NBIF 6.1 support without macro redefinition errors or missing register symbols.
- Compile coverage of files that include this header together with companion mask/shift headers.
- Hardware or simulator bring-up logs showing successful PCIe config access, doorbell setup, SR-IOV/GPUIOV initialization, reset handling, and MSI-X interrupt programming on NBIF 6.1 hardware.
- Static review for generated-header consistency, including preservation of include guards, `_BASE_IDX` pairs for `mm*` entries, and intentional duplicate aliases.

