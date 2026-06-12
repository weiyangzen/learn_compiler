# Research: sources/linux/tools/testing/selftests/net/netdev-l2addr.sh

## Purpose
`netdev-l2addr.sh` validates reporting and mutation of layer-2 address fields for `netdevsim` devices, including normal address, broadcast address, and permanent address behavior.

## Important APIs/Data Structures
The script uses `NSIM_ADDR=2025`, a test MAC address, and helper functions from `lib.sh`: `setup_ns`, `create_netdevsim`, `create_netdevsim_port`, and `cleanup_netdevsim`. `get_addr()` reads JSON output from `ip -j link show` and extracts `address`, `broadcast`, or `permaddr` with `jq`.

## Control Flow
It creates one namespace and netdevsim instance, verifies regular address and broadcast are visible, ensures `permaddr` is absent before being configured, sets address and broadcast to the test MAC, rejects an invalid broadcast permanent address for a port, then creates a valid port and verifies its permanent address.

## Dependencies
It requires root privileges through the sourced helpers, `ip`, `jq`, netdevsim support, and the shared selftests network library.

## Integration Points
The test integrates with netdevsim control helpers from `lib.sh` and validates kernel netlink JSON fields as exposed through `iproute2`.

## Risks
The script uses a fixed simulator address, so concurrent netdevsim tests could collide if cleanup fails. It depends on `ip -j` field naming and `jq -e` semantics.

## Test/Build Signals
Failures call `fail()` and set `RET_CODE=1`; cleanup runs on exit. A successful run exits `0` without a detailed pass summary.
