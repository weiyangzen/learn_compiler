# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sock_create.c

## Purpose
This test validates `BPF_CGROUP_INET_SOCK_CREATE` programs that mutate or deny socket creation. It covers setting socket priority, mark, bound device index, protocol-based denial, and compatibility loading without `expected_attach_type`.

## Important APIs/data structures
`struct sock_create_test` holds a description, raw `struct bpf_insn` program, attach types, socket parameters, expected socket option/value, and expected error. Programs are loaded with `bpf_prog_load(BPF_PROG_TYPE_CGROUP_SOCK)` and attached to a cgroup with `bpf_prog_attach()`.

## Control flow
`test_sock_create()` joins `/sock_create` cgroup and iterates the test table as subtests. `run_test()` loads the raw instruction program, attaches it, creates the requested socket, checks denial or success, optionally reads `SO_PRIORITY`, `SO_MARK`, or `SO_BINDTOIFINDEX`, and detaches/closes resources.

## Dependencies
The test depends on cgroup selftest helpers, raw BPF instruction macros, cgroup socket-create attach support, socket option visibility, and privileges for operations such as `SO_MARK`.

## Integration points
It integrates cgroup socket-create hooks with the socket syscall path. The instruction arrays directly exercise writable `struct bpf_sock` fields and helper `bpf_get_current_uid_gid()`.

## Risks
Raw instruction offsets into `struct bpf_sock` must match kernel UAPI. Root/non-root UID behavior influences the mark test, though expected value is set for the typical privileged selftest environment. Attach/load error handling must distinguish deny-create from unexpected socket failures.

## Test/build signals
Passing requires all raw programs to load and attach, successful mutation of priority/mark/bound interface fields, expected denial for ICMP/ICMPv6 socket creation, and successful compatibility load without `expected_attach_type`.
