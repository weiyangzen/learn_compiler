# Research: sources/linux/tools/testing/selftests/net/vlan_hw_filter.sh

## Purpose
`vlan_hw_filter.sh` regression-tests VLAN ID 0 and hardware VLAN filter interactions on a bond device. It checks that toggling `rx-vlan-filter`, creating/removing VLAN 0 uppers, and deleting related devices do not crash or leak.

## Important APIs/Data Structures
The script defines `NETNS`, `ALL_TESTS`, `ret`, and helpers `setup`, `cleanup`, `fail`, `tests_run`, `test_vlan_filter_check`, `test_vlan0_del_crash_01`, `test_vlan0_del_crash_02`, `test_vlan0_del_crash_03`, and `test_vid0_memleak`.

## Control Flow
Each test creates a fresh namespace, creates a bond in mode 0, manipulates veth or VLAN ID 0 devices, toggles `rx-vlan-filter` with `ethtool -K`, changes bond link state where needed, and attempts a delete operation. Any delete failure calls `fail`, sets `ret=1`, and cleanup removes the namespace.

## Dependencies
Requires root privileges, network namespaces, bond driver support, veth, VLAN device support, `ethtool`, and `iproute2`.

## Integration Points
This standalone selftest probes bonding/VLAN kernel behavior. It does not source `lib.sh`, using its own minimal test loop.

## Risks
It only checks command success and absence of visible crash/leak symptoms; memory leak detection must come from external kernel diagnostics. Calling `setup`/`cleanup` inside each test plus a trap is simple but assumes namespace creation/deletion always succeeds.

## Test/Build Signals
No per-test pass lines are printed. Errors print `ERROR: ...` and final exit status is `ret`.
