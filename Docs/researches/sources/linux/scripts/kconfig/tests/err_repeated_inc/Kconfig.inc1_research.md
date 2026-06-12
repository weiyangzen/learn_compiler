# Research: sources/linux/scripts/kconfig/tests/err_repeated_inc/Kconfig.inc1

## Purpose
This include file creates two include paths to `Kconfig.inc3`.

## Important APIs/Data Structures
It contains `source "Kconfig.inc2"` followed by `source "Kconfig.inc3"`.

## Control Flow
Parsing first reaches `Kconfig.inc3` through `Kconfig.inc2`, then attempts to include it directly.

## Dependencies
It depends on ordered processing of source statements.

## Integration Points
It provides the second include location used in the repeated include error.

## Risks
Line-number preservation matters for diagnostics.

## Test/Build Signals
Pass signal is the repeated include test reporting the expected error.
