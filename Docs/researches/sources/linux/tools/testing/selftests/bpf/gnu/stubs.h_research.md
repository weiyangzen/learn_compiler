# Research: sources/linux/tools/testing/selftests/bpf/gnu/stubs.h

## Purpose
Provides a dummy GNU stubs header so system `features.h` can be included during `clang --target=bpf` builds.

## Important APIs/data structures
Contains only a comment and SPDX line; it deliberately declares no APIs.

## Control flow
Header inclusion succeeds and satisfies include-path lookup for `gnu/stubs.h`.

## Dependencies
Depends on the build include path placing this file where BPF-target compilation can find it.

## Integration points
Used indirectly by BPF selftest compilation when libc headers expect GNU stubs that are unavailable for the BPF target.

## Risks
It is a compatibility shim, so code requiring real libc stub declarations would still fail elsewhere. Its emptiness is intentional.

## Test/build signals
BPF-target compilation gets past `features.h` inclusion without a missing `gnu/stubs.h` error.
