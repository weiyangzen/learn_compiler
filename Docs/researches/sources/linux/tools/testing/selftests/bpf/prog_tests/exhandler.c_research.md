# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/exhandler.c

## Purpose
Tests BPF exception-handler or fault-handler behavior through the `exhandler_kern` skeleton.

## Important APIs/data structures
Uses `exhandler_kern` skeleton and selftest assertions around BPF-side counters or return values.

## Control flow
The test opens/loads and attaches the skeleton, triggers the relevant kernel path, and verifies the BPF program handled the exceptional access/path as expected.

## Dependencies
Requires generated skeleton and kernel support for the tested exception-handler mechanism.

## Integration points
Provides the userspace trigger and assertion layer for BPF exception-handler kernel code.

## Risks
Behavior can be highly kernel-version dependent because exception handling internals change.

## Test/build signals
Success is skeleton load/attach plus expected BPF-side status without verifier rejection.
