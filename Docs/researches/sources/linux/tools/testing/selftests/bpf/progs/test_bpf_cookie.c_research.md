# Research: sources/linux/tools/testing/selftests/bpf/progs/test_bpf_cookie.c

## Purpose

This attachment selftest defines probe, tracepoint, perf-event, fentry/fexit, LSM, uprobe, or autoattach programs used to validate libbpf section parsing, attach cookies, sleepable probes, and build-id stack collection.

## Important APIs/Data Structures

- Functions/program labels: `update`, `handle_kprobe`, `handle_kretprobe`, `handle_uprobe`, `handle_uretprobe`, `handle_tp1`, `handle_tp2`, `handle_tp3`, `handle_pe`, `handle_raw_tp`, `handle_tp_btf`, `BPF_PROG`.
- BPF helpers/kfunc calls: `bpf_get_current_pid_tgid`, `bpf_get_attach_cookie`.
- Important structs/types referenced or declared include `pt_regs`, `vm_area_struct`.

## Control Flow

- Each program is reached through its section-declared attachment point and records counters, cookies, copied user data, or stack data for the user-space attachment tests.
- The common `update` routine reads `bpf_get_attach_cookie` and accumulates per-attachment observations so the harness can distinguish many attachment types.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `errno.h`.
- Runtime helper/kfunc dependencies: `bpf_get_current_pid_tgid`, `bpf_get_attach_cookie`.

## Integration Points

- Libbpf discovers this file through its section names: `kprobe`, `kretprobe`, `uprobe`, `uretprobe`, `tp/syscalls/sys_enter_nanosleep`, `perf_event`, `raw_tp/sys_enter`, `tp_btf/sys_enter`, `fentry/bpf_fentry_test1`, `fexit/bpf_fentry_test1`, `fmod_ret/bpf_modify_return_test`, `lsm/file_mprotect`.
- Integrates with attachment tests that create links manually or through autoattach and then trigger kernel/user events.

## Risks

- Section spelling is part of the test contract; changing it can alter autoattach/manual attach behavior.
- Sleepable and non-sleepable probe variants have different helper permissions and must not be merged casually.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
