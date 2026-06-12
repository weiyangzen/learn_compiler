# Research: sources/linux/include/dt-bindings/arm/ux500_pm_domains.h

## Purpose
Defines power-domain IDs for the ST-Ericsson Ux500 platform.

## Important APIs/Data Structures
`DOMAIN_VAPE` is domain 0 and `NR_DOMAINS` is computed as one past the last domain.

## Control Flow
Device trees reference the domain ID; PM-domain provider/consumer code uses the numeric value to attach devices to the VAPE domain.

## Dependencies
Self-contained binding constants.

## Integration Points
Integrates Ux500 DT power-domain references with the platform PM domain provider.

## Risks
The ID space is tiny but still ABI. Adding domains should update `NR_DOMAINS` without changing `DOMAIN_VAPE`.

## Test/Build Signals
Build signals are DTS inclusion. Runtime signals include devices attaching to the expected Ux500 PM domain.
