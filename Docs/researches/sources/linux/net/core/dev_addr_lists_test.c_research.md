# Research: sources/linux/net/core/dev_addr_lists_test.c

## Purpose
`dev_addr_lists_test.c` is a KUnit suite for `struct netdev_hw_addr_list` behavior and netdevice address-list synchronization. It verifies primary address handling, address reference semantics, exclusive unicast insertion, driver sync/unsync callbacks, and snapshot/reconcile behavior for async RX-mode updates under concurrent logical changes.

## Important APIs/data structures
- `dummy_netdev_ops` supplies minimal operations for an allocated Ethernet netdevice.
- `struct dev_addr_test_priv` records bitsets for addresses seen, synced, and unsynced by test callbacks.
- `dev_addr_test_sync()` and `dev_addr_test_unsync()` emulate driver hardware address programming by updating bitsets for synthetic repeated-byte MAC addresses.
- Test cases use `alloc_etherdev()`, `register_netdev()`, `unregister_netdev()`, `eth_hw_addr_set()`, `dev_addr_set()`, `dev_addr_add()`, `dev_addr_del()`, `dev_uc_add()`, `dev_uc_del()`, `dev_uc_add_excl()`, `__hw_addr_sync_dev()`, `__hw_addr_list_snapshot()`, `__hw_addr_list_reconcile()`, and `__hw_addr_flush()`.

## Control flow
Suite initialization allocates and registers a netdevice, storing it in `test->priv`; suite exit unregisters and frees it. Individual tests acquire RTNL, mutate address lists, invoke sync/snapshot helpers, and assert expected counters and list contents. Snapshot tests create working and reference snapshots under the address lock, run simulated driver sync/unsync on the snapshot, apply concurrent real-list changes, then reconcile and verify the real-list state.

## Dependencies
The file depends on KUnit, Ethernet netdevice helpers, RTNL locking, exported-for-KUnit internals from `dev_addr_lists.c`, and normal netdevice registration infrastructure. It imports the `EXPORTED_FOR_KUNIT_TESTING` namespace.

## Integration points
The suite directly validates the implementation contracts in `dev_addr_lists.c`, especially the KUnit-visible snapshot and reconcile APIs used by async RX-mode handling. It also exercises public netdevice address APIs that driver and userspace-facing paths rely on.

## Risks
The tests use compact bitsets where only repeated-byte addresses below 31 are tracked, so they validate control-flow semantics rather than arbitrary address contents. They depend on successful registration of a synthetic netdevice and on RTNL being available in the test environment. The benchmark is marked slow and reports timing rather than asserting performance thresholds.

## Test/build signals
The suite registers as `dev-addr-list-test` with `kunit_test_suite()`. It includes normal KUnit cases plus `KUNIT_CASE_SLOW(dev_addr_test_snapshot_benchmark)`. Module metadata declares GPL licensing and imports `EXPORTED_FOR_KUNIT_TESTING`.
