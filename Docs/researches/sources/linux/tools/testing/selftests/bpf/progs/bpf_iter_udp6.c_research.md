# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_udp6.c

## Purpose
Implements BPF iterator selftest logic for sections `license, iter/udp`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `license`, `iter/udp`. Maps/data: no BPF map definition in this file. Functions/callbacks: `sock_i_ino`, `dump_udp6`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `sock`, `socket`, `inode`, `socket_alloc`, `bpf_iter__udp`, `seq_file`, `udp_sock`, `in6_addr`, `udp6_sock`, `inet_sock`. Helper/kfunc calls observed: `bpf_ntohs`, `bpf_probe_read_kernel`, `bpf_skc_to_udp6_sock`.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`. Defined macros: `IPV6_SEQ_DGRAM_HEADER`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test-local network constant/type aliases.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `iter/udp`; iterator run should produce expected seq output or global counter changes without verifier rejection.
