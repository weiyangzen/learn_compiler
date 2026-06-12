# Research: sources/linux/tools/testing/selftests/net/rps_default_mask.sh

## Purpose

`rps_default_mask.sh` tests how `net.core.rps_default_mask` initializes RPS CPU masks for devices in the initial namespace and child network namespaces. It verifies that changes affect newly created devices but not existing ones, and that child namespaces start with default zero unless changed inside the child.

## Important APIs/Data Structures

- `INITIAL_RPS_DEFAULT_MASK` preserves the host sysctl value for cleanup.
- `TAG`, `VETH`, and `NETNS` generate unique names.
- `setup()` creates a namespace and brings up loopback.
- `cleanup()` restores the sysctl and deletes the namespace.
- `chk_rps(msg, netns, dev, expected)` reads `/sys/class/net/<dev>/queues/rx-0/rps_cpus` and compares masks after removing commas.

## Control Flow

The script skips on systems with two or fewer CPUs. It tests default mask zero in a child namespace, then changes the host default and verifies existing devices are unchanged. It creates veth pairs to verify new host devices inherit the host mask while peer devices in the child do not. Finally it sets the child namespace default mask and verifies new child devices inherit it while existing devices and host devices remain unchanged.

## Dependencies

It depends on root privileges, `nproc`, `ip netns`, veth support, sysctl write access to `/proc/sys/net/core/rps_default_mask`, and sysfs RPS queue files.

## Integration Points

The test exercises kernel RPS default-mask propagation across device creation and network namespace boundaries.

## Risks

The comparison uses numeric shell `-eq` after comma removal, which assumes masks fit shell arithmetic for the tested environment. Cleanup is critical to restore the host default mask. Systems with few CPUs skip because RPS masks are not meaningful enough.

## Test/Build Signals

Each check prints an aligned label followed by `[ ok ]` or `[fail]`. The script exits with accumulated `ret`, or kselftest skip code 4 when CPU count is too small.
