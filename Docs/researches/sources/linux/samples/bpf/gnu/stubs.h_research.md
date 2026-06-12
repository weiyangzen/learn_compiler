# Research: sources/linux/samples/bpf/gnu/stubs.h

## Purpose
Provides an empty compatibility header so glibc `features.h` include paths do not fail when compiling BPF samples with `clang --target=bpf`.

## Important APIs/Data Structures
No APIs or data structures are defined.

## Control Flow
No control flow; the file exists only to satisfy an include.

## Dependencies
Depends on compiler include resolution looking in the sample directory or generated include path before failing on `gnu/stubs.h`.

## Integration Points
Used indirectly by BPF sample compilation when system headers are processed under a BPF target.

## Risks
It is intentionally incomplete; code that actually needs glibc stubs semantics would not be supported. Its safe use is limited to BPF compile contexts where userspace libc functionality is not emitted.

## Test/Build Signals
The signal is absence of `gnu/stubs.h` missing-header errors in BPF clang builds.
