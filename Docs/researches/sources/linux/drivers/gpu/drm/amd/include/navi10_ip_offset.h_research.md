# Research: sources/linux/drivers/gpu/drm/amd/include/navi10_ip_offset.h

## Purpose

`navi10_ip_offset.h` is a generated-style AMDGPU register base map for the Navi 10 ASIC family. It gives consumers a consistent way to translate an IP block plus instance and segment number into the base offset used when forming MMIO register addresses.

The file is data-only: it declares fixed-size containers for IP base offsets, initializes one static `IP_BASE` object per hardware block, and mirrors those values as preprocessor constants named `<BLOCK>_BASE__INST<n>_SEG<m>`.

## Important APIs and Data Structures

The local shape is:

- `MAX_INSTANCE` is `6`.
- `MAX_SEGMENT` is `6`.
- `struct IP_BASE_INSTANCE` contains `unsigned int segment[MAX_SEGMENT]`.
- `struct IP_BASE` contains `struct IP_BASE_INSTANCE instance[MAX_INSTANCE]` and is marked `__maybe_unused`.

Important static base tables include `ATHUB_BASE`, `CLK_BASE`, `DF_BASE`, `DCN_BASE`, `FUSE_BASE`, `GC_BASE`, `HDP_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIO_BASE`, `OSSSYS_BASE`, `RSMU_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, and `VCN_BASE`.

The matching macro API is the large family of constants such as `GC_BASE__INST0_SEG0`, `NBIO_BASE__INST0_SEG3`, or `VCN_BASE__INST0_SEG1`. These constants are useful for generated register headers or code paths that cannot conveniently index a `struct IP_BASE`.

## Control Flow

There is no executable control flow. Inclusion exposes data definitions and macros. Runtime users select the appropriate base either by directly naming a macro or by indexing a static table:

1. Choose an IP block, such as `GC_BASE` or `MMHUB_BASE`.
2. Choose an instance index from `0` through `5`.
3. Choose a segment index from `0` through `5`.
4. Add the selected base to an IP-specific register offset elsewhere in the driver.

Most entries are zero because Navi 10 exposes only a small number of populated base segments per IP block.

## Dependencies

The header depends on kernel or driver context providing `__maybe_unused`; it does not define that annotation itself. It uses plain C integer constants and does not include other headers.

The values are meaningful only when paired with register offset headers and AMDGPU MMIO access helpers outside this file. The structure layout is repeated in related ASIC-specific offset headers, so consumers must avoid including incompatible offset headers in the same translation unit if duplicate type or object names would collide.

## Integration Points

The integration surface is the AMDGPU register access path for Navi 10 blocks. Code generated from AMD register databases can include this header with per-block register definitions and use constants such as `GC_BASE__INST0_SEG1` to form full register addresses.

The static `IP_BASE` objects also support table-based access patterns, where common logic can receive a block base object and look up `instance[i].segment[j]`. `RSMU_BASE` is present for the SMU-related register aperture, while `VCN_BASE` is the video codec block naming used in this Navi 10 map.

## Risks

The main risk is silent hardware misaddressing. A wrong base offset can make a register read or write hit the wrong IP block or an unmapped region, causing feature failures, hangs, or misleading diagnostics.

The file defines generic names such as `MAX_INSTANCE`, `MAX_SEGMENT`, `struct IP_BASE`, and `GC_BASE`; including multiple ASIC offset headers together may create redefinition conflicts. Zero is also both a valid-looking numeric base and the sentinel for absent segments, so users must know from block context whether a zero segment is meaningful.

## Test and Build Signals

There are no local unit tests in this header. Useful signals are successful compilation of AMDGPU translation units that include the Navi 10 register headers, absence of macro/type redefinition errors, and runtime smoke coverage that reads stable registers from blocks such as GC, MMHUB, SMUIO, and VCN on Navi 10 hardware or emulation.

Because the file is data-only, build validation mostly catches syntax and symbol conflicts; hardware or register-level tests are required to catch incorrect offsets.
