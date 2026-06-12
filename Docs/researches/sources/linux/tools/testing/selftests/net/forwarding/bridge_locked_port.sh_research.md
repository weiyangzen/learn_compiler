# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_locked_port.sh

## Purpose

`bridge_locked_port.sh` tests bridge locked port and MAC Authentication Bypass behavior. It validates that locked ports block traffic until an authorized FDB entry exists, that VLAN and IPv6 paths follow the same rule, and that MAB creates, moves, flushes, and bypasses locked FDB entries correctly.

## Important APIs and Data Structures

- `ALL_TESTS` includes IPv4, IPv6, VLAN, MAB, roam, configuration, flush, and redirect tests.
- Setup helpers are `h1_create()`, `h2_create()`, `switch_create()`, `setup_prepare()`, and `cleanup()`.
- Tests use bridge link attributes `locked`, `learning`, and `mab`, and FDB flags such as `static` and `locked`.
- Traffic helpers include `ping_do`, `ping6_do`, `mac_get`, and mausezahn via `$MZ`.
- Feature probes `check_locked_port_support` and `check_port_mab_support` come from forwarding `lib.sh`.

## Control Flow

Setup creates two hosts with IPv4/IPv6 addresses and VLAN 100 subinterfaces, builds VLAN-filtering bridge `br0`, enslaves two switch ports, disables learning on `swp1`, and brings devices up. Basic locked-port tests first prove connectivity, enable locking on `swp1`, prove traffic fails without an FDB entry, add the relevant static FDB entry, and prove traffic succeeds. VLAN and IPv6 tests repeat the same model for VLAN 100 and IPv6.

MAB tests enable learning plus locked plus MAB on `swp1`, inject traffic, check that locked FDB entries are created but do not authorize forwarding until replaced with static entries, and then clean up. Roam tests verify entries can move to an unlocked port but not back to a locked port. Configuration tests enforce that MAB requires both locked and learning. Flush tests ensure disabling MAB removes only locked entries for that port. Redirect tests use tc `mirred` redirection to prove redirected traffic can pass without creating locked entries, then verifies normal locked behavior after removing the filter.

## Dependencies

The script depends on forwarding `lib.sh`, root networking privileges, `ip`, `bridge`, `tc`, mausezahn, ping helpers, VLAN device helpers, VRF helpers, and kernel/iproute2 support for locked bridge ports and MAB.

## Integration Points

It integrates with Linux bridge port security controls, FDB learning and authorization, VLAN filtering, IPv4/IPv6 forwarding through bridge ports, and tc ingress redirection. The test is part of the forwarding harness and uses its feature probes, setup lifecycle, and result logging.

## Risks

The tests depend on exact bridge FDB text output containing `locked` and the expected device. MAB learning is traffic-triggered, so packet injection timing can affect visibility. Cleanup must remove FDB entries, qdiscs, filters, VLANs, and link attributes to avoid contaminating later tests. Redirect behavior spans bridge and tc subsystems, so failures can come from either side.

## Test and Build Signals

Feature probes skip unsupported locked-port or MAB cases. Passing signals are failed pings while locked and unauthorized, successful pings after static FDB authorization, locked FDB creation only when MAB is enabled, valid MAB configuration constraints, locked-entry flush on MAB disable, blocked roaming to locked ports, and successful tc redirect without locked-entry creation.
