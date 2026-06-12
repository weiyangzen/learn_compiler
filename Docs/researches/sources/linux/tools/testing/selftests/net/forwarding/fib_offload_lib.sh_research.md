# Research: sources/linux/tools/testing/selftests/net/forwarding/fib_offload_lib.sh

## Purpose
This library provides reusable FIB offload tests. It verifies which IPv4 and IPv6 routes are marked with the `trap` flag, meaning they were not offloaded to hardware, under route add, append, replace, delete, metric, TOS, prefix-length, multipath, flush, and replay scenarios.

## Important APIs and Data Structures
Core helpers are `__fib_trap_check`, `fib_trap_check`, `fib4_trap_check`, and `fib6_trap_check`. Test functions create dummy devices inside a supplied namespace, manipulate routes with `ip -n $ns route`, inspect JSON route flags with `jq`, and call `log_test`. Replay tests accept a `devlink_dev` and issue `devlink -N $ns dev reload`.

## Control Flow
Callers source the library and invoke selected `fib_ipv4_*` or `fib_ipv6_*` functions with a namespace, and sometimes a devlink device. Each function builds temporary dummy links, installs routes, waits for expected offload/trap state using `busywait`, records errors through `check_err`, logs the named scenario, and deletes the dummy links. IPv6 coverage is broader, including single route versus multipath append/replace/delete combinations.

## Dependencies
It depends on `iproute2`, `jq`, `busywait`, `check_err`, `log_test`, dummy netdev support, and devlink reload support for replay tests.

## Integration Points
The library is intended for hardware offload selftests that need a consistent route offload oracle across namespaces and devlink reload cycles.

## Risks
The `trap` flag is hardware/offload-provider specific and may lag route operations, hence the busy wait. Tests assume route selection rules such as lowest metric, highest TOS, and first appended route match kernel behavior.

## Test/Build Signals
Passing callers indicate FIB offload notifications and replay choose the expected route candidates and keep non-selected routes trapped.
