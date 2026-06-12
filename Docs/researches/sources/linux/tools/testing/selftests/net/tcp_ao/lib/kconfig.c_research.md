# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/kconfig.c

## Purpose

`lib/kconfig.c` detects whether the running kernel supports features required or optionally used by TCP-AO selftests. It provides lazy, cached probes for network namespaces, veth, TCP-AO, TCP-MD5, VRF, and ftrace.

## Important APIs and Data Structures

The public API is `kernel_config_has(enum test_needs_kconfig k)`, with skip explanations exported in `tests_skip_reason`. Probe helpers are `has_net_ns`, `has_veth`, `has_tcp_ao`, `has_tcp_md5`, `has_vrfs`, and `has_ftrace`.

The important data structure is `struct kconfig_t`, containing cached `_error` state and a `check_kconfig` callback. The `kconfig[]` array maps each `enum test_needs_kconfig` value to its probe function and is protected by `kconfig_lock`.

## Control Flow

On first request for a feature, `kernel_config_has` locks the cache, runs the corresponding probe if its state is `KCONFIG_UNKNOWN`, stores the resulting error code, and returns true only when the cached error is zero. Probes use real kernel APIs rather than config files: they open namespace paths, create veth or VRF devices in temporary namespaces, try TCP-AO or TCP-MD5 socket options, and call tracing setup.

## Dependencies

This file depends on helper APIs declared in `aolib.h`, including namespace creation, netlink veth/VRF creation, TCP-AO/TCP-MD5 key setup, and ftrace setup. It also depends on sockets and `/proc/self/ns/net`.

## Integration Points

Tests call `kernel_config_has` directly or through `should_skip_test` to decide whether to skip optional paths. The ftrace probe is also the entry point that initializes tracing for tracepoint-aware tests.

## Risks

The probes can have side effects, especially ftrace setup and temporary namespace/device creation. Error handling distinguishes unsupported features from unexpected probe failures, but unusual kernel errors can still abort the test suite. Results are cached for the process, so feature state changes after startup are ignored.

## Test and Build Signals

Build success requires the rest of the TCP-AO helper library. Runtime signals are accurate skip messages for unsupported features and absence of `test_error("Failed to initialize kconfig ...")` during lazy probing.
