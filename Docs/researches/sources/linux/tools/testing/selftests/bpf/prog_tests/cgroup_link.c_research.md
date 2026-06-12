# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_link.c

## Purpose
Tests cgroup BPF link attachment, inheritance, interaction with legacy attachments, link program update, link info after cgroup closure/detach, and auto-detach on cgroup cleanup.

## Important APIs/data structures
Uses `test_cgroup_link.skel.h`, `struct bpf_link`, `bpf_program__attach_cgroup`, `bpf_link__update_program`, `bpf_link_update`, `bpf_link__detach`, `bpf_prog_query`, `bpf_prog_attach`, `bpf_prog_detach2`, and `bpf_link_info`.

## Control flow
The serial test creates a four-level cgroup hierarchy, attaches link-based egress programs at each level, verifies call counts through ping, queries direct and effective programs, removes/re-adds links, mixes legacy and link attachments, tests exclusive attach conflicts, updates link programs to alternate programs, closes cgroup FDs, reads link info, detaches one link, and finally cleans the cgroup environment to verify auto-detach.

## Dependencies
Depends on cgroup helpers, generated skeleton, `ping`, link-info helper routines from `testing_helpers.h`, and cgroup skb egress support.

## Integration points
Exercises the modern BPF link lifecycle for cgroup programs and its compatibility boundaries with legacy `bpf_prog_attach`.

## Risks
The test combines many lifecycle states, so cleanup must handle partially attached links and legacy attaches. Expected call counts depend on inheritance and whether links remain active after cgroup FDs close.

## Test/build signals
Pass signals include exact BSS call counters, expected effective program counts, failed exclusive/link mixing where required, successful compare-exchange update, cgroup ID behavior in link info, and zero calls after environment cleanup.
