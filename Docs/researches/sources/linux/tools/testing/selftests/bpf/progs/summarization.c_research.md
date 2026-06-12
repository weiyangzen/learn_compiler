# Research: sources/linux/tools/testing/selftests/bpf/progs/summarization.c

## Purpose

This verifier selftest exercises BPF subprogram effect summarization. It uses packet-data-changing helpers and sleepable user-copy helpers to check whether verifier summaries preserve packet-pointer and sleepability constraints.

## Important APIs/Data Structures

- Functions/program labels: `changes_pkt_data`, `does_not_change_pkt_data`, `main_changes_with_subprogs`, `main_changes`, `main_does_not_change`, `might_sleep`, `does_not_sleep`, `main_might_sleep_with_subprogs`, `main_might_sleep`, `main_does_not_sleep`.
- BPF helpers/kfunc calls: `bpf_skb_pull_data`, `bpf_copy_from_user`.
- Important structs/types referenced or declared include `__sk_buff`, `pt_regs`.

## Control Flow

- Small subprograms either mutate packet data with `bpf_skb_pull_data`, avoid mutation, may sleep through `bpf_copy_from_user`, or avoid sleepable helpers.
- Entry programs call those subprograms and then use packet or sleepability-sensitive operations so verifier summarization must classify each path correctly.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_skb_pull_data`, `bpf_copy_from_user`.

## Integration Points

- Libbpf discovers this file through its section names: `?tc`, `?uprobe.s`, `license`.

## Risks

- This file may be intentionally unloadable or optional; treating a verifier rejection as a regression without checking the expected selftest outcome would be wrong.
- The main risk is changing small verifier-focused patterns whose exact acceptance or rejection is the purpose of the selftest.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Negative/optional-load signal: the harness is expected to assert a specific verifier message, attach failure, or optional program handling rather than simple success.
