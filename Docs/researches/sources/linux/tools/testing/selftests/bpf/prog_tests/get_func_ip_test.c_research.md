# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/get_func_ip_test.c

## Purpose
Tests `bpf_get_func_ip()` for function entry, body kprobe/uprobe offsets, and fsession entry/exit contexts.

## Important APIs/Data Structures
Uses `get_func_ip_test`, `get_func_ip_uprobe_test`, and `get_func_ip_fsession_test` skeletons; a local `uprobe_trigger()` function; x86-only assembly `uprobe_trigger_body`; `bpf_program__attach_kprobe_opts()`; BSS expected IP fields; and test-run options.

## Control Flow
Entry testing loads and attaches the main skeleton, records the uprobe trigger address, runs trigger programs, calls the uprobe function, and validates result flags. On x86_64, body tests enable an otherwise disabled kprobe program at an architecture-adjusted offset and attach a body uprobe. The fsession test runs one program and checks entry and exit results.

## Dependencies
Requires BPF trampoline/kprobe/uprobe support, generated skeletons, and x86_64 for body-offset coverage. IBT affects the kprobe offset.

## Integration Points
Bridges function IP helper semantics across fentry/fexit, kprobe body probes, uprobes, and fsession attach modes.

## Risks
Body offset assertions are architecture-specific and adjusted for x86 IBT. Compiler behavior around noinline and inline assembly matters for stable uprobe targets.

## Test/Build Signals
Expected signals include successful skeleton loads, correct attaches, zero test-run returns, successful local trigger calls, and all relevant BSS result flags set to one.
