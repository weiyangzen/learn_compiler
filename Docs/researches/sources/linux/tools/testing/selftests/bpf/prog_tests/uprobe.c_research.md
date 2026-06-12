# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/uprobe.c

## Purpose
This file tests libbpf uprobe/uretprobe attachment by symbol name and version, plus x86_64 register modification through uprobes.

## Important APIs/data structures
Entry point `test_uprobe()` runs `test_uprobe_attach()` and x86-only `test_uprobe_regs_change()`. The file uses `test_uprobe.skel.h`, `bpf_program__attach_uprobe_opts()`, `test_uprobe__attach()`, `struct pt_regs`, and helper process `./urandom_read` with `./liburandom_read.so`.

## Control flow
`test_uprobe_attach()` spawns `urandom_read`, records its PID in BSS, first verifies that attaching by ambiguous symbol `urandlib_api` fails, then attaches with versioned `urandlib_api@LIBURANDOM_READ_1.0.0`, auto-attaches additional probes from the skeleton, triggers the child by closing the pipe, and checks BSS results for versioned and same-offset symbols. On x86_64, `regs_common()` attaches to a local naked trigger and verifies BPF-side register writes are reflected after the call. `regs_ip()` attaches to one local function and changes instruction pointer/return flow to another, expecting the alternate return value.

## Dependencies
Dependencies include generated skeleton support, libbpf uprobe APIs, the `urandom_read` helper and shared library, symbol versioning in the shared object, and x86_64 assembly/register layout for register-change subtests.

## Integration points
The file integrates userspace process execution, shared-library symbol resolution, skeleton autoattach sections, and BPF register mutation behavior.

## Risks
Helper binary/library availability and symbol versions are required. Register-change tests are x86_64-only and depend on naked assembly remaining stable under compiler options. The ambiguous symbol failure is part of the expected libbpf contract.

## Test/build signals
Pass requires expected ambiguous-symbol attach failure, versioned attach success, child exit success, BSS result counters matching expected values, and x86 register/IP mutation assertions when compiled for x86_64.
