# Research: sources/linux/net/xfrm/xfrm_interface_bpf.c

## Purpose
`xfrm_interface_bpf.c` exposes unstable TC-BPF kfuncs for reading and writing XFRM interface metadata on skbs. It lets SCHED_CLS programs inspect or set XFRM `if_id` and underlying link metadata used by collect-metadata XFRM interfaces.

## Important APIs/data structures
- `struct bpf_xfrm_info` carries `if_id` and `link`.
- `bpf_skb_get_xfrm_info()` copies metadata from `skb_xfrm_md_info()` to BPF-provided storage.
- `bpf_skb_set_xfrm_info()` installs a per-CPU `METADATA_XFRM` destination with the supplied metadata and saves the original dst.
- `register_xfrm_interface_bpf()` registers the kfunc set for `BPF_PROG_TYPE_SCHED_CLS`.

## Control flow
Get fails if the skb has no XFRM metadata destination. Set rejects skbs that already have metadata dst, lazily allocates a per-CPU metadata destination if needed, stores metadata, forces the existing dst, saves it in `dst_orig`, and replaces the skb dst with the metadata dst. Init registers both kfunc IDs through BTF.

## Dependencies
The file depends on BPF kfunc/BTF infrastructure, destination metadata helpers, XFRM metadata structures, and the global `xfrm_bpf_md_dst`.

## Integration points
`xfrm_interface_core.c` calls `register_xfrm_interface_bpf()` during XFRM interface module init when the object is built. TC programs can use these kfuncs to steer collect-metadata XFRM interface transmit and inspect receive metadata.

## Risks
The interface is explicitly unstable, so program compatibility is not guaranteed. Metadata dst ownership and `dst_orig` reference handling are critical; setting metadata twice is rejected to avoid overwriting an existing metadata destination.

## Test/build signals
Build requires BTF debug configuration that includes this object in `xfrm_interface`. Runtime signals include successful kfunc registration for SCHED_CLS, BPF verifier visibility of the kfuncs, successful metadata set before XFRM interface transmit, and metadata get after collect-metadata receive.
