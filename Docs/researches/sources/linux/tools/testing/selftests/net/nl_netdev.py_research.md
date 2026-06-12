# Research: sources/linux/tools/testing/selftests/net/nl_netdev.py

## Purpose
This Python kselftest validates the `netdev` generic netlink family. It checks basic device dumps, loopback feature reporting, strict dump policy rejection, NAPI listing and threaded state, queue reset while down, and page pool lifecycle reporting.

## Important APIs/Data Structures
The script uses `NetdevFamily`, `NetdevSimDev`, `NlError`, `ip`, and kselftest assertions from `lib.py`. Test functions are `empty_check`, `lo_check`, `dev_dump_reject_attr`, `napi_list_check`, `napi_set_threaded`, `dev_set_threaded`, `nsim_rxq_reset_down`, and `page_pool_check`.

## Control Flow
`main()` creates a `NetdevFamily` object and passes it to `ksft_run()`. The tests query devices and loopback, intentionally issue an invalid dump request with attributes, create netdevsim devices with queue counts, toggle NAPI threaded mode through both netlink and sysfs, reset queues while the interface is down, and verify page pool visibility as the device goes up/down and as simulated held pages are leaked and freed.

## Dependencies
Runtime requires Python 3, local YNL/kselftest `lib.py`, the netdev generic netlink family, netdevsim support, sysfs access to `/sys/class/net/*/threaded`, debugfs-like netdevsim controls, and privileges to create and configure devices.

## Integration Points
The test bridges YNL-generated netdev family operations with netdevsim driver controls and sysfs. It verifies both API semantics and kernel object lifecycle reporting for NAPI/page-pool resources.

## Risks
Page pool cleanup has asynchronous behavior, handled with `ksft_busy_wait`; timing or slow cleanup can affect results. The test assumes operation ids and attributes exposed by the current netdev family schema.

## Test/Build Signals
`ksft_run()` emits per-case results and `ksft_exit()` returns aggregate kselftest status. Expected invalid dump behavior must raise `NlError` with `-EINVAL` and specific extack fields.
