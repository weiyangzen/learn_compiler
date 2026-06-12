# Research: sources/linux/tools/testing/selftests/bpf/progs/test_cgroup1_hierarchy.c

## Purpose

This cgroup-focused selftest validates BPF cgroup link or cgroup hierarchy helpers, including attachment behavior and cgroup object lifetime handling.

## Important APIs/Data Structures

- Functions/program labels: `bpf_link_create_verify`, `BPF_PROG`.
- BPF helpers/kfunc calls: `bpf_task_get_cgroup1`, `bpf_cgroup_ancestor`, `bpf_cgroup_release`, `bpf_link_create_verify`, `bpf_get_current_task_btf`.
- Important structs/types referenced or declared include `cgroup`, `task_struct`.

## Control Flow

- Control flow follows the `SEC()` entry points listed above; each entry performs a small verifier- or helper-focused operation and returns a selftest-visible result.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`.
- Runtime helper/kfunc dependencies: `bpf_task_get_cgroup1`, `bpf_cgroup_ancestor`, `bpf_cgroup_release`, `bpf_link_create_verify`, `bpf_get_current_task_btf`.

## Integration Points

- Libbpf discovers this file through its section names: `lsm/bpf`, `lsm.s/bpf`, `fentry`, `license`.

## Risks

- The main risk is changing small verifier-focused patterns whose exact acceptance or rejection is the purpose of the selftest.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
