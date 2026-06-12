# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockmap_helpers.h

## Purpose
This header adds sockmap-specific checked wrappers and small utilities on top of `socket_helpers.h`. It simplifies BPF map/program operations and thread calls in sockmap tests.

## Important APIs/data structures
Macros `u32(v)` and `u64(v)` create compound-literal keys/values. Checked wrappers cover `bpf_map_delete_elem`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_prog_attach`, `bpf_prog_detach2`, `pthread_create`, and `pthread_join`. `add_to_sockmap()` inserts two socket FDs into keys `0` and `1` with `BPF_NOEXIST`.

## Control flow
Each wrapper executes the underlying API, reports an error with `FAIL_ERRNO()` on negative/nonzero return, and returns the original status. `add_to_sockmap()` updates key `0` first and key `1` second, stopping on the first failure.

## Dependencies
The header depends on `socket_helpers.h`, libbpf/BPF syscall declarations provided by including files, pthread declarations for the thread wrappers, and selftest failure macros.

## Integration points
It is consumed by `sockmap_basic.c`, `sockmap_ktls.c`, and related sockmap tests to reduce repeated error handling around BPF operations.

## Risks
The compound-literal key/value macros are convenient but require the callee to consume pointers immediately. Wrapper macros can evaluate arguments multiple times only where explicitly used, so callers should avoid side-effect-heavy expressions.

## Test/build signals
No standalone runtime exists. Build success in sockmap tests and clean wrapper return values during those tests are the validation signals.
