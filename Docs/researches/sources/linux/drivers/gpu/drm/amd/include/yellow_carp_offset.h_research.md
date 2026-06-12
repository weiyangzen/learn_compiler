# Research: sources/linux/drivers/gpu/drm/amd/include/yellow_carp_offset.h

## Purpose

This header provides Yellow Carp IP block base offsets for AMDGPU register access. It maps each hardware IP block to instance and segment base addresses used by chip-specific register definitions.

## Important APIs/data structures

- `MAX_INSTANCE` is `7`, and `MAX_SEGMENT` is `6`.
- `struct IP_BASE_INSTANCE` holds six segment offsets and is marked `__maybe_unused`.
- `struct IP_BASE` holds seven instances and is also marked `__maybe_unused`.
- Static `const struct IP_BASE` tables include `ACP_BASE`, `ATHUB_BASE`, `CLK_BASE`, `DBGU_IO_BASE`, `DCN_BASE`, `DPCS_BASE`, `DF_BASE`, `FCH_BASE`, `FUSE_BASE`, `GC_BASE`, `HDP_BASE`, `IOHC0_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `MP2_BASE`, `NBIO_BASE`, `OSSSYS_BASE`, `PCIE_BASE`, `SDMA0_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, and `VCN_BASE`.
- Preprocessor constants mirror the tables, for example `ACP_BASE__INST0_SEG0`, `CLK_BASE__INST6_SEG1`, `PCIE_BASE__INST3_SEG1`, and `UMC_BASE__INST1_SEG3`.

## Control flow

This is a data-only header. There are no functions, branches, or loops. Runtime behavior comes from external consumers selecting base offsets by IP, instance, and segment.

## Dependencies

- Requires `__maybe_unused` to be defined by the kernel compilation environment.
- Depends on generated register consumers agreeing with seven-instance, six-segment dimensions.
- Uses only C aggregate initialization and integer constants.

## Integration points

- Integrates with Yellow Carp display, clock, memory, fabric, PCIe, audio, video, SDMA, SMU, and NBIO register definitions.
- `CLK_BASE` is heavily multi-instance, carrying seven clock-controller instances with two active segment slots each.
- `PCIE_BASE` has active entries across four instances, each with two segment bases.
- `UMC_BASE` has active bases in two instances and multiple segments, reflecting a more distributed memory-controller map than many single-instance blocks.
- `DCN_BASE` and `DPCS_BASE` intentionally share the same base map.

## Risks

- Zero entries mean absent segments or instances in most contexts, but zero can also appear in real address maps; consumer logic must not infer too much without IP-specific knowledge.
- Generic macro/type names can collide with other offset headers.
- The header is sparse but large, making manual review error-prone; table and macro copies can diverge.
- Yellow Carp has many high address bases such as `0x024...`, `0x04EC0000`, and `0x11000000`; truncation or incorrect register-space assumptions would be costly.

## Test/build signals

- Successful AMDGPU compilation for Yellow Carp consumers is the main build signal.
- Static generated-file validation should ensure every `*_BASE__INST*_SEG*` macro matches the corresponding table initializer and that all tables are seven by six.
- Runtime validation comes from successful Yellow Carp register access across display, SMU, VCN, SDMA, PCIe, UMC, and clock paths.
