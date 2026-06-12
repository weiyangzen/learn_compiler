# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_bits_iter.c

## Purpose
This verifier test covers the `bpf_iter_bits` iterator API. It checks required initialization/destruction, null handling, copying, memory allocation constraints, bit indexing, and word-count limits.

## Important APIs and Data Structures
The file uses `bpf_iter_bits_new`, `bpf_iter_bits_next`, `bpf_iter_bits_destroy`, and `bpf_for_each`. Programs are annotated for failures such as unreleased references and passing uninitialized iterators, plus successes for valid word-count and bit-index cases.

## Control Flow
Iterator programs create or intentionally misuse bits iterators, call `next`, and optionally destroy them. Some syscall tests pass invalid sizes or word arrays to validate verifier and runtime constraints.

## Dependencies
The source depends on iterator kfunc support, task/cgroup iterator contexts, and verifier reference tracking.

## Integration Points
The verifier runner checks embedded annotations, while iterator section names integrate with cgroup iterator attachment contexts.

## Risks
Reference-lifetime diagnostics are exact. Changes to iterator API argument validation can alter expected failure messages.

## Test/Build Signals
Expected signals include rejection for missing destroy or uninitialized iterator use and success for valid copy/index/word-count programs.
