# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_meta.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_meta.c` demonstrates XDP-to-TC metadata transfer through bpf_xdp_adjust_meta and skb metadata dynptr helpers. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `ing_cls` (`tc`), `ing_cls_dynptr_read` (`tc`), `ing_cls_dynptr_write` (`tc`), `ing_cls_dynptr_slice` (`tc`), `ing_cls_dynptr_slice_rdwr` (`tc`), `ing_cls_dynptr_offset_rd` (`tc`), `ing_cls_dynptr_offset_wr` (`tc`), `ing_cls_dynptr_offset_oob` (`tc`), `ing_xdp_zalloc_meta` (`xdp`), `ing_xdp` (`xdp`), plus 10 more.
- helpers/subprograms `check_smac`, `check_metadata`, `check_skb_metadata`.
- globals `test_pass`, `smac_want`, `meta_want`, `_license`.
- macros/constants `META_SIZE`, `ctx_ptr`, `check_metadata`, `check_skb_metadata`.

## Control Flow
The executable BPF entry points are `ing_cls` in `tc`, `ing_cls_dynptr_read` in `tc`, `ing_cls_dynptr_write` in `tc`, `ing_cls_dynptr_slice` in `tc`, `ing_cls_dynptr_slice_rdwr` in `tc`, `ing_cls_dynptr_offset_rd` in `tc`, `ing_cls_dynptr_offset_wr` in `tc`, `ing_cls_dynptr_offset_oob` in `tc`, `ing_xdp_zalloc_meta` in `xdp`, `ing_xdp` in `xdp`, plus 10 more section entries. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_endian.h`, `bpf/bpf_helpers.h`, `errno.h`; local selftest headers `vmlinux.h`, `bpf_kfuncs.h`, `bpf_tracing_net.h`; BPF helpers or kfunc-style calls `bpf_dynptr_adjust`, `bpf_dynptr_from_skb`, `bpf_dynptr_from_skb_meta`, `bpf_dynptr_is_rdonly`, `bpf_dynptr_read`, `bpf_dynptr_size`, `bpf_dynptr_slice`, `bpf_dynptr_slice_rdwr`, `bpf_dynptr_write`, `bpf_htons`, `bpf_skb_adjust_room`, `bpf_skb_change_head`, `bpf_skb_change_proto`, `bpf_skb_change_tail`, `bpf_skb_load_bytes`, `bpf_skb_vlan_pop`, and 3 more.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Packet data pointers must be reloaded after helpers that can move skb/xdp data; dynptr slices and reads require exact size and offset checks or verifier rejection/runtime mismatch is expected; xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 20 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
