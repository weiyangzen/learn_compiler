# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/switchdev.h

## Purpose
`switchdev.h` provides a tiny compatibility wrapper for marking SKBs as already flooded by hardware switch/offload logic when switchdev support is enabled.

## Important APIs/data structures
- `qtnfmac_switch_mark_skb_flooded(struct sk_buff *skb)` is the only API.
- Under `CONFIG_NET_SWITCHDEV`, it sets `skb->offload_fwd_mark = 1`.
- Without switchdev support, the inline function is a no-op.

## Control flow
Compile-time configuration selects one of two inline implementations. Runtime flow is a direct flag assignment or nothing.

## Dependencies
The header includes `<linux/skbuff.h>` and depends on `struct sk_buff` containing `offload_fwd_mark` when `CONFIG_NET_SWITCHDEV` is enabled.

## Integration points
- qtnfmac data-path code can call this wrapper after firmware or hardware bridge flooding to prevent duplicate software forwarding.
- The wrapper isolates switchdev conditional compilation from call sites.

## Risks
- Incorrectly marking an SKB as flooded can suppress legitimate forwarding; failing to mark it can duplicate flooded frames.
- The no-op build path means behavior differs depending on `CONFIG_NET_SWITCHDEV`.
- The helper assumes the caller has already decided that hardware forwarding occurred.

## Test/build signals
- Build both with and without `CONFIG_NET_SWITCHDEV`.
- Runtime bridge/offload testing should verify no duplicate broadcast/multicast flooding and no missing forwarded frames.
- Packet tracing can confirm `offload_fwd_mark` is set only on the intended receive path.
