# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_tbf_etsprio.sh

## Purpose
This shared driver validates TBF shaping under a classful PRIO or ETS qdisc, depending on the `QDISC` value set by the wrapper. It also checks a root TBF containing the classful qdisc and per-class TBF children.

## Important APIs/Data Structures
It defines `ALL_TESTS` with `ping_ipv4`, `tbf_test`, and `tbf_root_test`, sources `sch_tbf_core.sh`, and derives `QDISC_TYPE=${QDISC% *}`. Important routines are `tbf_test_one`, `tbf_test`, and `tbf_root_test`.

## Control Flow
After common setup, `tbf_test` installs a classful root qdisc on `$swp2`, attaches TBF qdiscs to class handles for VLAN-derived classes, and measures each class rate through `do_tbf_test`. `tbf_root_test` wraps the classful qdisc below a root TBF and installs child TBF qdiscs for all classes before measuring behavior.

## Dependencies
It depends on `sch_tbf_core.sh`, `lib.sh`, and `tc` support for the selected `QDISC` type plus TBF. It also relies on VLAN traffic classification from the core topology.

## Integration Points
The file is the common bridge between parent qdisc selection and reusable TBF rate tests. It is sourced by `sch_tbf_prio.sh` and `sch_tbf_ets.sh`.

## Risks
Class IDs and parent handles are hard-coded to the selected qdisc layout; syntax differences between PRIO and ETS can break one variant. Rate tests remain timing-sensitive, especially with nested qdiscs.

## Test/Build Signals
Signals are `ping_ipv4` and per-class TBF rate `log_test` results. The script exits through `EXIT_STATUS` when invoked via wrapper.
