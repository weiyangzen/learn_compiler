# Research: sources/linux/drivers/gpu/drm/amd/include/aldebaran_ip_offset.h

## Purpose

This generated-style header describes base-address maps for AMD Aldebaran IP blocks. It provides both structured `IP_BASE` tables and per-instance/per-segment macros so register code can compose block-relative offsets into ASIC-specific MMIO or indirect register addresses.

## Important APIs/Data Structures

- `MAX_INSTANCE` is `7` and `MAX_SEGMENT` is `6`, defining the dimensions of every base-address table in the file.
- `struct IP_BASE_INSTANCE` stores six segment base values for one IP instance.
- `struct IP_BASE` stores up to seven `IP_BASE_INSTANCE` entries and is marked `__maybe_unused` to avoid warnings in translation units that include only the macros.
- Static base tables include `ATHUB_BASE`, `CLK_BASE`, `DBGU_IO0_BASE`, `DF_BASE`, `FUSE_BASE`, `GC_BASE`, `HDP_BASE`, `IOAGR0_BASE`, `IOAPIC0_BASE`, `IOHC0_BASE`, `L1IMUIOAGR0_BASE`, `L1IMUPCIE0_BASE`, `L2IMU0_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIO_BASE`, `OSSSYS_BASE`, `PCIE0_BASE`, `SDMA0_BASE` through `SDMA4_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, `VCN_BASE`, `WAFL0_BASE`, `WAFL1_BASE`, and `XGMI0_BASE` through `XGMI2_BASE`.
- Matching macros follow the `IP_BASE__INSTn_SEGm` naming pattern for direct preprocessor use.

## Control Flow

- There is no executable control flow. Inclusion defines constants and static const tables.
- Consumers select an IP block, instance index, and segment index, then add a register offset from a block-specific register header to the selected base.
- Zero segment entries indicate absent or unused mappings for that instance/segment combination.

## Dependencies

- The file depends on C compilation context that defines `__maybe_unused`, normally through kernel/compiler headers included earlier by AMDGPU sources.
- It has no local includes and no function dependencies.
- It is paired conceptually with register offset and mask headers for the named IP blocks; those headers provide register-relative offsets while this file provides Aldebaran base addresses.

## Integration Points

- AMDGPU ASIC initialization and register accessor macros use these constants to target Aldebaran-specific IP instances.
- Multi-instance blocks such as SDMA, CLK, WAFL, and XGMI consume the instance rows to address replicated hardware blocks.
- Cross-IP code can use the common `struct IP_BASE` shape shared by other ASIC offset headers, allowing generated register helpers to switch tables by ASIC family.

## Risks

- The header defines generic names `MAX_INSTANCE`, `MAX_SEGMENT`, `struct IP_BASE_INSTANCE`, and `struct IP_BASE`; including multiple ASIC offset headers in one translation unit could collide if guards do not prevent overlap.
- Incorrect generated base values would silently redirect register accesses to wrong hardware regions.
- The table and macro representations must stay consistent. A mismatch between a static table value and its corresponding macro would create hard-to-debug differences between consumers.
- Zero is used both as a real numeric base and as an absent segment marker depending on context, so consumers must know which mappings are valid for a block.

## Test/Build Signals

- Build signal: translation units including this header should compile without unused-variable warnings because tables are annotated `__maybe_unused`.
- Static sanity signal: `MAX_INSTANCE * MAX_SEGMENT` macro coverage should match the initialized table shape for each IP block.
- Runtime signal: register reads using Aldebaran base tables should match expected hardware IDs and status registers for each IP block.
- Failure signal: early ASIC bring-up failures, register timeouts, or reads returning all-zero/all-one values can indicate bad base selection.
