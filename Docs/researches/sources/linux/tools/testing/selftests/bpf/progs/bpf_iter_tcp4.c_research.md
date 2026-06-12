# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_tcp4.c

## Purpose
Implements BPF iterator selftest logic for sections `license, iter/tcp`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `license`, `iter/tcp`. Maps/data: no BPF map definition in this file. Functions/callbacks: `hlist_unhashed_lockless`, `timer_pending`, `jiffies_to_clock_t`, `jiffies_delta_to_clock_t`, `sock_i_ino`, `inet_csk_in_pingpong_mode`, `tcp_in_initial_slowstart`, `dump_tcp_sock`, `dump_tw_sock`, `dump_req_sock`, `dump_tcp4`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `hlist_node`, `timer_list`, `sock`, `socket`, `inode`, `socket_alloc`, `inet_connection_sock`, `tcp_sock`, `seq_file`, `fastopen_queue`, `inet_sock`, `tcp_timewait_sock`. Helper/kfunc calls observed: `bpf_jiffies64`, `bpf_ntohs`, `bpf_probe_read_kernel`, `bpf_skc_to_tcp_request_sock`, `bpf_skc_to_tcp_sock`, `bpf_skc_to_tcp_timewait_sock`.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`. Defined macros: `USER_HZ`, `NSEC_PER_SEC`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test-local network constant/type aliases.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `iter/tcp`; iterator run should produce expected seq output or global counter changes without verifier rejection.
