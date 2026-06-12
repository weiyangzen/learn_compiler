# Research: sources/linux/tools/testing/selftests/net/gre_ipv6_lladdr.sh

## Purpose
Validates IPv6 link-local address generation and multicast route creation for GRE, GRETAP, IP6GRE, and IP6GRETAP devices under different `addr_gen_mode` settings.

## Important APIs/data structures
Core functions are `setup_basenet`, `check_ipv6_device_config`, `test_gre_device`, `test_gre4`, and `test_gre6`. It tests modes `eui64`, `none`, `stable-privacy`, and `random`, with local/remote addresses set to concrete addresses or `any`.

## Control flow
The script creates one namespace, configures loopback underlay addresses, iterates GRE device types and modes, creates `gretest`, sets `addr_gen_mode`, brings it up, checks link-local address and `ff00::/8` local multicast route, toggles link-local generation while up, and deletes the device.

## Dependencies
It sources `./lib.sh` and uses `setup_ns`, `cleanup_all_ns`, `ip`, `sysctl`, `grep`, IPv6, and GRE tunnel support.

## Integration points
It targets GRE device IPv6 configuration behavior, sysctl-driven address generation, and local route table multicast entries.

## Risks
The test assumes stable `ip -6 address show` text and that `stable_secret` can be configured. Mode `none` expects no link-local address but still expects multicast route creation.

## Test/build signals
`log_test` records one result for each config/update scenario. Failures come from `check_err_fail` when expected link-local state or multicast routes do not match.
