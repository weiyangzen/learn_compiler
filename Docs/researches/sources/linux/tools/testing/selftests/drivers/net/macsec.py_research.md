# Research: sources/linux/tools/testing/selftests/drivers/net/macsec.py

## Purpose
This Python selftest validates MACsec offload APIs, MACsec resource limits on netdevsim, offload state reporting, and VLAN-over-MACsec behavior in software and hardware-offloaded modes.

## Important APIs and Data Structures
Constants include a fixed `MACSEC_KEY`, VLAN ID 10, and a per-process MACsec interface prefix. Helpers query offload state through `ip -d link`, features through `ethtool -k`, configure matching TX/RX secure associations on local and remote MACsec devices, create VLANs over MACsec, and inspect netdevsim debugfs VLAN state.

## Control Flow
`main()` runs API, resource, state, VLAN, and offload-toggle tests under `NetDrvEpEnv`. API tests create multiple SecYs with offload, add SAs/SCs, reject disabling offload while SAs exist, and toggle offload through rtnetlink and genetlink. nsim-only tests assert max SecY and SC limits. VLAN tests build MACsec devices on both ends, add SAs and VLANs, optionally verify netdevsim VLAN programming, and ping through the VLAN when the datapath supports it.

## Dependencies
The test depends on `ip macsec` support locally and remotely, optional `ip macsec offload`, local driver `macsec-hw-offload`, remote software MACsec, ethtool feature reporting, ping, and netdevsim debugfs for resource/VLAN introspection.

## Integration Points
It exercises the MACsec rtnetlink/genetlink APIs, driver offload feature toggles, secure channel/association programming, VLAN filter propagation into offloaded MACsec, and endpoint traffic through the shared driver environment.

## Risks
Fixed cryptographic keys and static test IPs are fine for selftests but not production patterns. Offloaded netdevsim does not carry real datapath traffic, so some ping checks are intentionally skipped. Interface names must stay within IFNAMSIZ, hence the short PID-based prefix.

## Test and Build Signals
Success is correct offload state, expected command failures for resource/SA constraints, matching feature snapshots across toggles, expected VLAN debugfs state, and successful pings where applicable. Skips cover old iproute2, missing offload support, or tests requiring netdevsim.
