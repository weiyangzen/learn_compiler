# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/uprobe_syscall.c

## Purpose
This file provides x86_64-specific regression coverage for optimized uprobes, uretprobe syscall behavior, register preservation/modification, shadow stack interaction, USDT optimized uprobes, attach/detach races, and invalid raw syscall behavior.

## Important APIs/data structures
The public entry point is `test_uprobe_syscall()`, which calls an x86_64 implementation or skips on other architectures. It uses generated `uprobe_syscall.skel.h` and `uprobe_syscall_executed.skel.h`, naked trigger functions, `struct pt_regs`, `bpf_program__attach_uprobe_opts()`, `bpf_program__attach_uprobe_multi()`, `bpf_program__attach_usdt()`, `get_uprobe_offset()`, `arch_prctl` shadow-stack operations, `/proc/self/maps`, and helper file `/sys/kernel/bpf_testmod_uprobe`.

## Control flow
Register tests attach uprobe or uretprobe programs to a local NOP-padded trigger, execute assembly that snapshots registers before and after the trigger, and compare BPF-observed registers to expected before/after values. `test_regs_change()` registers a kernel test-module uprobe that modifies selected registers and verifies the changes. `test_uretprobe_syscall_call()` forks a child that directly invokes the `uretprobe` syscall path and expects SIGILL without BPF program execution. Optimized uprobe tests attach legacy, multi, session, or USDT probes, trigger twice to force optimization, inspect the patched call instruction and `[uprobes-trampoline]` mapping, destroy the link, and verify detach state. Shadow-stack coverage enables shadow stack and reruns the core uprobe cases. The race test starts many threads alternating trigger and attach/detach loops for a configurable duration, then checks the USDT semaphore is inactive. `test_uprobe_error()` calls the raw uprobe syscall with no arguments and expects `ENXIO`.

## Dependencies
This file is compiled substantively only on x86_64. It depends on exact x86 instruction encodings, optimized uprobes, optional shadow-stack support, the BPF test module file, USDT macros, pthreads, fork/wait, libbpf attach APIs, and raw syscall numbers for `uretprobe` and `uprobe` when headers do not define them.

## Integration points
It integrates libbpf attach APIs with low-level architecture behavior: patched call instruction validation, trampoline mappings, register ABI, shadow stack, and kernel test-module register mutation. The race duration can be tuned with `BPF_SELFTESTS_UPROBE_SYSCALL_RACE_MSEC`.

## Risks
The test is highly architecture- and compiler-sensitive; naked functions, NOP placement, CET/shadow-stack behavior, and `nocf_check` attributes must remain intact. Some subtests skip or fail depending on test-module availability and shadow-stack support. The race test is timing-dependent and prints per-thread progress.

## Test/build signals
On non-x86_64, the test skips. On x86_64, pass requires register equality/mutation assertions, expected SIGILL for direct uretprobe syscall misuse, optimized trampoline mapping checks, successful detach checks, inactive race semaphore, raw syscall `ENXIO`, and successful BPF attach/destroy paths.
