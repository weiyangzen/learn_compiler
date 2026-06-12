# Research: sources/linux/scripts/kconfig/tests/err_recursive_inc/Kconfig

## Purpose
This top-level fixture starts a recursive source include chain.

## Important APIs/Data Structures
It contains a single `source "Kconfig.inc1"` statement.

## Control Flow
Parsing enters `Kconfig.inc1`, then `Kconfig.inc2`, then `Kconfig.inc3`, which sources `Kconfig.inc1` again. Include tracking should reject the cycle/repeated inclusion.

## Dependencies
It depends on source statement parsing, lexer include stack handling, and `file_lookup()` tracking.

## Integration Points
The paired test expects `conf --oldaskconfig` to fail and report the include problem.

## Risks
If include tracking only checks direct recursion, this indirect cycle could be missed.

## Test/Build Signals
Pass signal is nonzero exit and expected stderr.
