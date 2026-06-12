# Research: sources/linux/samples/bpf/test_lwt_bpf.c

## Purpose
- Collection of lightweight tunnel BPF programs used by the shell harness to validate LWT contexts, packet data access, cb storage, packet rewrite, redirect, and drop behavior.

## Important APIs/Data Structures
- `SEC("nop")`, `SEC("test_ctx")`, `SEC("test_cb")`, and `SEC("test_data")` cover basic LWT return and context access.
- `rewrite()` updates IP/TCP/UDP checksums and source/destination addresses.
- `SEC("test_rewrite")` rewrites traffic between configured sample addresses.
- `__do_push_ll_and_redirect()` prepends an Ethernet header and redirects through `bpf_redirect()`.
- `SEC("fill_garbage")`, `SEC("fill_garbage_and_redirect")`, and `SEC("drop_all")` exercise packet writes and drop semantics.

## Control Flow
- Each section returns an LWT action such as `BPF_OK`, `BPF_DROP`, or redirect helper result.
- Packet-data tests verify data/data_end bounds before touching headers.
- Rewrite paths branch on protocol and adjust the appropriate checksums before writing new addresses.
- Redirect helpers are split into silent and trace-printing variants for harness validation.

## Dependencies
- Depends on LWT BPF attach support, `struct __sk_buff`, route encap BPF integration, and packet UAPI headers.
- Uses `bpf_skb_change_head()`, `bpf_skb_store_bytes()`, checksum helpers, `bpf_redirect()`, and `bpf_trace_printk()`.

## Integration Points
- Driven by `test_lwt_bpf.sh`, which installs these sections on routes in `in`, `out`, and `xmit` LWT hook positions.
- Section names are part of the shell harness contract.

## Risks
- Header assumptions are tuned to the harness topology and are not a complete packet parser.
- Checksum or headroom edits are verifier-sensitive and can break if bounds checks are moved incorrectly.

## Test/Build Signals
- Build signal is successful BPF object compilation with all section names present.
- Runtime signal is the shell harness observing expected traces, pings, drops, redirects, and route-install failures.
