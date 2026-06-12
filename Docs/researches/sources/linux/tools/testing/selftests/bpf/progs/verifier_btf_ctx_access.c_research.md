# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_btf_ctx_access.c

## Purpose
This verifier test validates BTF-based tracing context access sizes. It confirms pointer-sized argument reads are accepted and undersized reads from pointer arguments are rejected.

## Important APIs and Data Structures
Programs attach to fentry targets `bpf_modify_return_test`, `bpf_fentry_test9`, and `bpf_fentry_test10`. Annotations expect success for valid access and failure messages such as `size 4 must be 8`, `size 2 must be 8`, and `size 1 must be 8`.

## Control Flow
Naked programs read fields from the tracing context at specific sizes. Valid programs read pointer arguments as 8 bytes; invalid programs attempt 4-, 2-, or 1-byte accesses.

## Dependencies
The source depends on BTF-enabled fentry context modeling and `bpf_misc.h` verifier annotations.

## Integration Points
The verifier runner loads each fentry section and checks BTF context access validation.

## Risks
The expected sizes assume 64-bit pointer width. Architecture or BTF context changes can affect outcomes.

## Test/Build Signals
Expected signals are verifier success for valid pointer-sized reads and rejection for undersized pointer reads.
