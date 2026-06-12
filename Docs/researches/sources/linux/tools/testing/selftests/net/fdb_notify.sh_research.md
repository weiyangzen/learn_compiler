# Research: sources/linux/tools/testing/selftests/net/fdb_notify.sh

## Purpose
`fdb_notify.sh` checks that FDB add/delete operations emit exactly one notification through `bridge monitor fdb`. It targets duplicate notification regressions for bridge, VXLAN, and macvlan self/master paths.

## Important APIs/data structures
`ALL_TESTS` lists five duplicate-notification scenarios. `do_test_dup()` is the core helper: it starts `bridge monitor fdb`, performs a `bridge fdb add` or `del`, counts occurrences of a fixed MAC address in the monitor output, and expects exactly one. The script uses `adf_ip_link_add`, `adf_ip_link_set_master`, `defer`, and `defer_scope_*` helpers from `lib.sh`.

## Control flow
Each test creates the necessary topology, then calls `do_test_dup()` for add and delete operations. Bridge tests use a VLAN-filtering bridge. VXLAN tests cover `self` entries with a destination address and `master` entries while enslaved to a bridge. Macvlan tests cover standalone self entries and bridge-associated paths. EXIT cleanup runs deferred cleanup scopes.

## Dependencies
Dependencies include `lib.sh`, `bridge`, `ip`, namespace or link cleanup support from the deferred helpers, bridge VLAN filtering, VXLAN, dummy, and macvlan devices.

## Integration points
The script integrates netlink FDB notifications with the `bridge monitor fdb` user interface. It complements FDB mutation tests by focusing on event cardinality rather than resulting table contents.

## Risks
The monitor is given a fixed 0.5 second startup and settle window, which can be timing-sensitive. Counting MAC string occurrences can be confused by unexpected background FDB events using the same MAC, though the synthetic address makes that unlikely.

## Test/build signals
Each add/delete operation logs a test result through `log_test`. The script exits with the shared `$EXIT_STATUS` after `tests_run`.
