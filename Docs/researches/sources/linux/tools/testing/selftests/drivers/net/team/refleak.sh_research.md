# Research: sources/linux/tools/testing/selftests/drivers/net/team/refleak.sh

## Purpose
Minimal regression test for a team port reference-count leak when a port is moved between network namespaces and then deleted.

## Important APIs/Data Structures
`setup_ns`, `cleanup_all_ns`, `ip -n ... link add`, `ip link set master`, `ip link set netns`, and `ip link del`.

## Control Flow
The script sources `net/lib.sh`, registers namespace cleanup, creates two namespaces, creates `team1` and `dummy1` in the first namespace, enslaves the dummy, moves it to the second namespace, then deletes it there. The absence of delete failure or refcount symptoms is the expected result.

## Dependencies
Requires root namespace operations, team and dummy netdev support, `iproute2`, and the net kselftest library.

## Integration Points
Covers teardown interactions between team upper devices and net namespace migration, complementing broader team functional tests.

## Risks
It has no explicit assertions beyond command success. A system with missing team support fails early, and kernel leaks may only be visible through diagnostics rather than script output.

## Test/Build Signals
Exit status from the shell command sequence is the test signal; namespace cleanup runs through the EXIT trap.
