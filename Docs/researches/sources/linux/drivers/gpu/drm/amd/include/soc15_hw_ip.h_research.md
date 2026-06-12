# Research: sources/linux/drivers/gpu/drm/amd/include/soc15_hw_ip.h

## Purpose

This header defines numeric hardware IP identifiers for SOC15-family AMD GPU and platform blocks. The values label hardware blocks such as graphics, display, memory hubs, SDMA engines, power management, PCIe, USB, and management processors so discovery, interrupt, register, and driver code can speak a common ID vocabulary.

## Important APIs/Data Structures

- The file is a pure macro map. It defines `*_HWID` constants and no functions or structs.
- Core GPU and multimedia IDs include `GC_HWID`, `UVD_HWID`, `VCN_HWID`, `VCE_HWID`, `SDMA0_HWID`, `SDMA1_HWID`, `MMHUB_HWID`, `ATHUB_HWID`, and `HDP_HWID`.
- Platform and infrastructure IDs include `MP0_HWID`, `MP1_HWID`, `THM_HWID`, `SMUIO_HWID`, `FUSE_HWID`, `NBIF_HWID`, `PCIE_HWID`, `DF_HWID`, `UMC_HWID`, `USB_HWID`, and `SYSTEMHUB_HWID`.
- Display-related aliases include values for `DCI_HWID`, `DCO_HWID`, `DIO_HWID`, `DMU_HWID`, `DCEAZ_HWID`, `DAZ_HWID`, `DDCL_HWID`, and `SST_HWID`.
- `VCN_HWID` aliases `UVD_HWID`, preserving compatibility where newer VCN naming maps onto the older UVD hardware ID value.

## Control Flow

There is no runtime control flow. Inclusion is guarded by `_soc15_hw_ip_HEADER`; downstream code uses the macro constants in comparisons, switch cases, discovery-table parsing, or IP-block selection logic.

The implicit lookup flow is identity based: hardware discovery or driver code obtains a numeric hardware ID, compares it with these constants, then binds the matching block-specific implementation or register map.

## Dependencies

The header has no includes and depends only on the C preprocessor. It is intended to be included by AMDGPU SOC/IP discovery and block-management code that already provides the surrounding type definitions and access helpers.

The numeric IDs depend on AMD's hardware contract. They must remain consistent with firmware discovery tables, generated register offset headers, and other ASIC-family enumeration headers.

## Integration Points

- SOC15 IP discovery code can map discovered hardware IDs to driver IP blocks using constants such as `GC_HWID`, `SDMA0_HWID`, `VCN_HWID`, and `UMC_HWID`.
- Register offset headers, including ASIC-specific files such as `sienna_cichlid_ip_offset.h`, complement this file by providing address bases for the IP blocks named here.
- Interrupt and scheduling code may use these IDs to associate events or engine instances with driver subsystems, though interrupt client IDs are separately defined in `soc15_ih_clientid.h`.
- Compatibility aliases such as `VCN_HWID == UVD_HWID` are integration points for code that supports both legacy and renamed multimedia blocks.

## Risks

- Numeric IDs are ABI-like hardware constants. Renumbering a macro or changing an alias can break discovery matching across ASICs.
- Some names are legacy or overlapping by design, especially `UVD_HWID` and `VCN_HWID`. New code must avoid assuming that a different block name always means a different numeric ID.
- This header does not encode instance counts, versions, or base addresses. Consumers that infer more than identity from these constants risk binding the wrong behavior.
- The file mixes GPU, display, platform, and fabric IDs. A broad include may hide subsystem ownership mistakes if new users compare against a plausible but wrong ID.

## Test/Build Signals

- Compile coverage through AMDGPU/SOC15 builds validates that all referenced `*_HWID` macros still exist.
- Discovery-path tests or boot logs that enumerate SOC15 IP blocks are useful behavioral signals: the discovered IDs should resolve to expected block names and driver implementations.
- Alias-sensitive paths should be checked where code handles both UVD and VCN naming, because `VCN_HWID` intentionally expands to `UVD_HWID`.
