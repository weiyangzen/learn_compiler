# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/peer.sh

## Purpose
This script tests netdevsim peer linking across network namespaces. It validates bad link arguments, self-link rejection, carrier state propagation, unlink behavior, relink persistence across interface down/up, and actual TCP data transfer over linked simulated devices.

## Important APIs/data structures
It creates two netdevsim devices with random IDs and uses sysfs controls `new_device`, `del_device`, `link_device`, and `unlink_device`. Namespace file descriptors and ifindexes are formatted as `FD:IFINDEX` link endpoints.

## Control flow
After checking `socat`, it loads netdevsim, creates two devices, moves them into `nssv` and `nscl`, configures IPv4 addresses, and opens namespace file descriptors. It tries invalid link combinations, links the two devices, verifies carrier up/down through `/sys/class/net/.../carrier`, sends `HI` through a `socat` TCP listener, unlinks, deletes devices, and cleans namespaces.

## Dependencies
Dependencies are `socat`, `ip netns`, `udevadm`, netdevsim sysfs, and shared `net/lib.sh` for `wait_local_port_listen`.

## Integration points
The test targets netdevsim's peer-link sysfs ABI and validates that it produces both link state and packet forwarding semantics across namespaces.

## Risks
It uses explicit cleanup exits rather than the standard `tests_run` harness. Failures before final cleanup can leave namespaces or devices if a command exits unexpectedly outside guarded paths.

## Test/build signals
The script exits `4` if `socat` is missing, `1` for assertion failures, and the TCP byte-count result otherwise.
