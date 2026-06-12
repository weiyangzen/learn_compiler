# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_qdisc.c

## Purpose

This file tests BPF qdisc struct-ops programs for FIFO and fair-queueing behavior, qdisc attachment rules, incomplete qdisc ops rejection, and default qdisc integration with multi-queue devices.

## Important APIs/data structures

- Skeletons: `bpf_qdisc_fifo`, `bpf_qdisc_fq`, and `bpf_qdisc_fail__incompl_ops`.
- TC hook options: `DECLARE_LIBBPF_OPTS(bpf_tc_hook, ...)` with `attach_point = BPF_TC_QDISC`, `parent`, `handle`, and `qdisc`.
- Network helpers: `start_server()`, `connect_to_fd()`, `send_recv_data()`, `netns_new()`, `netns_free()`, and `write_sysctl()`.
- External commands through `SYS`: `ip link add`, `tc qdisc add/delete`, and `tc class add`.
- `LO_IFINDEX` and `total_bytes` define the loopback target and data volume.

## Control flow

`test_ns_bpf_qdisc()` runs FIFO, FQ, attach-to-mq, attach-to-non-root, and incomplete-ops subtests. `test_fifo()` and `test_fq()` load and attach struct-ops skeletons, then call `do_test()` to create a BPF TC qdisc hook on loopback, establish a TCP connection, send and receive 10 MiB, and destroy the hook. `test_qdisc_attach_to_mq()` creates a veth pair, installs an `mq` root qdisc, and verifies attaching a BPF qdisc under an `mq` class succeeds. `test_qdisc_attach_to_non_root()` installs an `htb` qdisc/class and expects a BPF qdisc attach to a non-root parent on loopback to fail. `test_incompl_ops()` expects attaching an incomplete qdisc struct-ops map to fail.

`serial_test_bpf_qdisc_default()` runs `test_default_qdisc_attach_to_mq()`, which temporarily writes `/proc/sys/net/core/default_qdisc` to `bpf_fifo`, creates a new netns and veth/mq setup, and asserts the BPF qdisc init callback was called.

## Dependencies

The file depends on qdisc kernel headers, `test_progs.h`, `network_helpers.h`, generated qdisc skeletons, `ip` and `tc` tools, loopback ifindex 1, and permission to manipulate qdiscs, veth devices, network namespaces, and `net.core.default_qdisc`.

## Integration points

The exported entrypoints are `test_ns_bpf_qdisc()` and `serial_test_bpf_qdisc_default()`. The test integrates BPF struct-ops registration with libbpf TC qdisc hook creation and kernel qdisc hierarchy rules.

## Risks

The test mutates global or namespace networking state and, in the default qdisc case, a sysctl. Cleanup must restore the default qdisc and delete temporary qdiscs/devices. External command failures or missing `tc`/`ip` tooling can block meaningful execution. Loopback ifindex is assumed to be 1.

## Test/build signals

Build success requires all qdisc skeletons. Runtime success is indicated by successful FIFO/FQ data transfer, successful BPF qdisc attach under `mq`, expected failure under non-root `htb`, expected incomplete-ops attach failure, and `init_called == true` when `bpf_fifo` is configured as the default qdisc.
