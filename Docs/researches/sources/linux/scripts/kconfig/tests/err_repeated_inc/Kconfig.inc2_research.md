# Research: sources/linux/scripts/kconfig/tests/err_repeated_inc/Kconfig.inc2

## Purpose
This include file provides the first include path to `Kconfig.inc3`.

## Important APIs/Data Structures
It contains `source "Kconfig.inc3"` and no symbol definitions.

## Control Flow
When parsed from `Kconfig.inc1`, it includes `Kconfig.inc3` and records its first inclusion location.

## Dependencies
It depends on source statement parsing and include tracking.

## Integration Points
It establishes the earlier include that the later direct include should conflict with.

## Risks
If parent metadata is not recorded, the diagnostic may lack the first inclusion note.

## Test/Build Signals
Pass signal is expected stderr in the repeated include test.
