# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/q_in_vni_veto.sh

## Purpose
This Spectrum-1 selftest verifies that creating a VXLAN device on top of an 802.1ad bridge is vetoed when it would produce an unsupported QinVNI configuration.

## Important APIs/Data Structures
`ALL_TESTS` contains `create_vxlan_on_top_of_8021ad_bridge`. The setup uses two mlxsw ports, an 802.1ad bridge, and a VXLAN device creation attempt.

## Control Flow
Setup brings the two ports up. The test creates an 802.1ad bridge, tries to create or enslave a VXLAN device in the prohibited arrangement, expects failure, and logs the veto behavior. Cleanup removes created devices and lowers ports.

## Dependencies
It sources forwarding `lib.sh` and uses `ip link` bridge/VXLAN operations.

## Integration Points
The test checks the driver and VXLAN/bridge rtnetlink validation path through normal userspace commands and extack-style failure.

## Risks
Because it validates rejection, kernel behavior changes that begin supporting QinVNI would require test updates. Cleanup must handle partially created devices after expected failures.

## Test/Build Signals
The expected signal is command failure for the unsupported VXLAN-over-802.1ad configuration and normal kselftest logging.
