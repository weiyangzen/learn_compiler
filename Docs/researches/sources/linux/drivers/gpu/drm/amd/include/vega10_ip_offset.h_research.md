# Research: sources/linux/drivers/gpu/drm/amd/include/vega10_ip_offset.h

## Purpose

This generated-style header provides Vega10 register block base offsets for AMDGPU IPs. It lets other register headers and driver code compute chip-specific MMIO register addresses by combining a per-IP base, an instance index, a segment index, and register-relative offsets.

## Important APIs/data structures

- `MAX_INSTANCE` is `5`, and `MAX_SEGMENT` is `5`; all table shapes and `*_INST*_SEG*` macros follow those bounds.
- `struct IP_BASE_INSTANCE` stores `unsigned int segment[MAX_SEGMENT]`.
- `struct IP_BASE` stores `struct IP_BASE_INSTANCE instance[MAX_INSTANCE]`.
- Static `const struct IP_BASE __maybe_unused` tables define bases for IP blocks including `NBIF_BASE`, `NBIO_BASE`, `DCE_BASE`, `DCN_BASE`, `MP0_BASE`, `MP1_BASE`, `MP2_BASE`, `DF_BASE`, `UVD_BASE`, `VCN_BASE`, `DBGU_BASE`, `DBGU_NBIO_BASE`, `DBGU_IO_BASE`, `DFX_DAP_BASE`, `DFX_BASE`, `ISP_BASE`, `SYSTEMHUB_BASE`, `L2IMU_BASE`, `IOHC_BASE`, `ATHUB_BASE`, `VCE_BASE`, `GC_BASE`, `MMHUB_BASE`, `RSMU_BASE`, `HDP_BASE`, `OSSSYS_BASE`, `SDMA0_BASE`, `SDMA1_BASE`, `XDMA_BASE`, `UMC_BASE`, `THM_BASE`, `SMUIO_BASE`, `PWR_BASE`, `CLK_BASE`, and `FUSE_BASE`.
- Matching preprocessor constants such as `NBIF_BASE__INST0_SEG0`, `GC_BASE__INST0_SEG1`, and `CLK_BASE__INST4_SEG0` expose the same values for macro-based register definitions.

## Control flow

There is no executable control flow. Inclusion exposes compile-time constants and static const data. Runtime users choose an IP block, instance, and segment externally and then read either the table entry or the corresponding macro.

## Dependencies

- Depends on compiler support for header guards and C aggregate initialization.
- Uses `__maybe_unused`, so including translation units must provide the kernel attribute macro before or through surrounding AMDGPU/kernel headers.
- Uses only primitive integer data in this file; no functions are called.

## Integration points

- Integrates with Vega10/Navi-era AMDGPU register headers that expect `IP_BASE` tables or `*_BASE__INST*_SEG*` macros.
- The shared names `IP_BASE_INSTANCE` and `IP_BASE` mean this header should not be included together with another offset header defining different `MAX_INSTANCE` or `MAX_SEGMENT` in the same preprocessing scope unless that pattern is already guarded by the surrounding generated headers.
- IP block aliases matter: `NBIF_BASE` and `NBIO_BASE` share values, `DCE_BASE` and `DCN_BASE` share display bases, and `UVD_BASE` and `VCN_BASE` share video decode bases.

## Risks

- Incorrect offsets directly target wrong MMIO windows, which can break register access or touch unrelated hardware blocks.
- The table contains comments for some blocks marked "not exist" or "this file does not contain registers"; users must not assume every nonzero-looking block name has usable registers.
- `CLK_BASE` is multi-instance while many other blocks are single-instance with zero-filled entries; code that blindly iterates all instances must treat zeros as absent bases.
- `MAX_INSTANCE`/`MAX_SEGMENT` are generic names and can collide with other generated offset headers if inclusion order is not controlled.

## Test/build signals

- Build signal is successful compilation of consumers that include this header and resolve `__maybe_unused`.
- Useful static checks are that each static table has exactly five instances and five segment entries, and that the macro values mirror the table initializers.
- Runtime validation would come indirectly from successful Vega10 register access during AMDGPU initialization, clock/power management, display, SDMA, video, and memory-hub bring-up.
