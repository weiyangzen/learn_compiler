# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_vlan.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_vlan.c` tests XDP VLAN header parsing, popping/pushing, and protocol/action updates. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `xdp_drop_vlan_4011` (`xdp`), `xdp_vlan_change` (`xdp`), `xdp_vlan_remove_outer` (`xdp`), `xdp_vlan_remove_outer2` (`xdp`), `tc_vlan_push` (`tc`).
- types `vlan_hdr`, `_vlan_hdr`, `parse_pkt`.
- helpers/subprograms `parse_eth_frame`, `shift_mac_4bytes_32bit`.
- globals `_license`.
- macros/constants `VLAN_PRIO_MASK`, `VLAN_PRIO_SHIFT`, `VLAN_CFI_MASK`, `VLAN_TAG_PRESENT`, `VLAN_VID_MASK`, `VLAN_N_VID`, `TESTVLAN`, `TO_VLAN`, `ETH_ALEN`, `VLAN_HDR_SZ`.

## Control Flow
The executable BPF entry points are `xdp_drop_vlan_4011` in `xdp`, `xdp_vlan_change` in `xdp`, `xdp_vlan_remove_outer` in `xdp`, `xdp_vlan_remove_outer2` in `xdp`, `tc_vlan_push` in `tc`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stddef.h`, `stdbool.h`, `string.h`, `linux/bpf.h`, `linux/if_ether.h`, `linux/if_vlan.h`, `linux/in.h`, `linux/pkt_cls.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`; BPF helpers or kfunc-style calls `bpf_htons`, `bpf_ntohs`, `bpf_skb_vlan_push`, `bpf_xdp_adjust_head`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 5 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
