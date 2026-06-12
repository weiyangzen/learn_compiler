# Research: sources/linux/tools/testing/selftests/drivers/net/team/Makefile

## Purpose
This Makefile registers team driver selftests and shared include files with kselftest.

## Important APIs/data structures
It defines `TEST_PROGS` for team scripts such as `decoupled_enablement.sh`, `dev_addr_lists.sh`, and `non_ether_header_ops.sh`, and `TEST_INCLUDES` for `team_lib.sh`, bonding LAG helpers, and shared net forwarding libraries.

## Control flow
There is no runtime logic. kselftest uses the variables and includes `../../../lib.mk`.

## Dependencies
The Makefile depends on the listed scripts and include helpers being present. Runtime dependencies are declared by the individual scripts.

## Integration points
It is the discovery point that causes team driver tests to be copied/executed by the selftest framework.

## Risks
Missing include files would break tests at runtime even if Makefile parsing succeeds. The file includes more programs than the current work item, but this report is limited to the Makefile contents.

## Test/build signals
Successful kselftest build/discovery should include all `TEST_PROGS` and copy all `TEST_INCLUDES` into the run environment.
