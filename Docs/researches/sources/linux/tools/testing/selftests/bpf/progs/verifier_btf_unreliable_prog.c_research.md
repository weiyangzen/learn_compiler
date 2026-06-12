# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_btf_unreliable_prog.c

## Purpose
This program tests verifier handling of unreliable or incomplete BTF context information for a kprobe. It ensures such a program can still be accepted under the intended conditions.

## Important APIs and Data Structures
The kprobe entry point `btf_unreliable_kprobe(struct whatever *ctx)` uses a deliberately loose context type. It is annotated `__success __log_level(2)`.

## Control Flow
The program body is minimal; the key behavior is verifier interpretation of the context type during load.

## Dependencies
The source depends on `vmlinux.h`, BPF tracing and CO-RE headers, and verifier support for kprobe contexts with unreliable BTF.

## Integration Points
The verifier runner loads the kprobe program and checks success with logging enabled.

## Risks
Changes in how the verifier labels kprobe BTF reliability can change whether this test is meaningful or accepted.

## Test/Build Signals
The program should compile and verify successfully.
