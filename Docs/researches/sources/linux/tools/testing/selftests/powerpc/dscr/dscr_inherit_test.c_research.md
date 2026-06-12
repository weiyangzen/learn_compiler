# Research: sources/linux/tools/testing/selftests/powerpc/dscr/dscr_inherit_test.c

## Purpose
Tests DSCR inheritance from parent to child across ordinary fork without exec.

## Important APIs/Data Structures
Defines `dscr_inherit` and `main`; uses DSCR get/set helpers and child wait status checking.

## Control Flow
The parent writes a DSCR value, forks children, children read their DSCR and exit according to whether the inherited value matches expectations.

## Dependencies
Depends on `dscr.h`, fork/wait APIs, and PowerPC SPR access.

## Integration Points
Validates kernel task creation behavior for DSCR state.

## Risks
Incorrect cleanup or failure to restore prior DSCR can affect subsequent tests. Fork behavior may interact with explicit/default DSCR distinctions.

## Test/Build Signals
Harness pass indicates inherited values matched; child status failures signal kernel save/copy issues.
