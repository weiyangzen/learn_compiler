# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_tbf_core.sh

## Purpose
This shared core builds the topology and measurement helpers for TBF qdisc tests. It supplies VLAN-separated traffic classes and rate validation used by root, PRIO, and ETS TBF driver scripts.

## Important APIs/Data Structures
It defines `NUM_NETIFS=4`, `CHECK_TC=yes`, `ipaddr`, `host_create`, `h1_create`, `h2_create`, `switch_create`, `setup_prepare`, `ping_ipv4`, `tbf_get_counter`, `__tbf_test`, and `do_tbf_test`. VLANs 10 and 11 represent two traffic classes, and `$h2` ingress tc filters count bytes per VLAN.

## Control Flow
Setup creates host VLAN uppers, per-VLAN bridges between `$swp1` and `$swp2`, and ingress counters on H2. Driver scripts install TBF qdiscs on `$swp2`. `do_tbf_test` starts traffic for a VLAN, waits for burst depletion, samples counters over ten seconds, and checks measured rate against the configured Mbit rate.

## Dependencies
It sources `$lib_dir/lib.sh` and requires `tc`, VLANs, bridges, mausezahn/start_traffic helpers, counter polling, and MTU helpers. Drivers provide actual qdisc installation routines.

## Integration Points
The core connects classful or root qdisc configurations to uniform traffic and measurement logic. It is the shared foundation for `sch_tbf_root.sh` and `sch_tbf_etsprio.sh`.

## Risks
Rate measurements depend on stable timing and traffic generator throughput. The test allows a tight +/-5 percent window, with `xfail_on_slow` acknowledging slow environments. Driver scripts must ensure TBF is installed on the right class before calling `do_tbf_test`.

## Test/Build Signals
Signals are ping reachability and `log_test` results for measured TBF rates. There is no direct standalone execution result beyond sourced use.
