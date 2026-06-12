# Research: sources/linux/scripts/kconfig/tests/err_recursive_inc/Kconfig.inc1

## Purpose
This include file is the first step in the recursive include chain fixture.

## Important APIs/Data Structures
It contains `source "Kconfig.inc2"` and no symbol definitions.

## Control Flow
The parser moves from top-level `Kconfig` into this file, then immediately includes `Kconfig.inc2`.

## Dependencies
It depends on Kconfig `source` handling and include file path resolution.

## Integration Points
It contributes the first recorded include location used in the expected diagnostic.

## Risks
Blank lines should not affect line-number reporting beyond expected diagnostics.

## Test/Build Signals
Pass signal is the surrounding recursive include test failing with the expected message.
