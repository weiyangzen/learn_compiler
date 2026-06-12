# Research: sources/linux/scripts/kconfig/tests/err_recursive_inc/Kconfig.inc3

## Purpose
This include file closes the recursive include loop.

## Important APIs/Data Structures
It contains `source "Kconfig.inc1"`, which re-enters an already included file.

## Control Flow
Parsing this file should trigger include tracking to detect the repeated/recursive inclusion and abort.

## Dependencies
It depends on `file_lookup()` or scanner include tracking retaining previously visited files.

## Integration Points
It is the error-triggering file for the `err_recursive_inc` test case.

## Risks
If only identical immediate parent chains are checked, this indirect loop might recurse indefinitely.

## Test/Build Signals
Pass signal is nonzero `oldaskconfig` with expected stderr.
