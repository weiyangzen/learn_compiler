# Research: sources/linux/drivers/gpu/drm/amd/include/arct_ip_offset.h

## Purpose

This generated-style header describes IP block base-address maps for the ARCT AMD GPU family. It supplies structured base tables and per-instance/per-segment macros that register accessor code can use to locate block-relative registers on this ASIC.

## Important APIs/Data Structures

- `MAX_INSTANCE` is `8` and `MAX_SEGMENT` is `6`, defining the dimensions for all base-address tables in this header.
- `struct IP_BASE_INSTANCE` stores six segment base values and is marked `__maybe_unused`.
- `struct IP_BASE` stores eight instances and is also marked `__maybe_unused`.
- Static base tables cover `ATHUB_BASE`, `CLK_BASE`, `DF_BASE`, `FUSE_BASE`, `GC_BASE`, `HDP_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIF0_BASE`, `OSSSYS_BASE`, `PCIE0_BASE`, `SDMA0_BASE` through `SDMA7_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, `UVD_BASE`, `DBGU_IO_BASE`, and `RSMU_BASE`.
- Macro definitions follow the `IP_BASE__INSTn_SEGm` pattern for every instance and segment.

## Control Flow

- There is no executable control flow; including the header defines constants and static tables.
- Consumers choose an IP base, instance, and segment, then add register-relative offsets from the relevant IP register header.
- Zero-valued segment entries represent unmapped or unused segments for a given instance.

## Dependencies

- Requires `__maybe_unused` to be available from the kernel/compiler include environment.
- Does not include other headers and does not define functions.
- Conceptually pairs with ARCT-compatible register offset headers that define offsets inside each IP block.

## Integration Points

- AMDGPU ASIC-specific register access paths use these constants when targeting ARCT hardware.
- Multi-instance SDMA support is prominent: ARCT defines SDMA0 through SDMA7 base tables.
- Shared generated access code can rely on the common `IP_BASE`/`IP_BASE_INSTANCE` shape also used by other ASIC offset headers.

## Risks

- Generic names such as `MAX_INSTANCE`, `MAX_SEGMENT`, and `struct IP_BASE` can collide if multiple ASIC offset headers are included together.
- Generated table values and corresponding macros must remain synchronized.
- Register access failures from bad base addresses may appear as downstream hardware timeouts rather than compile errors.
- Consumers must distinguish absent zero mappings from valid base-zero regions where the ASIC uses segment zero.

## Test/Build Signals

- Build signal: translation units should compile without unused static-constant warnings.
- Static sanity signal: each listed IP block should have eight instances and six macro segments matching `MAX_INSTANCE`/`MAX_SEGMENT`.
- Runtime signal: ARCT hardware register reads using these bases should return expected IP version, status, or capability values.
- Failure signal: invalid base mappings may surface during ASIC initialization, SDMA bring-up, interrupt setup, or power-management register programming.
