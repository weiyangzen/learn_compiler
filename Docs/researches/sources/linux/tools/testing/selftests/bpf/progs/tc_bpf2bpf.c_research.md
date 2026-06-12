# Research: sources/linux/tools/testing/selftests/bpf/progs/tc_bpf2bpf.c

## Purpose

This is a compact TC classifier selftest for bpf-to-bpf calls. It verifies that a TC entry program can call a subprogram and still satisfy packet-program verifier constraints.

## Important APIs/Data Structures

- Functions/program labels: `subprog_tc`, `entry_tc`.
- BPF helpers/kfunc calls: `bpf_skb_change_proto`.
- Important structs/types referenced or declared include `__sk_buff`.

## Control Flow

- Control flow follows the `SEC()` entry points listed above; each entry performs a small verifier- or helper-focused operation and returns a selftest-visible result.

## Dependencies

- Direct includes: `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_skb_change_proto`.

## Integration Points

- Libbpf discovers this file through its section names: `tc`, `license`.

## Risks

- The main risk is changing small verifier-focused patterns whose exact acceptance or rejection is the purpose of the selftest.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
