# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/uprobe_autoattach.c

## Purpose
This file validates skeleton auto-attachment for uprobes and uretprobes on both local executable symbols and shared-library functions.

## Important APIs/data structures
The entry point is `test_uprobe_autoattach()`. It uses generated `test_uprobe_autoattach.skel.h`, the local `autoattach_trigger_func()`, standard `fopen()` on `/dev/null` to trigger libc probes, and multiple BSS fields recording parameters, return values, run order, and captured arguments.

## Control flow
The test opens/loads and auto-attaches the skeleton, sets `test_pid`, calls the local trigger function with eight arguments, resets `test_pid`, opens `/dev/null`, and validates BSS fields for by-name uprobe/uretprobe execution, return values, shared-library argument capture, and architecture-dependent function register argument counts.

## Dependencies
Dependencies include skeleton autoattach metadata, local executable symbol visibility, libc/shared-library symbol attach support, and `FUNC_REG_ARG_CNT` definitions from the selftest build environment.

## Integration points
The file connects generated skeleton section names to libbpf autoattach behavior. It uses ordinary C function calls and libc I/O as probe triggers.

## Risks
Argument count assertions are architecture dependent. Shared-library probe behavior depends on symbol resolution and the implementation path of `fopen()`. `devnull` is closed only on the normal path after assertions, so early assertion failure can leave a process-local FILE until exit.

## Test/build signals
Pass requires skeleton attach success, correct local trigger return capture, correct shared-library parameter/return capture, expected run counters, and argument array values for all register arguments supported by the architecture.
