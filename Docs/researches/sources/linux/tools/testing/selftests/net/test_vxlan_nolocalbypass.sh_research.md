# Research: sources/linux/tools/testing/selftests/net/test_vxlan_nolocalbypass.sh

## Purpose

`test_vxlan_nolocalbypass.sh` checks the VXLAN `localbypass` and `nolocalbypass` device option. It verifies that, by default, traffic sent to a remote endpoint that resolves to a local address can bypass the underlay stack and be received by another local VXLAN device, and that disabling local bypass prevents that local receive path.

## Important APIs/Data Structures

- `TESTS` contains the single `nolocalbypass` scenario.
- Helpers `log_test`, `run_cmd`, and `tc_check_packets` provide local command execution and packet-counter assertions.
- `setup` creates one namespace with loopback VTEP addresses and two VXLAN devices: `vx0` as the transmitter and `vx1` as the local receiver on the same VNI but different destination port.
- The test uses `bridge fdb add ... dst ... port`, `ip link set dev vx0 type vxlan nolocalbypass|localbypass`, `ip -d -j link show`, `jq`, and tc flower filters on `vx1` ingress and `lo` ingress.

## Control Flow

The script validates root privileges, required commands, and iproute2 support for `localbypass`, then repeatedly runs `setup; nolocalbypass; cleanup`.

Inside `nolocalbypass`, it installs an FDB entry on `vx0` pointing at the local loopback VTEP and destination port used by `vx1`. It attaches an ingress tc filter on `vx1` to count the test frame and a loopback ingress filter that drops matching VXLAN UDP traffic. It first confirms `localbypass` is enabled through JSON link info, sends a frame, and expects `vx1` to receive it. It then switches `vx0` to `nolocalbypass`, sends again, and expects the `vx1` counter not to increase. Finally it re-enables `localbypass` and confirms reception resumes.

## Dependencies

The file sources `lib.sh` for cleanup constants and namespace helpers. It requires root privileges, `ip`, `bridge`, `tc`, `mausezahn`, `jq`, VXLAN support, and an iproute2 build whose VXLAN help advertises `localbypass`.

## Integration Points

The script targets VXLAN device configuration via rtnetlink and local encapsulation/decapsulation behavior in the kernel VXLAN driver. It integrates with tc flower packet accounting to distinguish local bypass from packets that traverse loopback and hit the drop rule.

## Risks

The test assumes the local bypass behavior can be inferred from `vx1` ingress packet counts while loopback VXLAN traffic is dropped. If tc stats lag, JSON output changes, or the `jq` expression no longer matches iproute2 output, the test can fail independent of VXLAN behavior. Because the setup uses local loopback addresses only, it does not validate remote host interoperability.

## Test/Build Signals

Expected signals are three successful JSON checks of the `localbypass` boolean and packet counts of `1`, unchanged `1`, and then `2` on `vx1` ingress. The script has no build step and exits with accumulated `ret`, printing total passed/failed counts.
