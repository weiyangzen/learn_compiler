# Research: sources/linux/tools/sched_ext/include/bpf-compat/gnu/stubs.h

## Purpose
This dummy header prevents BPF builds from accidentally depending on host glibc `gnu/stubs.h` variants. It exists solely as an include-path compatibility shim.

## Important APIs/Data Structures
The file intentionally defines no APIs or data structures. Its value is the path and filename: `include/bpf-compat/gnu/stubs.h`, which shadows `/usr/include/gnu/stubs.h` when BPF include paths are ordered correctly.

## Control Flow
There is no control flow. The compiler includes this file and sees only comments.

## Dependencies
It depends on the sched_ext Makefile adding `$(CURDIR)/include/bpf-compat` before system include paths for BPF compilation.

## Integration Points
It integrates with clang BPF builds. When system headers try to include `<gnu/stubs.h>`, this local placeholder avoids glibc selecting `stubs-32.h` on BPF targets where `__x86_64__` is not defined.

## Risks
If real declarations from `gnu/stubs.h` were ever needed during BPF compilation, this shim would hide them. In the intended BPF context, the header content is irrelevant and the risk is low.

## Test/Build Signals
The signal is negative: BPF compilation should no longer fail because 32-bit glibc development headers are absent. There is no standalone test.
