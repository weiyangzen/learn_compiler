# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/attach_probe.c

## Purpose

`attach_probe.c` is a comprehensive probe attachment selftest. It validates manual and automatic kprobe/kretprobe/uprobe/uretprobe attachment modes, symbol resolution by name and address, duplicate module/vmlinux symbols, long event names, sleepable probe restrictions, reference counters, and freplace restrictions for probe contexts.

## Important APIs and Data Structures

The file uses generated skeletons including `test_attach_probe`, `test_attach_probe_manual`, `test_attach_probe_sleepable`, and `kprobe_write_ctx`. Important APIs are `bpf_program__attach_kprobe_opts()`, `bpf_program__attach_uprobe_opts()`, `bpf_program__attach()`, `bpf_program__attach_freplace()`, `bpf_prog_test_run_opts()`, `get_uprobe_offset()`, `get_rel_offset()`, `load_kallsyms()`, and `ksym_get_addr()`. Local `trigger_func*()` functions provide uprobe targets.

## Control flow

`test_attach_probe()` opens and loads the main skeleton, then runs many named subtests. Manual attach tests create links for kprobe, kretprobe, uprobe, uretprobe, and by-name uprobe variants, trigger functions, and assert BSS result fields. Address tests attach to kernel symbol addresses. Auto tests call `bpf_program__attach()` and verify autoattach behavior. Other subtests cover library uprobes, sleepable uprobes, ref-counter offsets, long names, duplicate symbols, and x86-only write-context/freplace cases.

## Dependencies

The file depends on libbpf probe attach APIs, kallsyms availability, `/proc/self/exe`, libc symbols such as `fopen`/`fclose`, optional `bpf_testmod` support for module symbols, x86_64-specific probe context tests, and the BPF selftest harness.

## Integration points

This is a central libbpf/kernel integration test for probe attachment. It exercises both high-level libbpf autoattach and lower-level option structs across legacy, perf, and link attach modes.

## Risks

Probe attachment behavior varies with kernel support, architecture, symbol visibility, module loading, and permissions. Some tests intentionally expect failure, such as legacy kprobe by address rejection and sleepable kprobe attachment. Ref-counter cleanup is checked at the end to catch leaked uprobe references.

## Test and Build Signals

Passing signals include successful skeleton loads, valid probe links, expected BSS counters after triggers, correct `-EOPNOTSUPP`/`-EINVAL` failures for unsupported paths, and `uprobe_ref_ctr` returning to zero after cleanup.
