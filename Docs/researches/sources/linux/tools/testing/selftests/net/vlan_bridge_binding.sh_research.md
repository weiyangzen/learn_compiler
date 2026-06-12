# Research: sources/linux/tools/testing/selftests/net/vlan_bridge_binding.sh

## Purpose
`vlan_bridge_binding.sh` tests the `bridge_binding` behavior of VLAN uppers on a VLAN-filtering bridge. It verifies VLAN upper operstate when bridge ports go down under binding on/off and when binding is toggled while lower or upper devices are down.

## Important APIs/Data Structures
The script uses `lib.sh`/defer helpers and `ALL_TESTS` for kselftest test selection. Important helpers are `setup_prepare`, `operstate_is`, `check_operstate`, `add_one_vlan`, `add_vlans`, `set_vlans`, `down_netdevs`, `check_operstates`, `do_test_binding`, `do_test_binding_on`, and `do_test_binding_off`.

## Control Flow
`setup_prepare` creates bridge `br`, veth ports `d1`-`d3`, enslaves them, and installs bridge VLANs 11-14 with different port membership. Tests create VLAN uppers `br.11`-`br.14`, set them up, optionally toggle `bridge_binding`, then call `do_test_binding`. That helper uses defer scopes to bring combinations of lower devices down, inject optional binding changes, and check expected operstates for each VLAN upper.

## Dependencies
Requires root privileges, `ip`, bridge VLAN support, veth, `jq`, and `lib.sh` helpers including `adf_*`, `busywait`, `defer`, and `tests_run`.

## Integration Points
This is a shell selftest for VLAN/bridge kernel behavior and uses the common selftests/net shell framework for assertions and cleanup.

## Risks
Operstate changes are asynchronous, so checks use `busywait 1000`; slow systems may still race. The script assumes specific `ip -j link` operstate strings and bridge VLAN membership effects. Missing `jq` is explicitly checked.

## Test/Build Signals
Each logical scenario logs through `log_test "Test bridge_binding ..."` and the script exits with `EXIT_STATUS` from `lib.sh`.
