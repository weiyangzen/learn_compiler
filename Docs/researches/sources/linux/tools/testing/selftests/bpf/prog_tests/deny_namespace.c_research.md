# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/deny_namespace.c

## Purpose
Tests BPF LSM or namespace-denial behavior for namespace creation operations.

## Important APIs/data structures
Uses the generated deny-namespace skeleton, namespace-related syscalls such as `unshare` or `clone`, and selftest assertion helpers to verify denied operations.

## Control flow
The test loads and attaches the BPF policy program, attempts namespace operations covered by the policy, and validates that protected operations fail while setup/cleanup remains intact.

## Dependencies
Requires the relevant BPF attach type, namespace syscall availability, generated skeleton, and sufficient privileges to attempt namespace operations.

## Integration points
Connects BPF policy enforcement to process namespace management.

## Risks
Container restrictions may deny namespace operations before BPF policy is exercised.

## Test/build signals
Success is expected syscall failure/errno while the skeleton loads and attaches successfully.
