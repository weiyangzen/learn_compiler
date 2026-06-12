# Research: sources/linux/arch/s390/kernel/asm-offsets.c

## Purpose
This generator emits structure offsets and size constants needed by s390 assembly code.

## Important APIs/data structures
The sole entry point is `main()`, but the real interface is the stream of `OFFSET()` and `DEFINE()` records it emits for `task_struct`, `thread_struct`, `pt_regs`, stack frames, lowcore save areas, SIE structures, kexec checksum regions, parameter areas, ftrace register wrappers, and `pcpu`.

## Control flow
At build time, `main()` runs as a host-side generator, enumerates the relevant C structure fields, and prints raw assembly definitions through the `linux/kbuild.h` macros. The build then post-processes that output into headers consumed by assembly sources.

## Dependencies
It depends on the current C definitions in `<linux/sched.h>`, `<linux/purgatory.h>`, `<linux/pgtable.h>`, `<linux/ftrace_regs.h>`, and several s390 headers including `kvm_host_types.h`, `stacktrace.h`, and `ptrace.h`.

## Integration points
This file is the bridge between C layouts and hand-written assembly in entry, trap, lowcore, kexec, unwind, and virtualization code. Any assembly that touches `pt_regs`, lowcore, or task state relies on these generated offsets.

## Risks
Offset generation bugs are high impact because assembly has no type checking. A stale or missing generated offset can silently misaddress registers, stacks, or lowcore fields. The file’s scope across boot, trap, kexec, and tracing paths makes it especially sensitive.

## Test/build signals
This file is directly part of the build pipeline. Successful generation and use of the resulting offsets are the main signals. Runtime validation is broad: boot, exceptions, kexec, tracing, and virtualization all fail quickly if the generated offsets are wrong.
