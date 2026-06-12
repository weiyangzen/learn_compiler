# Research: sources/linux/drivers/gpu/drm/amd/include/cyan_skillfish_ip_offset.h

## Purpose

This generated-style header defines the IP block base-address map for Cyan Skillfish AMD GPU hardware. It lets ASIC-specific register code translate an IP block, instance, and segment into the base offset used before adding per-register offsets from other generated register headers.

## Important APIs/Data Structures

- `MAX_INSTANCE` is `6` and `MAX_SEGMENT` is `5`, setting the dimensions for every base table in this file.
- `struct IP_BASE_INSTANCE` stores one instance's segment bases and is marked `__maybe_unused`.
- `struct IP_BASE` stores six `IP_BASE_INSTANCE` entries and is also marked `__maybe_unused`.
- Static base tables cover `ATHUB_BASE`, `CLK_BASE`, `DF_BASE`, `DMU_BASE`, `FUSE_BASE`, `GC_BASE`, `HDP_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIO_BASE`, `OSSSYS_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC0_BASE`, and `UVD0_BASE`.
- Macro aliases follow `IP_BASE__INSTn_SEGm`, duplicating the table values for preprocessor-style users.

## Control Flow

There is no executable control flow. Inclusion creates constants, and consumers choose a table, instance, and segment at compile time or through generated access helpers. Zero entries mark absent instances or unmapped segments.

## Dependencies

The header relies on the kernel build environment for `__maybe_unused` and does not include other files. It is conceptually paired with Cyan Skillfish register offset/mask headers that provide offsets within each IP block.

## Integration Points

AMDGPU ASIC initialization, register read/write helpers, power-management setup, display/video block bring-up, and memory-controller code can use these bases when the runtime ASIC is Cyan Skillfish. The table form supports code paths that index by instance and segment, while the macros support generated direct register definitions.

## Risks

The generic names `MAX_INSTANCE`, `MAX_SEGMENT`, `struct IP_BASE_INSTANCE`, and `struct IP_BASE` can conflict if multiple ASIC offset headers are included in one translation unit. Table values and macro values must remain synchronized. A wrong base offset usually compiles cleanly but can cause register programming failures, timeouts, or misdetected hardware capabilities.

## Test/Build Signals

Build signal: translation units including this file should compile without redefinition conflicts or unused static warnings. Static sanity signal: all base macros should fit six instances by five segments. Runtime signal: Cyan Skillfish register reads should return expected IP version and status values during ASIC discovery and block initialization.
