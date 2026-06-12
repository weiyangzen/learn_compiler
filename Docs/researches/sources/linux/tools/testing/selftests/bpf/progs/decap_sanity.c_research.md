# Research: sources/linux/tools/testing/selftests/bpf/progs/decap_sanity.c

## Purpose
Packet-processing selftest for skb/XDP helper behavior and checksum or decapsulation edge cases. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program decap_sanity (tc)`
- `global bool init_csum_partial = false`
- `global bool final_csum_none = false`
- `global bool broken_csum_start = false`
- `kfunc/ksym bpf_cast_to_kern_ctx`
- `helper bpf_cast_to_kern_ctx`
- `helper bpf_skb_adjust_room`
- `helper bpf_skb_load_bytes`

## Control Flow
- `decap_sanity` attaches at `tc` and records status in global `err`; calls `bpf_cast_to_kern_ctx`, `bpf_skb_adjust_room`, `bpf_skb_load_bytes`.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `"bpf_tracing_net.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- BPF helper/kfunc calls used in the source include `bpf_cast_to_kern_ctx`, `bpf_skb_adjust_room`, `bpf_skb_load_bytes`, `bpf_cast_to_kern_ctx`.
- Local preprocessor symbols shape test cases: `UDP_TEST_PORT`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `tc`.
- Top-level globals such as `bool init_csum_partial`, `bool final_csum_none`, `bool broken_csum_start` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `"bpf_tracing_net.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- Important local macros/constants: `UDP_TEST_PORT`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
