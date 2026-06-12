# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ns_current_pid_tgid.c

## Purpose
Tests namespace-aware current pid/tgid reporting from BPF in root and new PID namespaces, across tracepoint, cgroup bind, and sk_msg contexts.

## Important APIs/data structures
Uses `test_ns_current_pid_tgid.skel.h`, `clone(CLONE_NEWPID)`, `/proc/self/ns/pid` stat device/inode, `sys_gettid`, cgroup attach, `BPF_SK_MSG_VERDICT`, and socket helpers.

## Control flow
`get_pid_tgid()` records the current pid namespace dev/ino and expected userspace pid/tgid into BSS. The tracepoint test attaches `tp_handler`, sleeps to trigger, and checks BSS pid/tgid. The cgroup test attaches `cgroup_bind4` and starts an IPv4 server. The sk_msg test attaches verdict to a sockmap, creates an IPv6 connection, inserts the client fd, sends data, and checks BSS. New-namespace wrappers run these functions in a cloned PID namespace where the child is pid 1.

## Dependencies
Requires PID namespace privileges, cgroup helpers for the cgroup variant, sk_msg support, and local networking helpers.

## Integration points
Validates BPF helper behavior against namespace identity rather than only global pid/tgid values.

## Risks
`clone(CLONE_NEWPID)` can fail without permissions. The tracepoint test uses `usleep(1)` and a TODO notes a better tracepoint should be used.

## Test/build signals
Passing signals are BSS `user_pid` and `user_tgid` matching the host-observed values in both root and new namespace contexts, plus successful cgroup/sk_msg triggers.
