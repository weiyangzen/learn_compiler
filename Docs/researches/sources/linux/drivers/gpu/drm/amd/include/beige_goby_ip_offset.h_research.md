# Research: sources/linux/drivers/gpu/drm/amd/include/beige_goby_ip_offset.h

## Purpose

`beige_goby_ip_offset.h` provides Beige Goby ASIC IP block base-address data for AMDGPU register access. It defines a uniform instance/segment matrix and then publishes both structured `static const struct IP_BASE` tables and per-instance/per-segment macros for each IP block.

The file is generated-style hardware metadata rather than logic. It lets register headers or driver code calculate concrete MMIO addresses by combining an IP base segment with per-block register offsets.

## Important APIs/Data Structures

- `MAX_INSTANCE` is `7`, and `MAX_SEGMENT` is `6`; every IP block is represented as up to seven instances, each with up to six base segments.
- `struct IP_BASE_INSTANCE` contains `unsigned int segment[MAX_SEGMENT]`.
- `struct IP_BASE` contains `struct IP_BASE_INSTANCE instance[MAX_INSTANCE]`.
- Static base tables include `ATHUB_BASE`, `CLK_BASE`, `DBGU_IO0_BASE`, `DF_BASE`, `DIO_BASE`, `DCN_BASE`, `DPCS_BASE`, `FUSE_BASE`, `GC_BASE`, `HDA_BASE`, `HDP_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIO_BASE`, `OSSSYS_BASE`, `PCIE0_BASE`, `SDMA0_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, and `VCN0_BASE`.
- Macro exports follow the pattern `<IP>_BASE__INST<n>_SEG<m>`, for example `GC_BASE__INST0_SEG0`, `NBIO_BASE__INST0_SEG5`, or `UMC_BASE__INST1_SEG1`. These mirror the structured tables and support preprocessor-based register address definitions.

## Control Flow

There is no executable control flow. The implied lookup flow is:

1. Select an IP block, instance, and segment for the Beige Goby device.
2. Read the base address from either the structured `IP_BASE` table or the matching macro.
3. Add a register-specific offset from another IP register header.
4. Access the resulting MMIO/register address through AMDGPU register I/O helpers.

Zero entries represent absent or unused instances/segments and must not be treated as valid bases without context.

## Dependencies

- The header is self-contained and uses only basic C integer types.
- It depends semantically on generated AMD IP register headers using matching IP names and segment semantics.
- Consumers must know the ASIC family is Beige Goby; the base values are not portable to other AMD GPU ASICs.

## Integration Points

- Register-definition headers can include or pair with this file to build `mm*`, `reg*`, or block-specific address constants.
- AMDGPU initialization and IP block code can use the `IP_BASE` tables to select per-instance register windows for graphics, display, SDMA, UMC, SMU I/O, PCIe/NBIO, multimedia, thermal, and hub blocks.
- Debug or register dump tooling can use the macros to resolve human-readable block names to hardware addresses.

## Risks

- Wrong ASIC selection is high risk: these base addresses are specific to Beige Goby and can produce invalid MMIO accesses on other hardware.
- The duplication between structured tables and macros must remain exact. If one representation changes and the other does not, different consumers can compute different addresses.
- Zero is overloaded as a missing segment and can also be a plausible hardware base in some contexts; callers need ASIC/IP metadata to distinguish valid and absent ranges.
- The fixed `MAX_INSTANCE` and `MAX_SEGMENT` dimensions constrain consumers. Code must bounds-check instance and segment indexes rather than trusting external input.
- Generated formatting makes manual edits error-prone; updates should come from the same hardware database that generated the file.

## Test/Build Signals

- Compile coverage verifies the `IP_BASE` type and all expected `<IP>_BASE__INST*_SEG*` macros exist for Beige Goby register headers.
- Hardware probe on Beige Goby should successfully initialize IP blocks and read known registers from the derived addresses.
- Register dump comparisons against AMD hardware documentation or generated golden data can catch shifted or stale base values.
- Negative validation should confirm consumers do not index beyond seven instances or six segments and do not blindly access zero-valued absent segments.
