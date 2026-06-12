# Research: sources/linux/samples/bpf/do_hbm_test.sh

## Purpose
Runs HBM bandwidth-management tests by launching the `hbm` loader, generating traffic with iperf3 or netperf, and reporting goodput and optional detailed stats.

## Important APIs/Data Structures
Key shell functions are `Usage`, `config_bpffs`, `start_hbm`, and `processArgs`. Important variables include direction/rate/duration/flow settings, congestion control, qdisc/netem options, bpffs path, cgroup id, and stats/debug flags.

## Control Flow
The script parses options, mounts bpffs if needed, starts `./hbm`, joins the created cgroup, optionally configures ECN and qdisc/netem, runs ping plus netperf or iperf3 workloads, aggregates throughput, restores sysctls/qdiscs, kills the HBM process, removes pinned programs, and optionally stops a local netserver.

## Dependencies
Depends on bash, root privileges, cgroup path `/sys/fs/cgroup/unified`, bpffs, `hbm`, iperf3 or netperf/netserver, ping6, tc, sysctl, loopback or remote host networking, and optional `eth0` qdisc configuration.

## Integration Points
Exercises `hbm.c` plus `hbm_out_kern.o` or `hbm_edt_kern.o`, and consumes stats files emitted by `hbm`.

## Risks
It assumes fixed cgroup and network interface paths, uses legacy arithmetic and process discovery via `ps|grep`, and cleanup is not trap-based for every failure path. It may change system TCP congestion control, ECN, and qdisc settings.

## Test/Build Signals
A successful run prints aggregate goodput or detailed HBM/netperf/iperf stats and leaves no pinned `/sys/fs/bpf/hbm*` programs. Failures often show missing tools, cgroup path absence, or permission errors.
