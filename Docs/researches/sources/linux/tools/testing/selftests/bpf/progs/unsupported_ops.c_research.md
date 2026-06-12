# Research: sources/linux/tools/testing/selftests/bpf/progs/unsupported_ops.c

## Purpose
This negative struct-ops test ensures attaching to an unsupported member of `struct bpf_testmod_ops` is rejected with a specific verifier or attach message.

## Important APIs and Data Structures
The program section `struct_ops/unsupported_ops` defines `unsupported_ops`, and the `.struct_ops.link` object binds it into a `bpf_testmod_ops` instance. The expected annotation is `__failure` with message `attach to unsupported member unsupported_ops of struct bpf_testmod_ops`.

## Control Flow
The BPF callback body returns zero, but it should never be used successfully. The relevant control path is load/attach rejection when libbpf tries to create the struct-ops link.

## Dependencies
The source depends on `vmlinux.h`, tracing macros, `bpf_misc.h`, and `../test_kmods/bpf_testmod.h`.

## Integration Points
It integrates with the struct-ops verifier runner and the BPF test module's operation table definitions.

## Risks
If test module operation names change, the expected failure text may become stale. A kernel change that supports the member would require turning this into a positive test.

## Test/Build Signals
Compilation should succeed; the intended signal is verifier/attach failure with the annotated message.
