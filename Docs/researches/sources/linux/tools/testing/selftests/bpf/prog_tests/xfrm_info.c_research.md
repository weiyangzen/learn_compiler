# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xfrm_info.c

## Purpose
Tests BPF TC helpers that set and get XFRM `if_id` metadata across an IPsec/XFRM tunnel topology.

## Important APIs/Data Structures
Uses `xfrm_info` skeleton, TC hook/attach APIs, XFRM state/policy shell commands, netlink helpers `rtattr_add*` to create an external-mode XFRM interface, BSS fields `req_if_id` and `resp_if_id`, and ping validation.

## Control Flow
`test_xfrm_info()` cleans up, configures underlay namespaces/veth pairs, configures XFRM tunnel state/policies and XFRM interfaces, then runs `_test_xfrm_info()`. The subtest loads BPF programs, attaches ingress and egress TC programs to NS0 `ipsec0`, pings the overlay destination with two requested if_ids, and checks the response if_id matches.

## Dependencies
Depends on netns, veth, XFRM interfaces, route netlink, ESP tunnel support, ping, TC, `network_helpers.h`, and `xfrm_info.skel.h`.

## Integration Points
Integrates TC BPF with XFRM tunnel metadata selection and observation through external-mode xfrmi devices.

## Risks
Requires kernel XFRM and iproute/netlink support. The manual netlink external-device creation exists because older iproute2 may lack the option, so netlink layout changes could affect setup.

## Test/Build Signals
Success includes underlay/overlay setup, TC attachment on `ipsec0`, successful pings to both tunnel endpoints, and `resp_if_id` equal to requested if_id for both paths.
