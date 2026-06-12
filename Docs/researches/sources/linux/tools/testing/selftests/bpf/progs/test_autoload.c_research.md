# Research: sources/linux/tools/testing/selftests/bpf/progs/test_autoload.c

## Purpose

This attachment selftest defines probe, tracepoint, perf-event, fentry/fexit, LSM, uprobe, or autoattach programs used to validate libbpf section parsing, attach cookies, sleepable probes, and build-id stack collection.

## Important APIs/Data Structures

- Functions/program labels: `prog1`, `prog2`, `prog3`.
- Important structs/types referenced or declared include `fake_kernel_struct`.

## Control Flow

- Each program is reached through its section-declared attachment point and records counters, cookies, copied user data, or stack data for the user-space attachment tests.
- Autoload behavior is part of the flow: one section is expected to remain unloaded unless explicitly requested because its target does not exist.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`.

## Integration Points

- Libbpf discovers this file through its section names: `raw_tp/sys_enter`, `raw_tp/sys_exit`, `fentry/unexisting-kprobe-will-fail-if-loaded`, `license`.
- Integrates with attachment tests that create links manually or through autoattach and then trigger kernel/user events.

## Risks

- Section spelling is part of the test contract; changing it can alter autoattach/manual attach behavior.
- Sleepable and non-sleepable probe variants have different helper permissions and must not be merged casually.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
