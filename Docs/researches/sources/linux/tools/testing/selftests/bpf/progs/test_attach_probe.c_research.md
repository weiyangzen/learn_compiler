# Research: sources/linux/tools/testing/selftests/bpf/progs/test_attach_probe.c

## Purpose

This attachment selftest defines probe, tracepoint, perf-event, fentry/fexit, LSM, uprobe, or autoattach programs used to validate libbpf section parsing, attach cookies, sleepable probes, and build-id stack collection.

## Important APIs/Data Structures

- Functions/program labels: `BPF_KSYSCALL`, `BPF_KRETPROBE`, `handle_uprobe_ref_ctr`, `handle_uretprobe_ref_ctr`, `handle_uprobe_byname`, `handle_uretprobe_byname`, `BPF_UPROBE`, `BPF_URETPROBE`, `verify_sleepable_user_copy`, `verify_sleepable_user_copy_str`, `handle_uprobe_byname3_sleepable`, `handle_uprobe_byname3`, `handle_uretprobe_byname3_sleepable`, `handle_uretprobe_byname3`.
- BPF helpers/kfunc calls: `bpf_copy_from_user_str`, `bpf_probe_read_user`, `bpf_copy_from_user`, `bpf_strncmp`.
- Important structs/types referenced or declared include `__kernel_timespec`, `pt_regs`.

## Control Flow

- Each program is reached through its section-declared attachment point and records counters, cookies, copied user data, or stack data for the user-space attachment tests.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`, `errno.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_copy_from_user_str`, `bpf_probe_read_user`, `bpf_copy_from_user`, `bpf_strncmp`.

## Integration Points

- Libbpf discovers this file through its section names: `ksyscall/nanosleep`, `kretsyscall/nanosleep`, `uprobe`, `uretprobe`, `uretprobe//proc/self/exe:trigger_func2`, `uprobe.s//proc/self/exe:trigger_func3`, `uprobe//proc/self/exe:trigger_func3`, `uretprobe.s//proc/self/exe:trigger_func3`, `uretprobe//proc/self/exe:trigger_func3`, `license`.
- Integrates with attachment tests that create links manually or through autoattach and then trigger kernel/user events.

## Risks

- Section spelling is part of the test contract; changing it can alter autoattach/manual attach behavior.
- Sleepable and non-sleepable probe variants have different helper permissions and must not be merged casually.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
