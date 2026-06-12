# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lookup_key.c

## Purpose
Tests key-management kfuncs used from BPF, including user/system key lookup and key release behavior. It validates success and failure paths for key lookup flags and key identifiers.

## Important APIs/data structures
Uses `test_lookup_key.skel.h`, `bpf_lookup_user_key`, `bpf_key_put`, and `bpf_lookup_system_key` indirectly through the BPF object. The host sets BSS fields `monitored_pid`, `key_serial`, `flags`, and `key_id`. It defines `KEY_LOOKUP_CREATE` and `KEY_LOOKUP_PARTIAL` locally.

## Control flow
A libbpf print callback detects missing kfunc externs and marks the test skippable. If loading succeeds, the skeleton attaches and the host changes BSS inputs before calling `bpf_prog_get_next_id()` to trigger the BPF program. It checks failure without a thread keyring, success with create flags, success with create plus partial flags, failure for invalid flags, success for key ID `1`, and failure for `UINT32_MAX`.

## Dependencies
Requires kernel support for key lookup kfuncs, keyring infrastructure, and the generated skeleton.

## Integration points
The test uses a BPF program attached to a syscall-like path and controls behavior through BSS. It connects BPF kfunc validation with Linux keyring semantics.

## Risks
Skip detection depends on exact libbpf extern-not-found callback format. Results can vary if keyring behavior or available system keys differ unexpectedly.

## Test/build signals
Pass or skip are valid outcomes: skip when kfuncs are unsupported, otherwise expected success/failure return patterns from `bpf_prog_get_next_id()` under each BSS configuration.
