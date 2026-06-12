# Research: sources/linux/net/bpf/Makefile

## Purpose
This Makefile controls which net/BPF support objects are linked into the kernel. It wires generic BPF program test-run support and, when BPF JIT is available, the dummy struct-ops test target.

## Important APIs and Data Structures
The important build variables are `obj-$(CONFIG_BPF_SYSCALL)` and the `ifeq ($(CONFIG_BPF_JIT),y)` guard. `test_run.o` is selected whenever the BPF syscall is enabled. `bpf_dummy_struct_ops.o` is selected only when both `CONFIG_BPF_SYSCALL` and `CONFIG_BPF_JIT=y` apply.

## Control Flow
Kbuild evaluates `CONFIG_BPF_SYSCALL` first. If enabled, `test_run.o` is assigned to the object list. The nested `CONFIG_BPF_JIT` condition appends `bpf_dummy_struct_ops.o`, preventing struct-ops trampoline test code from being built for non-JIT kernels.

## Dependencies
The Makefile depends on top-level kernel Kbuild configuration symbols. `test_run.o` depends on core BPF, networking, XDP, skb, tracing, and netfilter APIs in C code. `bpf_dummy_struct_ops.o` depends on BPF JIT/trampoline/struct-ops support being available.

## Integration Points
This file integrates `net/bpf` sources into the kernel build. It is reached from parent networking Makefiles and determines whether BPF test execution entry points and dummy struct-ops registration exist in the built kernel.

## Risks
The JIT guard is important: building dummy struct-ops without JIT/trampoline support would create unresolved or nonfunctional test-run paths. Conversely, forgetting to include `test_run.o` under `CONFIG_BPF_SYSCALL` would break `BPF_PROG_TEST_RUN` support across many BPF program types.

## Test and Build Signals
Build matrix signals are `CONFIG_BPF_SYSCALL=n`, `CONFIG_BPF_SYSCALL=y` with `CONFIG_BPF_JIT=n`, and both enabled. BPF selftests that use `BPF_PROG_TEST_RUN` and struct-ops dummy programs validate that the selected objects are present.
