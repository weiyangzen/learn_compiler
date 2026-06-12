# Research: sources/linux/tools/testing/selftests/net/vrf-xfrm-tests.sh

## Purpose
`vrf-xfrm-tests.sh` tests XFRM/IPsec behavior when traffic originates from a VRF, both with and without a qdisc on the VRF device. It validates address-based XFRM policies and XFRM device policies for IPv4 and IPv6.

## Important APIs/Data Structures
Important constants define host and tunnel addresses, XFRM IF_ID, VRF name/table, ESP auth/encryption keys, and SPIs. Helpers include `log_test`, `run_cmd_host1`, `create_vrf`, `create_ns`, `connect_ns`, `setup`, `cleanup_xfrm`, `setup_xfrm`, `setup_xfrm_dev`, `cleanup_xfrm_dev`, and `run_tests`.

## Control Flow
The script creates host1/host2 namespaces linked by veth, puts host1 `eth0` in VRF `red`, and runs `run_tests` twice: once without qdisc and once after adding a netem qdisc to the VRF. Each run flushes XFRM, verifies no-policy connectivity, installs tunnel-mode ESP policies/states, checks address-based policy pings, then creates an `xfrm0` interface enslaved to the VRF and verifies pings over XFRM device addresses.

## Dependencies
Requires root privileges, namespaces, veth, VRF, XFRM/IPsec, `ip vrf exec`, `ping`/`ping6`, and `tc netem`.

## Integration Points
This selftest combines common `lib.sh` namespace helpers with kernel VRF and XFRM subsystems. It is standalone and reports pass/fail counts at the end.

## Risks
Some selector cases are documented as known failures and commented out, so coverage intentionally excludes them. The test depends on ESP algorithm availability (`hmac(sha1)`, `cbc(aes)`) and qdisc support. Cleanup assumes `xfrm0` exists when called after XFRM-device setup.

## Test/Build Signals
The script prints separate sections for `No qdisc on VRF device` and `netem qdisc on VRF device`, followed by `Tests passed` and `Tests failed`. Exit status is `ret`.
