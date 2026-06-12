# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tc_bpf.c

## Purpose
This selftest validates libbpf's classic TC BPF API on the loopback device. It covers `bpf_tc_hook_create()`, `bpf_tc_attach()`, `bpf_tc_query()`, and `bpf_tc_detach()` for ingress and egress hooks, plus negative API validation and a non-root capability-loading case.

## Important APIs/data structures
- `struct bpf_tc_hook` describes the target interface, attach point, and optional parent handle.
- `struct bpf_tc_opts` carries handle, priority, program fd/id, and flags such as `BPF_TC_F_REPLACE`.
- `TEST_DECLARE_OPTS()` builds common valid and invalid option combinations.
- The generated `test_tc_bpf.skel.h` skeleton provides the `cls` SCHED_CLS program.
- `cap_enable_effective()` and `cap_disable_effective()` are used to test loading with `CAP_BPF` and `CAP_NET_ADMIN` but without `CAP_SYS_ADMIN`/`CAP_PERFMON`.

## Control flow
`test_tc_bpf()` runs two subtests. `tc_bpf_root()` loads the skeleton, creates or reuses loopback TC hooks, validates custom-hook rejection, runs `test_tc_bpf_basic()` on ingress and egress, and then exercises `test_tc_bpf_api()`. `test_tc_bpf_basic()` attaches one program, checks that handle/priority/prog_id are populated, replaces the program at the same slot, queries it, and detaches it. `test_tc_bpf_api()` intentionally passes null hooks, invalid ifindexes, invalid attach points, invalid parents, bad flags, missing handle/priority combinations, and overlarge priority values to verify expected `-EINVAL` or `-EOPNOTSUPP` paths.

## Dependencies
The file depends on `test_progs.h`, Linux `pkt_cls` definitions, libbpf TC APIs, `cap_helpers.h`, and the generated BPF skeleton `test_tc_bpf.skel.h`. It assumes loopback ifindex `1` and kernel support for TC clsact-style BPF attachment.

## Integration points
The test is registered through the `test_tc_bpf()` entry point used by the BPF selftest runner. It integrates userspace libbpf option validation with kernel TC hook behavior and the BPF program metadata returned by `bpf_prog_get_info_by_fd()`.

## Risks
The test is sensitive to loopback TC state left by earlier failures, so cleanup uses broad ingress/egress destruction when a hook was created. Error-code expectations are part of the API contract; changes in libbpf validation order or kernel TC custom-hook support can require coordinated updates. The non-root capability subtest depends on ambient process capability behavior.

## Test/build signals
Passing signals include successful skeleton load, expected TC attach/query/detach results, correct `prog_id` reporting, and expected negative error codes. Build coverage comes from compiling against current libbpf TC option structures and the generated skeleton.
