# Research: sources/linux/arch/arm/mach-omap2/l3_3xxx.h

## Purpose
Defines the OMAP3 L3 firewall initiator ID associated with the Display Subsystem, for use when programming or checking OMAP3 interconnect firewall permissions.

## Important APIs/Data Structures
- `#define OMAP3_L3_CORE_FW_INIT_ID_DSS 29`

## Control Flow
Header only. It exists as a constant namespace rather than executable logic.

## Dependencies
- None locally; practical use depends on firewall-management code understanding OMAP3 register layouts.

## Integration Points
- Complements `l3_2xxx.h`, `l4_2xxx.h`, and `l4_3xxx.h` so callers can select generation-specific interconnect IDs.

## Risks
- A single wrong initiator ID can produce subtle permission bugs that are hard to diagnose from the consumer side.
- The header gives no semantic context beyond DSS, so readers still need the TRM or firewall code to know where it is applied.

## Test/Build Signals
- No runtime path in this file.
- Build coverage depends entirely on downstream firewall or display-related code referencing the symbol.
