# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/type_cast.c

## Purpose
This file tests BPF type-casting/kfunc behavior for XDP and TC contexts and verifies selected invalid casts are rejected by the verifier.

## Important APIs/data structures
Entry point `test_type_cast()` dispatches `test_xdp()`, `test_tc()`, and `test_negative()`. The file uses generated `type_cast.skel.h`, packet fixture `pkt_v4`, `bpf_prog_test_run_opts()`, and BSS fields such as interface indices, device name, inode, skb lengths, and metadata lengths.

## Control flow
`test_xdp()` opens the skeleton, autoloads only `md_xdp`, loads it, runs it with packet input/output buffers, expects `XDP_PASS`, and validates BSS fields for loopback device metadata. `test_tc()` autoloads only `md_skb`, runs it with packet input, expects retval zero, and validates skb-related lengths. `test_negative()` iterates program names in `negative_tests`, autoloads each one alone, and expects skeleton load failure.

## Dependencies
Dependencies include `network_helpers.h`, generated skeleton support, BPF test-run support for XDP/TC-style programs, and verifier support for the type-cast helpers exercised by the BPF programs.

## Integration points
The file integrates BPF-side metadata extraction with userspace validation of context-derived values. Negative tests integrate with libbpf autoload controls to isolate verifier-rejected programs.

## Risks
Expected loopback metadata values can be environment-sensitive, especially interface name/index assumptions. Negative tests only assert load failure, not a specific verifier message.

## Test/build signals
Pass requires successful XDP and TC program loads/test-runs with exact BSS values, plus load failure for `untrusted_ptr` and `kctx_u64`.
