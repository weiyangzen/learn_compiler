# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sk_storage_omem_uncharge.c

## Purpose
This test checks that BPF socket local storage memory accounting is uncharged after a socket closes, even after updating the same socket storage entry. It specifically verifies the BPF program observes the target socket cookie and that outstanding socket memory accounting reaches zero after close.

## Important APIs/data structures
The test uses the `sk_storage_omem_uncharge` skeleton, its `sk_storage` map, and BSS fields `cookie`, `cookie_found`, and `omem`. User space obtains a socket cookie through `getsockopt(SO_COOKIE)` and updates socket storage via `bpf_map_update_elem()` with the socket FD as key.

## Control flow
`test_sk_storage_omem_uncharge()` opens and loads the skeleton, creates an unbound IPv6 stream socket, stores its cookie in skeleton BSS, and writes two values to the socket storage map for the same socket. It then attaches the skeleton programs, closes the socket to trigger cleanup/accounting behavior, and asserts that the BPF side found the cookie twice and that `omem` is zero.

## Dependencies
The test depends on libbpf skeleton generation, `BPF_MAP_TYPE_SK_STORAGE` behavior, `SO_COOKIE`, and basic IPv6 socket creation. It deliberately avoids binding, so it does not require a custom network namespace.

## Integration points
It integrates socket-storage map update semantics with lifecycle hooks in the BPF program. The user-space harness coordinates the cookie value through skeleton BSS, while the BPF side tracks callback observations and memory accounting.

## Risks
Failures may indicate regressions in socket storage update replacement, close-time cleanup, memory charging/uncharging, or skeleton attachment behavior. Because the socket is not bound, environmental risk is low, but kernel support for socket storage and `SO_COOKIE` remains required.

## Test/build signals
Passing signals are successful skeleton load and attach, two successful map updates, `cookie_found == 2`, and `omem == 0` after closing the socket. Build requires `sk_storage_omem_uncharge.skel.h` to be generated from the companion BPF program.
