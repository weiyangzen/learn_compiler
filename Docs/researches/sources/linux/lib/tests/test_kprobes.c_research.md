# Research: sources/linux/lib/tests/test_kprobes.c

## Purpose
This file is a KUnit sanity suite for kprobe and kretprobe behavior, including single and multiple probe registration, missed recursive probes, return probes, and optional stacktrace correctness from kretprobe handlers.

## Important APIs/Data Structures
The suite uses `struct kprobe`, `struct kretprobe`, `register_kprobe()`, `register_kprobes()`, `unregister_kprobe()`, `unregister_kprobes()`, `register_kretprobe()`, `register_kretprobes()`, `regs_return_value()`, and stacktrace helpers. `KP_CLEAR()` resets probe address/flags before each test init.

## Control Flow
`kprobes_test_init()` clears probe state, assigns indirect function pointers, and seeds `rand1`. Basic kprobe tests register probes on `kprobe_target` and `kprobe_target2`, call the targets, and verify pre/post handlers update expected values. The missed test probes the recursed target and expects `nmissed` to record recursive hit suppression. Under `CONFIG_KRETPROBES`, entry and return handlers validate return values. Under `CONFIG_ARCH_CORRECT_STACKTRACE_ON_KRETPROBE`, stacktrace tests record expected return addresses and assert saved traces include corrected target return addresses.

## Dependencies
The file depends on KUnit, kprobes/kretprobes, random helpers, stacktrace support, and conditional configs `CONFIG_KRETPROBES` and `CONFIG_ARCH_CORRECT_STACKTRACE_ON_KRETPROBE`.

## Integration Points
It registers suite `kprobes_test` with an `.init` callback. It integrates with architecture kprobe backends, unwinder behavior, and KUnit failure reporting from probe handlers through `current_test`.

## Risks
Probe tests are sensitive to compiler inlining, architecture probe support, unwinder accuracy, module versus built-in differences, and global handler state. Incorrect cleanup can leave live probes installed.

## Test/Build Signals
Passing KUnit results indicate probe registration, recursive-miss accounting, return probe handling, and optional stacktrace correction work for the current architecture/configuration.
