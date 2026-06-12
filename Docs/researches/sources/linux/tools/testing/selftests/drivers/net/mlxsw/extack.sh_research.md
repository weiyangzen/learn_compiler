# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/extack.sh

## Purpose
Verifies that unsupported mlxsw configurations fail with extended ACK messages containing `mlxsw_spectrum`.

## Important APIs and Data Structures
Tests cover NETDEV_PRE_UP VXLAN TTL conflicts, adding VLAN mapping to unsupported VXLAN, bridge creation with unsupported VXLAN checksum settings, and creating multiple VLAN-aware bridges. Helpers are direct shell functions using `ip link`, `bridge vlan`, and `grep` for extack text.

## Control Flow
Setup brings two switch ports up. Each test creates a deliberately unsupported bridge/VXLAN or bridge topology, first confirms the operation fails, then repeats while capturing stderr and requiring the mlxsw extack marker, followed by object cleanup.

## Dependencies
Sources only `lib.sh`; depends on iproute2 extack propagation, VXLAN netdevice support, bridge commands, and mlxsw spectrum validation messages.

## Integration Points
Connects switchdev configuration rejection paths to user-visible diagnostics, ensuring failures are actionable rather than silent or generic.

## Risks
The test keys on the string `mlxsw_spectrum`, so message routing or naming changes can break it even if validation still works. Cleanup must remove temporary links after failed enslave paths.

## Test/Build Signals
Passes when unsupported operations fail and stderr includes the driver extack marker. Requires two mlxsw ports and no build step.
