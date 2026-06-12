# Research: sources/linux/scripts/kconfig/tests/err_recursive_inc/Kconfig.inc2

## Purpose
This include file is the second step in the recursive include chain fixture.

## Important APIs/Data Structures
It contains `source "Kconfig.inc3"` and no symbols.

## Control Flow
When sourced from `Kconfig.inc1`, it forwards parsing into `Kconfig.inc3`.

## Dependencies
It depends on nested `source` support.

## Integration Points
It forms the middle link needed to verify indirect include recursion detection.

## Risks
A regression in parent-location propagation can produce less useful diagnostics for this file.

## Test/Build Signals
Pass signal is the surrounding test observing expected stderr.
