# Research: sources/linux/tools/testing/selftests/landlock/net_test.c

## Purpose
Exercises Landlock network access control for TCP bind/connect rights, port matching, layered rulesets, IPv4/IPv6 behavior, UNIX socket non-coverage, and audit logging.

## Important APIs/Data Structures
Uses `landlock_create_ruleset`, `landlock_add_rule`, `landlock_restrict_self`, `LANDLOCK_RULE_NET_PORT`, `landlock_net_port_attr`, and kselftest fixtures. Local helpers model sockets with `service_fixture` and `protocol_variant`, build loopback addresses, normalize bind/connect error returns, and manage test ports from `sock_port_start`.

## Control Flow
Fixture variants cover TCP, MPTCP, UDP, IPv4, IPv6, and UNIX sockets under no sandbox or TCP sandbox. Tests create rulesets, add port rules, enforce them, then call `test_bind_and_connect()` to validate bind, listen, connect, accept, and datagram paths. Later tests cover unknown access masks, invalid rule values, port overflow, byte order, filesystem-plus-network rulesets, port zero/low ports, and audit records.

## Dependencies
Depends on Landlock UAPI headers, sockets, namespace/capability helpers from `common.h`, and audit helpers from `audit.h`.

## Integration Points
Integrated into the Landlock kselftest harness through `TEST_F` fixtures and `TEST_HARNESS_MAIN`. It also verifies kernel audit integration through expected Landlock audit records.

## Risks
Tests depend on loopback setup in a new network namespace, capabilities, exact errno behavior, and host support for protocol variants such as MPTCP. Audit assertions can be sensitive to logging configuration.

## Test/Build Signals
Successful build requires the selftest harness and Landlock headers. Runtime success is shown by all fixture variants passing and audit record counters matching expected access/domain records.
