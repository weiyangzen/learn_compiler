# Research: sources/linux/tools/testing/selftests/bpf/test_sockmap.c

## Purpose
`test_sockmap.c` is a standalone sockmap/sockhash/kTLS selftest runner. It loads sockmap BPF objects, creates loopback TCP socket pairs, attaches parser/verdict/txmsg/cgroup programs, drives sendmsg/sendpage/ping-pong traffic, verifies data transformations, and reports pass/fail counts for many TX message scenarios.

## Important APIs/data structures
Global sockets `s1`, `s2`, `c1`, `c2`, `p1`, and `p2` form two TCP connections. `map_fd[]`, `maps[]`, `progs[]`, and `links[]` hold loaded libbpf maps, programs, and sockmap links. `struct sockmap_options` captures CLI/test knobs such as verbosity, sendpage, data verification, drop expectations, iovec shape, rate, selected map object, and whitelist/blacklist. `struct _test` maps a title to a test function. Important functions include `sockmap_init_sockets()`, `sockmap_init_ktls()`, `msg_loop()`, `msg_loop_sendpage()`, `msg_verify_data()`, `sendmsg_test()`, `run_options()`, `populate_progs()`, and the `test_txmsg_*()` matrix.

## Control flow
`main()` parses `getopt_long()` options, creates or opens a cgroup, enables libbpf strict mode, and either runs the full selftest matrix or a single selected mode. Full selftests iterate sockmap, sockhash, and kTLS variants through `__test_selftests()`, which loads the object and runs filtered `_test` entries. Each subtest resets global txmsg flags, sets scenario-specific flags, and calls `test_exec()`. `run_options()` attaches BPF programs, initializes sockets, fills maps with sockets and control values, runs ping-pong/sendmsg/sendpage traffic, then detaches links, clears maps, closes sockets, and detaches the cgroup program.

## Dependencies
The file depends on libbpf, Linux BPF/socket/TLS/cgroup APIs, POSIX fork/wait/select/ioctl/sendfile, `bpf_util.h`, and `cgroup_helpers.h`. It expects `test_sockmap_kern.bpf.o` and `test_sockhash_kern.bpf.o` to be built with specific map names.

## Integration points
It integrates with cgroup sock_ops attachment (`BPF_CGROUP_SOCK_OPS`), `bpf_program__attach_sockmap()`, sockmap/sockhash maps, TLS ULP setup, and the kselftest harness as a standalone executable. Whitelist/blacklist filters allow targeted matrix subsets.

## Risks
The runner uses many global flags that must be reset between subtests; missed reset can cross-contaminate scenarios. It assumes fixed map/program ordering from object iteration and fixed map names. Several paths use `assert()` and child exits, so cleanup may be incomplete on hard failure. Timing/select timeouts, forced socket buffers, kTLS support, privileges, and port reuse can make tests environment-sensitive.

## Test/build signals
Successful full run prints per-subtest `sockmap`/`sockhash`/`ktls` lines and a final `Pass: N Fail: M`. Single-mode runs return the `run_options()` error. Build/runtime require root-like networking privileges, cgroup support, libbpf strict mode compatibility, and the matching kernel BPF objects.
