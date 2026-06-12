# Research: sources/linux/tools/testing/selftests/net/fcnal-test.sh

## Purpose
`fcnal-test.sh` is the shared functional networking test driver for IPv4, IPv6, VRF, routing lookup, bind, TCP/UDP, ICMP, netfilter, and selected real-world use cases. It focuses on how traffic behaves across global and VRF contexts, local versus remote addresses, bound devices, missing servers, TCP MD5, policy/routing changes, and bridge/NAT interactions.

## Important APIs/data structures
The script defines namespace/device constants (`NSA_DEV`, `NSB_DEV`, `NSC_DEV`, `VRF`, `VRF_TABLE`), IPv4/IPv6 address sets, loopback addresses, non-local freebind addresses, multicast/broadcast addresses, and TCP MD5 passwords. It uses `TESTS_IPV4`, `TESTS_IPV6`, and `TESTS_OTHER` to map selectors to suite functions. Helpers include `setup_cmd*`, `run_cmd*`, `log_test`, `kill_procs`, `set_sysctl`, `get_linklocal`, `create_vrf`, `create_ns`, `connect_ns`, `setup`, and `cleanup`.

## Control flow
Option parsing selects all suites, IPv4 only, IPv6 only, "other", or a named test. The driver checks for the generated `nettest` helper, initializes counters, dispatches each selected function through a case statement, cleans up namespaces, and exits fail, skip, or pass based on counters. Suite functions repeatedly call `setup()` with or without VRF, launch `nettest` servers, use ping/ping6, manipulate routes/sysctls/iptables, and log each expected success or failure.

## Dependencies
The script depends on `lib.sh`, generated `nettest`, `ip`, ping/ping6, VRF support, network namespaces, iptables/ip6tables, optional `br_netfilter`, and kernel support for TCP MD5, freebind, VRF table lookups, and related routing semantics.

## Integration points
Tiny wrappers `fcnal-ipv4.sh`, `fcnal-ipv6.sh`, and `fcnal-other.sh` select portions of this file for kselftest. The script is also directly runnable with `-t`, `-4`, `-6`, `setup`, and `vrf_setup` options for targeted debugging.

## Risks
The file is large and stateful: many tests rely on cleanup killing `nettest`/ping processes and deleting namespaces after each scenario. Some expectations depend on sysctl defaults, FIPS mode, optional module availability, and timing around server startup. Shared global variables make new tests prone to leaking state unless they call setup/cleanup consistently.

## Test/build signals
`check_gen_prog "nettest"` is the key build/runtime prerequisite. The final output reports passed and failed counts; nonzero failures exit 1, zero successes exit `$ksft_skip`, and successful runs exit 0.
