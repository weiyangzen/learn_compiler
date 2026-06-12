# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_skc_cls_ingress.c

## Purpose
Tests BTF-aware socket class access from a TC ingress BPF program, including TCP listener/request socket fields and syncookie helpers for IPv4, IPv6, and dual-stack sockets.

## Important APIs/data structures
Uses `test_btf_skc_cls_ingress.skel.h`, `bpf_tc_hook`, `bpf_tc_opts`, `netns_obj`, network helper options, BPF skeleton BSS fields for socket addresses, ports, cookies, line numbers, and MSS values.

## Control flow
Each subtest creates and joins a netns, attaches the skeleton's `cls_ingress` program to loopback ingress, sets sysctls, starts a TCP server, connects a client, accepts the connection, and checks BSS-observed socket state. Syncookie subtests force syncookies and validate generated/received cookies.

## Dependencies
Depends on netns helpers, TC clsact support, loopback interface, sysctl writes for TCP options and syncookies, and normal socket helpers.

## Integration points
Connects BPF TC ingress execution with kernel socket BTF field access and network-helper driven TCP flows.

## Risks
The test is sensitive to network namespace setup, sysctl permissions, IPv6 availability, TCP option behavior, and kernel syncookie details. BPF program failures are reported through a BSS line number.

## Test/build signals
Pass signals include successful TC attachment, accepted TCP connections, expected listener/request socket ports, zero cookies when disabled, matching nonzero cookies when enabled, and MSS within expected bounds.
