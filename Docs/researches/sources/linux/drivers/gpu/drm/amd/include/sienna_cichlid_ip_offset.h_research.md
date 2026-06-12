# Research: sources/linux/drivers/gpu/drm/amd/include/sienna_cichlid_ip_offset.h

## Purpose

This header provides the Sienna Cichlid ASIC register base-address map used by AMDGPU SOC15-era register-access code. It is a generated-style hardware contract: each IP block has up to seven instances, and each instance has up to five segment base offsets. Consumers combine these base offsets with block-specific register offsets from other headers to address the correct MMIO register space for this ASIC family.

## Important APIs/Data Structures

- `MAX_INSTANCE` is `7`, fixing the maximum indexed IP instances represented by this table.
- `MAX_SEGMENT` is `5`, fixing the maximum base segments per instance.
- `struct IP_BASE_INSTANCE` contains `unsigned int segment[MAX_SEGMENT]`.
- `struct IP_BASE` contains `struct IP_BASE_INSTANCE instance[MAX_INSTANCE]` and is marked `__maybe_unused`, which allows this generated header to define many static constants without warning in translation units that only need macros.
- Static `const struct IP_BASE` objects are provided for IP blocks including `ATHUB`, `CLK`, `DF`, `DIO`, `DCN`, `DPCS`, `FUSE`, `GC`, `HDA`, `HDP`, `MMHUB`, `MP0`, `MP1`, `NBIO`, `OSSSYS`, `PCIE0`, `SDMA0`, `SDMA1`, `SMUIO`, `THM`, `UMC`, `USB0`, and `VCN`.
- Mirrored macros such as `GC_BASE__INST0_SEG1`, `UMC_BASE__INST6_SEG1`, and `VCN_BASE__INST1_SEG2` expose the same numeric offsets for preprocessor-oriented register definitions.

## Control Flow

There is no executable control flow. Inclusion is guarded by `_sienna_cichlid_ip_offset_HEADER`; after inclusion, register-access code can choose either table-style access through `IP_BASE.instance[i].segment[j]` or macro-style access through `<IP>_BASE__INST<instance>_SEG<segment>`.

The data layout implies the lookup flow used by consumers: choose an IP block, choose an instance index, choose a segment index, then add a register-local offset. Zero-valued slots are placeholders for absent instances or absent segments and must not be interpreted as valid MMIO bases unless the corresponding hardware block really uses zero as a meaningful base.

## Dependencies

The header relies on the build environment defining `__maybe_unused`; in the Linux tree that normally comes from compiler-attribute headers included before generated AMD headers are consumed. It has no direct `#include` statements and no function dependencies.

The constants are meaningful only with companion AMDGPU register and ASIC headers that define per-block register offsets and SOC/IP discovery identities. This file itself does not define hardware IDs, register field masks, interrupt IDs, or access helpers.

## Integration Points

- AMDGPU register accessor macros and generated register headers can use the `<IP>_BASE__INSTx_SEGy` constants to construct concrete register addresses for Sienna Cichlid.
- Table users can refer to `ATHUB_BASE`, `GC_BASE`, `UMC_BASE`, and similar `struct IP_BASE` objects when code wants indexable instance/segment lookup.
- The file pairs naturally with SOC15 hardware ID definitions such as `soc15_hw_ip.h`, because the hardware discovery layer needs both identity (`GC_HWID`, `SDMA0_HWID`, etc.) and address layout (`GC_BASE`, `SDMA0_BASE`, etc.).
- Multi-instance blocks are explicitly represented: `CLK_BASE` and `UMC_BASE` populate all seven instances, while `VCN_BASE` has two populated instances. Most other blocks have only instance 0 populated.

## Risks

- The file is dense generated data; manual edits are high risk because a single wrong offset can redirect MMIO accesses to the wrong hardware register range.
- There is duplication between the `struct IP_BASE` initializers and the individual `#define` macros. Any update must keep both representations synchronized.
- Zero placeholders are ambiguous to casual readers because some real base values, such as `NBIO_BASE__INST0_SEG0` and `PCIE0_BASE__INST0_SEG0`, are also zero. Consumers need block-specific knowledge rather than treating all zero slots as absent.
- `MAX_INSTANCE` and `MAX_SEGMENT` are global shape constraints for the table. Adding a block that needs more instances or segments requires changing the dimensions and auditing all users that assume the current bounds.

## Test/Build Signals

- A normal kernel or AMDGPU build is the primary validation signal: this header should compile cleanly wherever it is included, with no unused-constant warnings because the `struct IP_BASE` type carries `__maybe_unused`.
- Header self-consistency can be checked by comparing each `static const struct IP_BASE` initializer against its matching `<IP>_BASE__INSTx_SEGy` macro values.
- Functional confidence comes from ASIC bring-up or register-access tests that touch representative blocks, especially multi-instance blocks such as `UMC`, `CLK`, and `VCN`.
