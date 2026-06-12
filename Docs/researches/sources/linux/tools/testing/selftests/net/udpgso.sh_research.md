# Research: sources/linux/tools/testing/selftests/net/udpgso.sh

## Purpose
`udpgso.sh` is the regression harness for `udpgso`. It prepares loopback or dummy-device MTU/offload conditions and runs IPv4/IPv6 UDP GSO tests in cmsg, setsockopt, connected, `MSG_MORE`, hardware/software GSO, and checksum combinations.

## Important APIs/Data Structures
Helpers are `setup_loopback`, `test_dev_mtu`, `test_route_mtu`, `setup_dummy_sink`, `test_hw_gso_hw_csum`, `test_sw_gso_hw_csum`, and `test_sw_gso_sw_csum`. It uses `ip addr`, `ip route`, `ip link`, `ethtool -K`, `in_netns.sh`, and the `./udpgso` binary.

## Control Flow
When invoked with a setup function and `--`, it runs the setup then execs the remaining command. With no arguments, it prints scenario labels and invokes itself through `in_netns.sh` for each setup/test combination. Loopback MTU tests run cmsg, setsockopt, connected, and `MSG_MORE` paths; dummy sink tests toggle tx checksum and UDP segmentation feature flags and run send-only tests.

## Dependencies
Requires root privileges, namespaces, loopback/dummy interfaces, `ethtool`, `in_netns.sh`, and a built `udpgso` executable.

## Integration Points
This script provides the environment contract assumed by `udpgso.c`: local addresses, MTU 1500, route MTU, and offload feature state. It is part of selftests/net UDP segmentation coverage.

## Risks
The setup path uses `shift 2`, so the invocation format must include the setup name and `--` delimiter. `set -o errexit` and `nounset` make missing variables or failed commands immediate test failures. Feature toggles depend on dummy-device ethtool support.

## Test/Build Signals
A successful full run prints all scenario labels and each `udpgso` invocation ends with `OK`. Missing binaries, unsupported ethtool features, or namespace setup failures abort the script.
