# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_fdb_learning_limit.sh

## Purpose

`bridge_fdb_learning_limit.sh` tests bridge FDB learned-entry accounting and the `fdb_max_learned` limit. It verifies which FDB entry types count as learned, whether configured entries override learned entries, and whether the learning limit blocks only dynamic learned entries while allowing non-counted entry types.

## Important APIs and Data Structures

- `FDB_TYPES` encodes FDB type name, whether it is counted, and whether it overrides a learned entry.
- `TEST_MAC_BASE`, `NUM_PKTS`, `FDB_LIMIT`, and `H1_DEFAULT_MAC` control generated MAC addresses and count expectations.
- FDB helpers include `fdb_get_n_learned()`, `fdb_get_n_mac()`, `fdb_fill_learned()`, `fdb_reset()`, `fdb_add()`, and `fdb_del()`.
- Test functions are `check_accounting()`, `check_accounting_one_type()`, `check_limit()`, and `check_limit_one_type()`.
- `check_fdb_n_learned_support()` gates execution on `iproute2` and kernel support.

## Control Flow

The script probes support before setup. It then creates two host links and three switch ports, builds bridge `br0`, enslaves `swp1` and `swp2`, leaves `swp3` available for local-MAC tests, disables learning on `swp2`, and initializes host addresses. Accounting tests flush FDB state, generate dynamic learned entries by changing `h1`'s MAC and pinging `h2`, then compare the bridge JSON `fdb_n_learned` value against expectations. Limit tests set `fdb_max_learned`, fill the table beyond the limit, and check whether each FDB type can still be inserted.

## Dependencies

The script depends on forwarding `lib.sh`, root privileges, `ip`, `bridge`, `jq`, bridge JSON detail output with `fdb_n_learned`, `fdb_max_learned` support, ping helpers, VRF preparation, and veth-like test interfaces supplied by the forwarding harness.

## Integration Points

It integrates with bridge kernel accounting for learned FDB entries and with iproute2's bridge link attributes. It also integrates with forwarding selftest harness functions such as `vrf_prepare`, `simple_if_init`, `ping_do`, `check_err`, `check_fail`, `tests_run`, and cleanup hooks.

## Risks

Dynamic learning relies on traffic completing and FDB creation being visible before counters are read. The script uses JSON paths that must match iproute2 output. Local-entry tests temporarily enslave `swp3`, so cleanup must remove it from the bridge. A learning limit of `8` with `16` generated packets assumes deterministic limiting behavior and no unrelated learned FDB entries.

## Test and Build Signals

Skip signals are old `iproute2` without `fdb_max_learned` or a kernel that reports `fdb_n_learned` as `null`. Passing signals are learned count `0` after flush, learned count equal to `NUM_PKTS` without a limit, learned count equal to `FDB_LIMIT` with a limit, and each FDB type matching the encoded count/override behavior in `FDB_TYPES`.
