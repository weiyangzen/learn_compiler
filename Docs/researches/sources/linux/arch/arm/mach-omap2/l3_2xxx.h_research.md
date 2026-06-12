# Research: sources/linux/arch/arm/mach-omap2/l3_2xxx.h

## Purpose
Publishes the OMAP2 L3 firewall connection ID used to identify the Display Subsystem (DSS) as an initiator on the OMAP2xxx interconnect firewall.

## Important APIs/Data Structures
- `#define OMAP2_L3_CORE_FW_CONNID_DSS 8`

## Control Flow
Header only. It contributes a constant used by other code that programs or reasons about L3 firewall policy.

## Dependencies
- None beyond the C preprocessor and consumers that understand OMAP firewall register programming.

## Integration Points
- Intended for low-level interconnect/firewall code elsewhere in the OMAP platform layer.
- The naming convention matches related L3/L4 firewall headers for other generations, so callers can switch on SoC family and use the matching constant set.

## Risks
- Single-value headers like this are easy to overlook when firewall layouts evolve.
- There is no local validation; incorrect use would surface only as access-control failures at runtime.

## Test/Build Signals
- Header-only, with no self-tests.
- Successful compilation of firewall-related consumers is the main build signal.
