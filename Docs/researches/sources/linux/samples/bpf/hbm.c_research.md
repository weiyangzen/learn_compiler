# Research: sources/linux/samples/bpf/hbm.c

## Purpose
Loads and attaches a cgroup skb BPF program that enforces Host Bandwidth Manager egress limits, optionally reports stats, debug trace output, and work-conserving rate adjustments.

## Important APIs/Data Structures
Important globals include `rate`, `minRate`, `dur`, `stats_flag`, `loopback_flag`, `debugFlag`, `work_conserving_flag`, `no_cn_flag`, `edt_flag`, `bpf_prog`, `obj`, and `queue_stats_fd`. Key functions are `prog_load`, `run_bpf_prog`, `read_trace_pipe2`, `do_error`, `Usage`, and `main`. It uses `struct hbm_queue_stats` from `hbm.h`.

## Control Flow
`main` parses options, selects `hbm_out_kern.o` or `hbm_edt_kern.o`, enables libbpf strict mode, and calls `run_bpf_prog`. The runner loads the object, finds the cgroup egress section and `queue_stats` map, creates/joins a cgroup, initializes stats/rate policy, attaches and pins the BPF link, sleeps or adjusts rate based on `eth0` tx bytes, writes optional stats, and cleans up objects/links.

## Dependencies
Depends on libbpf, cgroup helper functions, bpffs, cgroup setup privileges, `hbm.h`, `bpf_util.h`, a paired HBM BPF object, `/sys/class/net/eth0/statistics/tx_bytes` for work-conserving mode, and tracefs for debug mode.

## Integration Points
Pairs with `hbm_out_kern.c`, `hbm_edt_kern.c`, `hbm_kern.h`, `hbm.h`, and `do_hbm_test.sh`. It is built as the `hbm` sample and controls runtime policy through the shared `queue_stats` BPF map.

## Risks
The code assumes cgroup and `eth0` topology, only looks for `cgroup_skb/egress`, and uses fixed-size path buffers with `sprintf`. Debug mode enters an infinite trace-pipe read after the duration path. Error cleanup only calls `cleanup_cgroup_environment` on failures.

## Test/Build Signals
Successful run prints selected HBM program, pins `/sys/fs/bpf/hbm<id>`, and exits after `-t`. With `-s`, it writes `hbm.<id>.out` stats. Build must link libbpf and cgroup helper object.
