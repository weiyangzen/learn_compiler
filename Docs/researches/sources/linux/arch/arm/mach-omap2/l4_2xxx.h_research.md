# Research: sources/linux/arch/arm/mach-omap2/l4_2xxx.h

## Purpose
Provides OMAP2420 L4 firewall region identifiers for Display Subsystem components on the L4 CORE interconnect.

## Important APIs/Data Structures
- Region constants:
- `OMAP2420_L4_CORE_FW_DSS_CORE_REGION`
- `OMAP2420_L4_CORE_FW_DSS_DISPC_REGION`
- `OMAP2420_L4_CORE_FW_DSS_RFBI_REGION`
- `OMAP2420_L4_CORE_FW_DSS_VENC_REGION`
- `OMAP2420_L4_CORE_FW_DSS_TA_REGION`

## Control Flow
Header only. Consumers use these numeric region IDs when applying or checking L4 firewall permissions.

## Dependencies
- None in-file; external firewall code must map these IDs onto actual register programming sequences.

## Integration Points
- Part of the same family of interconnect/firewall constants as `l3_2xxx.h` and `l4_3xxx.h`.
- Likely consumed by DSS or security setup code outside this subset.

## Risks
- Region numbers are hardware-contract values; mistakes would break only specific sub-block access and may be misdiagnosed as peripheral failure.
- This header only covers DSS-related regions, so partial use can give a false sense of full firewall coverage.

## Test/Build Signals
- Header-only, no standalone execution.
- Build confidence comes from successful inclusion by firewall or DSS-support code.
