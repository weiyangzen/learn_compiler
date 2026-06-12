# Research: sources/linux/tools/testing/selftests/powerpc/dscr/dscr_user_test.c

## Purpose
Tests userspace problem-state DSCR access through `SPRN_DSCR` read/write helpers.

## Important APIs/Data Structures
Defines `check_dscr`, `dscr_user`, and `main`; uses `get_dscr_usr` and `set_dscr_usr` from `dscr.h`.

## Control Flow
`dscr_user` writes several user DSCR values, reads them back, and reports whether problem-state access works as expected.

## Dependencies
Depends on `dscr.h`, PowerPC SPR access from userspace, and the harness.

## Integration Points
Covers the userspace-accessible DSCR ABI distinct from privileged/default sysfs paths.

## Risks
Systems that do not permit problem-state DSCR access may fail or require skip behavior. Test leaves risk if prior DSCR is not restored.

## Test/Build Signals
Pass is harness success with all readbacks matching; failures indicate SPR access or kernel state-management problems.
