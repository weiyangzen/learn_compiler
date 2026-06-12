# Research: sources/linux/tools/testing/selftests/bpf/progs/test_cgroup_link.c

## Purpose

This cgroup-focused selftest validates BPF cgroup link or cgroup hierarchy helpers, including attachment behavior and cgroup object lifetime handling.

## Important APIs/Data Structures

- Functions/program labels: `egress`, `egress_alt`.
- Important structs/types referenced or declared include `__sk_buff`.

## Control Flow

- Control flow follows the `SEC()` entry points listed above; each entry performs a small verifier- or helper-focused operation and returns a selftest-visible result.

## Dependencies

- Direct includes: `linux/bpf.h`, `bpf/bpf_helpers.h`.

## Integration Points

- Libbpf discovers this file through its section names: `cgroup_skb/egress`, `license`.

## Risks

- The main risk is changing small verifier-focused patterns whose exact acceptance or rejection is the purpose of the selftest.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
