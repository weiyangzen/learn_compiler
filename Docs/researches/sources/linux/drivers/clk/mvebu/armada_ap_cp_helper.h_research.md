# Research: sources/linux/drivers/clk/mvebu/armada_ap_cp_helper.h

## Purpose
- Declares the public helper used by Armada AP/CP clock drivers to derive unique exported clock names.

## Important APIs/Data Structures
- Forward-declares `struct device` and `struct device_node`.
- Declares `char *ap_cp_unique_name(struct device *dev, struct device_node *np, const char *name);`

## Control Flow
- Header-only interface; no runtime logic beyond establishing the shared naming contract.

## Dependencies
- Minimal: only relies on forward declarations to avoid unnecessary header coupling.

## Integration Points
- Included by AP806, AP CPU, and CP110 clock/system-controller drivers.

## Risks
- The interface returns dynamically managed strings, so callers rely on devm lifetime semantics from the implementation.

## Test/Build Signals
- Build signal: shared interface glue for the AP/CP helper subsystem.
