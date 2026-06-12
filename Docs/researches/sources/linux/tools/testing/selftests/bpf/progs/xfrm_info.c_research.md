# Research: sources/linux/tools/testing/selftests/bpf/progs/xfrm_info.c

## Purpose
This file tests TC kfuncs for setting and getting XFRM metadata on skb contexts. It communicates request and response interface IDs through globals.

## Important APIs/Data Structures
It defines local `struct bpf_xfrm_info___local` with `if_id` and `link`, globals `req_if_id` and `resp_if_id`, and kfunc declarations `bpf_skb_set_xfrm_info` and `bpf_skb_get_xfrm_info`.

## Control Flow
`set_xfrm_info` creates an info struct with `req_if_id` and calls the set kfunc, returning `TC_ACT_SHOT` on failure or `TC_ACT_UNSPEC` on success. `get_xfrm_info` calls the get kfunc, stores the returned `if_id` in `resp_if_id`, and uses the same TC action convention.

## Dependencies
It depends on `vmlinux.h`, `bpf_tracing_net.h`, TC action constants, BPF kfunc resolution, and `preserve_access_index` for local struct compatibility.

## Integration Points
Userspace sets `req_if_id`, attaches the TC programs, drives packets through XFRM paths, and reads `resp_if_id` to verify metadata propagation.

## Risks
Kfunc availability and behavior depend on kernel XFRM support. The local struct must remain layout-compatible with the kernel kfunc ABI.

## Test/Build Signals
Expected signal is successful load with kfunc resolution and TC programs returning `TC_ACT_UNSPEC` while propagating the requested interface ID.
