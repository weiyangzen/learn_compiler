# Research: sources/linux/tools/testing/selftests/bpf/progs/test_btf_skc_cls_ingress.c

## Purpose

This BTF selftest validates BTF map metadata or BTF.ext line/function information by loading maps and programs with intentionally specific key/value, map-in-map, or declaration-tag layouts.

## Important APIs/Data Structures

- Functions/program labels: `test_syncookie_helper`, `handle_ip_tcp`, `cls_ingress`.
- BPF helpers/kfunc calls: `bpf_tcp_gen_syncookie`, `bpf_tcp_check_syncookie`, `bpf_ntohl`, `bpf_htons`, `bpf_skc_lookup_tcp`, `bpf_skc_to_tcp_request_sock`, `bpf_sk_assign`, `bpf_sk_release`, `bpf_skc_to_tcp_sock`.
- Important structs/types referenced or declared include `sockaddr_in6`, `sockaddr_in`, `tcphdr`, `tcp_sock`, `__sk_buff`, `ethhdr`, `bpf_sock_tuple`, `bpf_sock`, `ipv6hdr`, `iphdr`, `request_sock`.
- Compile-time configuration/macros visible in the file include `ENOENT=2`, `LOG`.

## Control Flow

- The tracepoint/dummy program performs simple map lookups or updates so the loader has to preserve and validate the file's BTF-declared key/value, map-in-map, or declaration-tag metadata.

## Dependencies

- Direct includes: `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`.
- Runtime helper/kfunc dependencies: `bpf_tcp_gen_syncookie`, `bpf_tcp_check_syncookie`, `bpf_ntohl`, `bpf_htons`, `bpf_skc_lookup_tcp`, `bpf_skc_to_tcp_request_sock`, `bpf_sk_assign`, `bpf_sk_release`, `bpf_skc_to_tcp_sock`.
- Depends on BTF/CO-RE relocation metadata emitted by clang and consumed by libbpf during selftest loading.

## Integration Points

- Libbpf discovers this file through its section names: `tc`, `license`.

## Risks

- Results depend on BTF layout and CO-RE relocation semantics; local structure-name flavors and field existence checks must match harness expectations.
- Optimizing away output globals or changing section names can make user-space comparisons fail even if the C code compiles.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: output globals or map values are compared against expected BTF/CO-RE relocation results.
