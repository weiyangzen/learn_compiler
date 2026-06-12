# Research: sources/linux/drivers/gpu/drm/amd/include/navi14_ip_offset.h

## Purpose

`navi14_ip_offset.h` is the AMDGPU IP base offset map for Navi 14 hardware. It exposes the address bases for each IP block so register definitions can be converted from block-relative offsets into full MMIO offsets.

The file is generated-style, with static `IP_BASE` tables followed by a full macro expansion for every block, instance, and segment slot.

## Important APIs and Data Structures

The header defines:

- `MAX_INSTANCE` as `7`.
- `MAX_SEGMENT` as `5`.
- `struct IP_BASE_INSTANCE`, containing `segment[MAX_SEGMENT]`.
- `struct IP_BASE`, containing `instance[MAX_INSTANCE]` and marked `__maybe_unused`.

The populated block tables are `ATHUB_BASE`, `CLK_BASE`, `DF_BASE`, `DIO_BASE`, `DMU_BASE`, `DPCS_BASE`, `FUSE_BASE`, `GC_BASE`, `HDA_BASE`, `HDP_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIF0_BASE`, `OSSSYS_BASE`, `PCIE0_BASE`, `SDMA_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, `USB0_BASE`, and `UVD0_BASE`.

The exported macro API is the same `<BLOCK>_BASE__INST<n>_SEG<m>` pattern. Many values match the Navi 12 map, but some important entries differ, including `MP1_BASE` and `PCIE0_BASE`.

## Control Flow

There is no executable logic. The inclusion-time behavior is declaration of constants. External code uses either:

- compile-time macros such as `PCIE0_BASE__INST0_SEG0`; or
- table lookups such as `PCIE0_BASE.instance[0].segment[0]`.

Address construction happens outside this file by adding one of these base offsets to a register's block-relative offset.

## Dependencies

The only direct external symbol assumption is `__maybe_unused`. Numeric types are plain `unsigned int` and C integer typedef-free macros.

The file is coupled to the AMDGPU register database for Navi 14. It should be consumed with the matching Navi 14 register headers and not mixed casually with other ASIC offset headers because the type and object names are not ASIC-prefixed.

## Integration Points

Integration points include AMDGPU MMIO helpers, generated register headers, and ASIC-specific initialization paths that select Navi 14 register bases. Blocks covered by the map span graphics (`GC_BASE`), memory hub and controller (`MMHUB_BASE`, `UMC_BASE`), firmware processors (`MP0_BASE`, `MP1_BASE`), display (`DMU_BASE`, `DPCS_BASE`), system and thermal management (`SMUIO_BASE`, `THM_BASE`), PCIe and NBIF (`PCIE0_BASE`, `NBIF0_BASE`), audio and USB (`HDA_BASE`, `USB0_BASE`), and media decode (`UVD0_BASE`).

The map preserves separate static tables and macros so both generic table-based accessors and generated register macros can use the same source constants.

## Risks

The main risk is using a similar ASIC's offset file by mistake. Navi 14 is close to Navi 12 in structure, but `MP1_BASE` and `PCIE0_BASE` demonstrate that similar headers can encode different apertures.

Because absent segments are represented as zero, callers need hardware knowledge to avoid treating every zero value as an intentionally accessible base. Incorrect base constants can produce hard-to-debug MMIO faults, failed firmware communication, broken display/media setup, or incorrect power-management readings.

## Test and Build Signals

Useful build signals are successful compilation of Navi 14 AMDGPU units using the generated register headers and no duplicate symbol errors from mixed offset headers. Runtime signals include successful ASIC bring-up, firmware communication through MP blocks, valid PCIe/NBIF register reads, memory-controller discovery, and stable media/display register access.

The file itself contains no assertions or tests, so only integration and hardware-facing validation can prove the values are correct.
