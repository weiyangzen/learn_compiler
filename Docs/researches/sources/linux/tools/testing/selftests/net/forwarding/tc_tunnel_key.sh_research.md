# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_tunnel_key.sh

## Purpose
This selftest validates the `tunnel_key` action's `nofrag` option for externally controlled VXLAN encapsulation. It checks that oversized encapsulated packets avoid fragmentation when `nofrag` is set and fragment when it is removed.

## Important APIs/Data Structures
`ALL_TESTS` contains `tunnel_key_nofrag_test`. The topology creates a VXLAN external device `h1-et`, clsact on the tunnel and switch port, adjusted MTUs, and flower filters matching `ip_flags nofrag`, `firstfrag`, and `nofirstfrag`.

## Control Flow
Setup creates H1/H2 and switch interfaces, enables forwarding, creates `h1-et`, and checks iproute2 support for `tunnel_key nofrag`. The test installs fragment-classifying filters on `$swp1`, applies `tunnel_key set ... nofrag`, sends small and oversized packets, checks counters, then changes the action without `nofrag` and expects fragment counters to advance.

## Dependencies
It sources `tc_common.sh` and `lib.sh`, and depends on VXLAN external mode, `tc tunnel_key`, flower IP flag matches, mausezahn, MTU helpers, and optional offload support.

## Integration Points
The file integrates tc tunnel metadata actions with VXLAN encapsulation and IP fragmentation behavior. It validates both action configuration and downstream flower observability of fragment flags.

## Risks
Feature detection is tied to `tc action add action tunnel_key help` output. MTU calculations are sensitive to encapsulation overhead. Offload support for nofrag may differ from software behavior.

## Test/Build Signals
Signals are fragment classifier counter checks and `log_test` output, with optional offload rerun. The script is runtime-only.
