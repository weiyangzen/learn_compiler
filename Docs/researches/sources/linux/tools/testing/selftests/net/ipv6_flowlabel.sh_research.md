# Research: sources/linux/tools/testing/selftests/net/ipv6_flowlabel.sh

## Purpose
This wrapper runs IPv6 flowlabel management and data-path regression tests in separate network namespaces to avoid sharing flowlabel manager state between scenarios.

## Important APIs and Data Structures
The script is a linear list of `./in_netns.sh` invocations. It runs `ipv6_flowlabel_mgr`, then `ipv6_flowlabel` with `auto_flowlabels` disabled, enabled, ping sockets enabled, flowinfo-send enabled, and ping sockets plus flowinfo-send enabled.

## Control Flow
With `set -e`, each scenario prints a label, configures any needed sysctls inside its namespace, and runs the corresponding binary. If all commands succeed, the script prints `OK. All tests passed`.

## Dependencies
It depends on `in_netns.sh`, sysctl, `ipv6_flowlabel_mgr`, `ipv6_flowlabel`, IPv6 flowlabel support, and ping socket support for the ping scenarios.

## Integration Points
This is the intended entry point for both flowlabel C tests. It isolates management database lifetime and supplies per-scenario sysctl state.

## Risks
Missing ping socket or flowlabel sysctls cause hard failures. Because each test runs in its own namespace, failures may be hard to reproduce by manually running only the binary without duplicating the sysctl setup.

## Test/Build Signals
There is no compile step in the script. Success is the final `OK. All tests passed`; any failing namespace command aborts because of `set -e`.
