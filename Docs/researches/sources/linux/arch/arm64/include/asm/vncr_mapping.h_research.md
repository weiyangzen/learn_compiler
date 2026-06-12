# Research: sources/linux/arch/arm64/include/asm/vncr_mapping.h

## Purpose
- Defines byte offsets for virtualized system registers stored in an ARM64 VNCR page.

## Important APIs/data structures
- A dense constant table maps register names such as `VNCR_VTTBR_EL2`, `VNCR_SCTLR_EL1`, `VNCR_ICH_LR*`, and `VNCR_MPAM*` to byte displacements.

## Control flow
- There is no runtime control flow; users index into a VNCR page with these constant offsets.

## Dependencies
- The file is self-contained, but it implicitly depends on the architecture's VNCR layout definition remaining stable.

## Integration points
- Consumed by virtualization code that marshals guest-visible sysreg state into the VNCR backing page.

## Risks
- Offset drift is high risk because code will still compile while reading or writing the wrong register slot.
- The comment notes offsets are byte displacements, so callers that assume register indices rather than bytes will misaddress the page.

## Test/build signals
- Build-time only; validation usually comes from KVM and nested-virtualization behavior rather than direct tests of this header.
