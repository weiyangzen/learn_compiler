# Research: sources/linux/tools/testing/selftests/bpf/progs/tcp_ca_write_sk_pacing.c

## Purpose

This file is a TCP congestion-control `struct_ops` selftest. It registers BPF callbacks for `tcp_congestion_ops` fields and validates accepted, rejected, or updateable congestion-control operation layouts.

## Important APIs/Data Structures

- Functions/program labels: `tcp_left_out`, `tcp_packets_in_flight`, `BPF_PROG`.
- Important structs/types referenced or declared include `tcp_sock`, `sock`, `rate_sample`, `tcp_congestion_ops`.
- Compile-time configuration/macros visible in the file include `USEC_PER_SEC=1000000UL`.

## Control Flow

- Struct_ops callbacks are registered as fields of a `tcp_congestion_ops` instance; the TCP stack or selftest loader invokes them through the congestion-control ABI.
- Callbacks derive in-flight packet state and write socket pacing-related fields, checking which `struct sock`/`tcp_sock` fields are verifier-writable.

## Dependencies

- Direct includes: `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.
- Depends on BTF type information for the operation structure and on kernel/libbpf struct_ops loading support.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `struct_ops`, `.struct_ops`.

## Risks

- `tcp_congestion_ops` ABI and writable socket-field rules are kernel-version sensitive.
- Incomplete or unsupported operations are expected to fail, while accepted callbacks must keep verifier-visible socket access within the allowed fields.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
