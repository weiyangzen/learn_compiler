# Research: sources/linux/scripts/kconfig/tests/err_repeated_inc/Kconfig

## Purpose
This top-level fixture begins a repeated include scenario.

## Important APIs/Data Structures
It contains `source "Kconfig.inc1"` only.

## Control Flow
`Kconfig.inc1` sources both `Kconfig.inc2` and `Kconfig.inc3`; `Kconfig.inc2` also sources `Kconfig.inc3`, creating repeated inclusion rather than an infinite cycle.

## Dependencies
It depends on include tracking across a parse session.

## Integration Points
The paired test expects a repeated inclusion diagnostic.

## Risks
If repeated includes are silently tolerated, duplicate symbols/properties could be parsed in larger Kconfigs.

## Test/Build Signals
Pass signal is nonzero parser exit and expected stderr.
