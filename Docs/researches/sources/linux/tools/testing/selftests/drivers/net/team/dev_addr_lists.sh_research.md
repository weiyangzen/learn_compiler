# Research: sources/linux/tools/testing/selftests/drivers/net/team/dev_addr_lists.sh

## Purpose
This team selftest verifies cleanup of device unicast/multicast address lists for team devices by reusing generic LAG cleanup coverage.

## Important APIs/data structures
It defines `ALL_TESTS=team_cleanup`, disables Mausezahn with `REQUIRE_MZ=no`, and uses `destroy`, `cleanup`, and `team_cleanup`. `team_cleanup` calls `test_LAG_cleanup "team" "lacp"` from the bonding LAG helper.

## Control flow
The script installs cleanup, then runs `tests_run`. Cleanup deletes possible leftover `dummy1`, `dummy2`, `team0`, and `mv0`. The actual address-list exercise is delegated to `test_LAG_cleanup` with team/lacp parameters.

## Dependencies
It sources forwarding `lib.sh` and `../bonding/lag_lib.sh`. It depends on team driver support, LAG helper behavior, and `ip` for cleanup.

## Integration points
This file connects team driver cleanup behavior to shared LAG tests that are also used by bonding-like devices.

## Risks
Most substantive behavior is in the sourced LAG helper, so local diagnosis may require that helper. Cleanup deletes fixed interface names and assumes they are test-owned.

## Test/build signals
The single `team_cleanup` test result is reported by `tests_run`; final status is `EXIT_STATUS`.
