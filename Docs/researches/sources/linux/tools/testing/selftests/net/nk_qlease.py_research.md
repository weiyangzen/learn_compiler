# Research: sources/linux/tools/testing/selftests/net/nk_qlease.py

## Purpose
This Python kselftest validates netkit queue leasing through the netdev generic netlink API. It covers creation, rejection, resizing, namespace movement, deletion ordering, lease capacity, queue type rules, and interactions with netdevsim and veth devices.

## Important APIs/Data Structures
The script imports kselftest helpers and YNL families from `lib.py`: `NetNS`, `NetNSEnter`, `NetdevFamily`, `RtnlFamily`, `NetdevSimDev`, `Netlink`, `NlError`, `cmd`, `defer`, and `ip`. `create_netkit()` and `create_netkit_single()` create paired or single netkit devices with selected RX queue counts. Tests use `queue_create()`, `queue_get()`, link creation/move commands, and exception assertions for expected netlink errors.

## Control Flow
`main()` creates a test namespace, attaches the init namespace with id 0, enables loopback, and runs a long ordered list of queue lease tests via `ksft_run()`. Individual tests create netdevsim or netkit devices, move guest devices between namespaces, attempt queue leases with valid and invalid lessors/lessees, verify lease metadata from both sides, resize devices, flap links, delete physical or virtual devices, and confirm netlink error codes such as `EINVAL`, `EBUSY`, or range failures.

## Dependencies
Runtime requires Python 3, the local selftest `lib.py` YNL wrappers, iproute2 with netkit support, kernel netkit support, netdevsim, rtnetlink, netdev generic netlink queue APIs, and sufficient privileges. It also expects namespace id mapping through `ip netns set`.

## Integration Points
This is a high-level integration test for the netdev queue leasing API across device drivers and namespace boundaries. It coordinates rtnetlink link lifecycle with netdev family queue operations.

## Risks
The file is long and stateful; many tests depend on cleanup via `defer()` and accurate namespace ids. Kernel or iproute2 versions without netkit or queue leasing support will fail broadly. Device moves and deletion timing use polling helpers, so slow cleanup paths can affect results.

## Test/Build Signals
`ksft_run()` reports per-test kselftest results and `ksft_exit()` emits the aggregate status. Expected failures are expressed as `ksft_raises(NlError)` with exact errno checks.
