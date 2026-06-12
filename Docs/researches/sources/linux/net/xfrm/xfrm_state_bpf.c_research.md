# Research: sources/linux/net/xfrm/xfrm_state_bpf.c

## Purpose

`xfrm_state_bpf.c` exposes unstable BPF kfuncs that allow XDP programs to look up an XFRM state by destination address, SPI, protocol, family, mark, and namespace, then release the acquired reference. The file is intentionally small and documents that compatibility for these BPF-facing helpers may break.

## Important APIs and Data Structures

- `struct bpf_xfrm_state_opts` is the BPF options structure. It contains an output `error`, `netns_id`, `mark`, destination address, SPI, protocol, and address family.
- `BPF_XFRM_STATE_OPTS_SZ` fixes the exact accepted options size.
- `bpf_xdp_get_xfrm_state()` is an acquiring kfunc returning `struct xfrm_state *` or `NULL`.
- `bpf_xdp_xfrm_state_release()` is the matching release kfunc and calls `xfrm_state_put()`.
- `xfrm_state_kfunc_set` registers the two kfuncs with BTF flags: lookup is `KF_RET_NULL | KF_ACQUIRE`, release is `KF_RELEASE`.
- `register_xfrm_state_bpf()` registers the kfunc set for `BPF_PROG_TYPE_XDP`.

## Control Flow

An XDP BPF program passes its `xdp_md`, a `bpf_xfrm_state_opts` pointer, and the options size to `bpf_xdp_get_xfrm_state()`. The helper first allows a very small size only far enough to avoid writing `opts->error` out of bounds; otherwise it requires the exact `BPF_XFRM_STATE_OPTS_SZ`. It rejects namespace IDs below `BPF_F_CURRENT_NETNS`. By default it uses the netns associated with the XDP receive device. If `netns_id >= 0`, it resolves that namespace relative to the current netns with `get_net_ns_by_id()` and later drops it with `put_net()`.

The actual lookup calls `xfrm_state_lookup(net, opts->mark, &opts->daddr, opts->spi, opts->proto, opts->family)`. On namespace lookup failure it writes `-ENONET`; on invalid arguments it writes `-EINVAL`; on no state it writes `-ENOENT`. A successful returned state has a reference that the BPF verifier expects to be released through `bpf_xdp_xfrm_state_release()`.

## Dependencies

This file depends on BPF kfunc/BTF registration APIs, XDP context structures, network namespace lookup, and XFRM state lookup/refcount APIs from `net/xfrm.h`. Its availability depends on the broader build including BPF, BTF kfunc support, XDP, and XFRM state support.

## Integration Points

- `xfrm_policy.c` calls `register_xfrm_state_bpf()` from `xfrm_init()`.
- BPF verifier semantics are encoded through `KF_ACQUIRE` and `KF_RELEASE`, making reference release a program-verification requirement.
- XDP programs can correlate packet metadata with IPsec/XFRM state without going through a socket or netlink path.
- `xfrm_state.c` provides the state lookup and reference release mechanics used by these helpers.

## Risks

- The helper requires an exact options size after the initial `error` field guard, so any structure extension is ABI-breaking by design.
- `ctx` and `opts` are documented as non-NULL; the implementation relies on verifier guarantees and directly dereferences them.
- Namespace lookup temporarily changes the netns used for state lookup; incorrect `netns_id` handling can return `-ENONET` or perform lookup in an unexpected namespace.
- BPF programs must release successful state references. The verifier should enforce this, but kfunc flag mistakes would create leaks or unsafe access.
- The interface is explicitly unstable, so downstream BPF programs should not assume long-term compatibility.

## Test/Build Signals

- Build with BPF, BTF, XDP, and XFRM enabled.
- Confirm `register_btf_kfunc_id_set(BPF_PROG_TYPE_XDP, ...)` succeeds during XFRM initialization.
- Load verifier tests that call lookup and release on all success paths and confirm unreleased references are rejected.
- Test invalid `opts__sz`, invalid negative namespace IDs, missing namespace IDs, missing states, and successful IPv4/IPv6 ESP lookups.
- Validate cross-netns lookup with `BPF_F_CURRENT_NETNS` and explicit namespace IDs.
