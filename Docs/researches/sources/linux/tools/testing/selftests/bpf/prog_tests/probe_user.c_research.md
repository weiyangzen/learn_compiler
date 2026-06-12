# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/probe_user.c

## Purpose
This test validates BPF probe read/write behavior on user memory passed to socket syscalls, primarily `connect()` arguments.

## Important APIs/data structures
- `prog_names` lists kprobe programs to attach; `handle_sys_socketcall` is included on s390x.
- Local `struct test_pro_bss` mirrors the BPF `.bss` layout with `old` sockaddr and `test_pid`.
- Uses `bpf_map__set_initial_value()` to seed the BSS map before load.

## Control flow
The test opens `test_probe_user.bpf.o`, finds each required kprobe program, initializes the BSS map with the current PID, loads the object, finds the BSS map fd, and attaches all kprobes. It creates an IPv4 sockaddr, calls `connect()` on a TCP socket, then reads BSS results. It checks that the BPF program captured the original sockaddr and that the user-space `curr` sockaddr was overwritten with `0xab` bytes by the BPF probe write path.

## Dependencies
Requires kprobe attachability for syscall connect paths, architecture-specific program names, the compiled BPF object, and libbpf map initial-value support.

## Integration points
The test directly opens a BPF object instead of a skeleton. It coordinates with BPF via the named `test_pro.bss` map and validates effects on the userspace syscall argument buffer.

## Risks
Syscall symbol naming differs by architecture, hence the conditional s390x program. Probe-write behavior against user memory is sensitive and may be restricted by kernel policy or verifier changes.

## Test/build signals
Pass requires object open/load, all kprobe attachments, successful socket creation, BSS lookup showing original sockaddr, and in-place sockaddr mutation to the expected `0xab` pattern.
