# Research: sources/linux/tools/testing/selftests/net/lib/ksft_setup_loopback.sh

## Purpose
This script prepares a real network interface for selftests in hardware loopback mode. It creates server/client macvlan namespaces over the real NIC, configures IPv6 addresses, adjusts GRO/NAPI timing knobs, runs a supplied command in the server namespace, and restores settings on exit.

## Important APIs/Data Structures
- `NETIF` selects the real device and is mandatory.
- `FLUSH_PATH` and `IRQ_PATH` capture sysfs knobs `gro_flush_timeout` and `napi_defer_hard_irqs`.
- `SERVER_NS`, `CLIENT_NS`, `SERVER_MAC`, `CLIENT_MAC`, `LOCAL_V6`, and `REMOTE_V6` define the isolated topology.
- `cleanup()` deletes macvlans/namespaces, disables loopback, and restores sysfs values.

## Control Flow
The script validates `NETIF`, saves original device settings, installs cleanup traps, enables NIC loopback, tweaks GRO/NAPI timing, creates two namespaces and macvlans, exports environment variables expected by tests, and finally executes the caller's command through `ip netns exec`.

## Dependencies
It depends on `ip`, `ethtool`, writable `/sys/class/net/<NETIF>` knobs, macvlan support, root privileges, and NIC support for `ethtool -K <dev> loopback on`.

## Integration Points
It is installed by `net/lib/Makefile` as a support script for tests that need real-device loopback rather than veth. The child test sees `NETIF=server`, `REMOTE_TYPE=netns`, and `REMOTE_ARGS=<client namespace>`.

## Risks
Hardware loopback and NAPI defer knobs are device-specific. Failure during setup can leave loopback enabled until the trap runs. The script overwrites `NETIF` for the child process, which is intentional but important for callers.

## Test/Build Signals
Runtime setup prints the selected device and namespaces, then the child command's exit status is preserved. Cleanup messages and restored sysfs values are the primary operational signal.
