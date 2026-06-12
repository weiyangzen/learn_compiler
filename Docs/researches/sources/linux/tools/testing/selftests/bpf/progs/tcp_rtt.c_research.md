# Research: sources/linux/tools/testing/selftests/bpf/progs/tcp_rtt.c

## Purpose

This sockops program tracks TCP RTT state in socket-local storage and exercises `bpf_tcp_sock`, sockops callback flags, and per-socket BPF storage integration.

## Important APIs/Data Structures

- Functions/program labels: `_sockops`.
- BPF helpers/kfunc calls: `bpf_sk_storage_get`, `bpf_sock_ops_cb_flags_set`, `bpf_tcp_sock`.
- Map definitions: `socket_storage_map (BPF_MAP_TYPE_SK_STORAGE)`.
- Important structs/types referenced or declared include `tcp_rtt_storage`, `bpf_sock_ops`, `bpf_tcp_sock`, `bpf_sock`.

## Control Flow

- Control flow follows the `SEC()` entry points listed above; each entry performs a small verifier- or helper-focused operation and returns a selftest-visible result.

## Dependencies

- Direct includes: `linux/bpf.h`, `bpf/bpf_helpers.h`.
- Runtime helper/kfunc dependencies: `bpf_sk_storage_get`, `bpf_sock_ops_cb_flags_set`, `bpf_tcp_sock`.
- Depends on networking context types and packet/socket helper availability for the declared program type.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `sockops`.
- User-space tests can configure or inspect map state through `socket_storage_map (BPF_MAP_TYPE_SK_STORAGE)`.

## Risks

- Packet pointer invalidation after helpers such as pull/adjust operations requires revalidation before later packet access.
- Socket/conntrack references must be released on every path that acquires them.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: packet verdicts, socket/storage map state, helper return codes, and reference cleanup determine test success.
