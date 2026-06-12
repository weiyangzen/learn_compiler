# Research: sources/linux/tools/testing/selftests/bpf/progs/core_kern.c

## Purpose
CO-RE selftest program that validates BTF field relocation against kernel or fixture types. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map array1 (BPF_MAP_TYPE_ARRAY)`
- `map array2 (BPF_MAP_TYPE_ARRAY)`
- `program tp_xdp_devmap_xmit_multi (.maps)`
- `program tp_xdp_devmap_xmit_multi (tp_btf/xdp_devmap_xmit)`
- `program fentry_eth_type_trans (fentry/eth_type_trans)`
- `program fexit_eth_type_trans (fexit/eth_type_trans)`
- `program balancer_ingress (tc)`
- `program core_relo_proto (raw_tracepoint/sys_enter)`
- `global int proto_out[3]`
- `helper bpf_core_type_exists`
- `helper bpf_get_prandom_u32`
- `helper bpf_map_lookup_elem`
Type declarations visible in this file include `struct __sk_bUfF`, `struct bpf_testmod_test_read_ctx`.

## Control Flow
- `tp_xdp_devmap_xmit_multi` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `tp_xdp_devmap_xmit_multi` attaches at `tp_btf/xdp_devmap_xmit` and implements the section-specific assertion with direct C logic.
- `fentry_eth_type_trans` attaches at `fentry/eth_type_trans` and implements the section-specific assertion with direct C logic.
- `fexit_eth_type_trans` attaches at `fexit/eth_type_trans` and implements the section-specific assertion with direct C logic.
- `balancer_ingress` attaches at `tc` and reads or mutates context fields; has zero-return paths used for filtering, denial, or success depending on attach type.
- `core_relo_proto` attaches at `raw_tracepoint/sys_enter` and calls `bpf_core_type_exists`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`, `"test_jhash.h"`.
- BPF helper/kfunc calls used in the source include `bpf_core_type_exists`, `bpf_get_prandom_u32`, `bpf_map_lookup_elem`.
- Local preprocessor symbols shape test cases: `ATTR`, `C`, `C30`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `tp_btf/xdp_devmap_xmit`, `fentry/eth_type_trans`, `fexit/eth_type_trans`, `tc`, `raw_tracepoint/sys_enter`.
- Maps provide the user-space synchronization surface: `array1 (BPF_MAP_TYPE_ARRAY)`, `array2 (BPF_MAP_TYPE_ARRAY)`.
- Top-level globals such as `int proto_out[3]` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`, `"test_jhash.h"`.
- Important local macros/constants: `ATTR`, `C`, `C30`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
