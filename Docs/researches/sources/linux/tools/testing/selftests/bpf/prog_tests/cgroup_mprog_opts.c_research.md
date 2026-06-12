# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_mprog_opts.c

## Purpose
Tests cgroup multi-program attach option semantics for program-based and link-based attach, including before/after ordering, preorder ordering, revision checks, queries, and invalid options.

## Important APIs/data structures
Uses `cgroup_mprog.skel.h`, `bpf_prog_attach_opts`, `bpf_prog_detach_opts`, `bpf_cgroup_opts`, `bpf_prog_query_opts`, `bpf_program__attach_cgroup_opts`, `id_from_prog_fd`, and `id_from_link_fd`.

## Control flow
Subtests attach four getsockopt programs with combinations of `BPF_F_ALLOW_MULTI`, `BPF_F_BEFORE`, `BPF_F_AFTER`, `BPF_F_PREORDER`, `BPF_F_LINK`, and expected revisions. They query ordering and revisions, detach in stages, and check invalid relative IDs, missing relative targets, invalid flag combinations, duplicate attach, and invalid replace combinations.

## Dependencies
Depends on cgroup helper setup, generated `cgroup_mprog` skeleton, kernel support for cgroup mprog attach options, and prog/link ID helper functions.

## Integration points
Validates the userspace syscall/libbpf option contract for precise cgroup program ordering and multi-program attach revisions.

## Risks
Ordering and revision numbers are exact kernel ABI behavior. Preorder mode has stricter rules around relative attach flags, so invalid-case expectations are important.

## Test/build signals
Pass signals are correct attached program counts, queried program ID order `[fd2, fd3, fd1, fd4]`, expected revision values, and expected `-EINVAL`/`-ENOENT` returns for invalid options.
