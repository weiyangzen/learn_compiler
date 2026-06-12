# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_vxlan.sh

## Purpose
Validates mlxsw VXLAN tunnel drop and exception traps over IPv4 underlay, including decapsulation errors and multicast overlay source MAC drops.

## Important APIs and Data Structures
Defines `ALL_TESTS` for `decap_error_test` and `overlay_smac_is_mc_test`. It creates bridge `br1`, VXLAN device `vx1` with VNI 1000 and `$VXPORT`, and raw payload builders for ECN, reserved VXLAN bits, short inner packets, and multicast inner source MAC.

## Control Flow
Setup builds a bridged VXLAN topology with H1 behind `swp1` and an underlay peer in VRF2. Decap tests inject UDP/VXLAN packets to the local VTEP and assert `decap_error` plus no egress forwarding. The multicast SMAC test installs an egress flower filter and uses `devlink_trap_drop_test` to confirm `overlay_smac_is_mc`.

## Dependencies
Sources `lib.sh`, `tc_common.sh`, and `devlink_lib.sh`; uses `ip link type vxlan`, `$VXPORT`, mausezahn UDP payloads, `tc` clsact, `ip vrf exec`, bridge setup, and devlink trap helpers.

## Integration Points
Exercises the mlxsw VXLAN offload datapath, tunnel decapsulation validation, bridge integration, and devlink tunnel trap accounting.

## Risks
Raw VXLAN/inner-IP payloads include fixed VNI, checksums, and MAC addresses. The test assumes VXLAN port 4789 unless overridden and requires underlay routing to resolve. `skip_hw`/`skip_sw` choices in tc filters must match the expected offload path.

## Test/Build Signals
Signals are successful baseline setup, devlink exception/drop trap counter changes, and zero matching egress packets for malformed decapsulation. Requires four interfaces and VXLAN offload support.
