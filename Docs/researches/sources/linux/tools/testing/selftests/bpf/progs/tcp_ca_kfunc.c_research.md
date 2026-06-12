# Research: sources/linux/tools/testing/selftests/bpf/progs/tcp_ca_kfunc.c

## Purpose

This file is a TCP congestion-control `struct_ops` selftest. It registers BPF callbacks for `tcp_congestion_ops` fields and validates accepted, rejected, or updateable congestion-control operation layouts.

## Important APIs/Data Structures

- Functions/program labels: `BPF_PROG`.
- External kfunc symbols: `bbr_init`, `bbr_main`, `bbr_sndbuf_expand`, `bbr_undo_cwnd`, `bbr_cwnd_event_tx_start`, `bbr_ssthresh`, `bbr_min_tso_segs`, `bbr_set_state`, `dctcp_init`, `dctcp_update_alpha`, `dctcp_cwnd_event`, `dctcp_cwnd_event_tx_start`, `dctcp_ssthresh`, `dctcp_cwnd_undo`, `dctcp_state`, `cubictcp_init`, `cubictcp_recalc_ssthresh`, `cubictcp_cong_avoid` and others.
- Important structs/types referenced or declared include `sock`, `rate_sample`, `ack_sample`, `tcp_congestion_ops`.

## Control Flow

- Struct_ops callbacks are registered as fields of a `tcp_congestion_ops` instance; the TCP stack or selftest loader invokes them through the congestion-control ABI.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_tracing.h`.
- Depends on BTF type information for the operation structure and on kernel/libbpf struct_ops loading support.

## Integration Points

- Libbpf discovers this file through its section names: `struct_ops`, `.struct_ops`, `license`.

## Risks

- `tcp_congestion_ops` ABI and writable socket-field rules are kernel-version sensitive.
- Incomplete or unsupported operations are expected to fail, while accepted callbacks must keep verifier-visible socket access within the allowed fields.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
