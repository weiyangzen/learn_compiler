# Research: sources/linux/tools/testing/selftests/damon/reclaim.sh

## Purpose
Smoke-tests the damon_reclaim module parameter by enabling and disabling it and observing kdamond creation.

## Important APIs/Data Structures
Uses _common.sh check_dependencies, /sys/module/damon_reclaim/parameters/enabled, pgrep kdamond, and writes Y/N.

## Control Flow
The script verifies support and idle kdamond state, enables reclaim, expects one kdamond, disables reclaim, and expects no kdamond.

## Dependencies
Requires root, DAMON_RECLAIM built, writable module parameter, pgrep, and no other kdamond.

## Integration Points
Registered by the DAMON Makefile as a functionality test.

## Risks
Temporarily changes DAMON reclaim behavior and relies on global kdamond process count, so concurrent DAMON users force skip or false failure.

## Test/Build Signals
Exit 0 on correct kdamond transitions, skip on missing feature/preexisting kdamond, failure if counts do not match.
