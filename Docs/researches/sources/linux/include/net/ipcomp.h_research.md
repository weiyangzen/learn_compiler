# Research: sources/linux/include/net/ipcomp.h

## Purpose
This header exposes the IP Payload Compression Protocol hooks used by XFRM/IPsec processing and a small helper for locating the compression header in an skb.

## Important APIs and Data Structures
- Forward declarations cover `struct ip_comp_hdr`, `struct netlink_ext_ack`, and `struct xfrm_state`.
- APIs are `ipcomp_input`, `ipcomp_output`, `ipcomp_destroy`, and `ipcomp_init_state`.
- `ip_comp_hdr` returns the transport header cast to `struct ip_comp_hdr`.

## Control Flow
XFRM state setup calls `ipcomp_init_state`, packet input and output call the corresponding IPComp transform functions, and state teardown calls `ipcomp_destroy`. Packet functions use `skb_transport_header` to access the compression header.

## Dependencies
The header depends only on `linux/skbuff.h` plus XFRM and IPComp types supplied elsewhere. It expects skb transport header positioning to be valid before `ip_comp_hdr` is used.

## Integration Points
It integrates with XFRM transform state initialization, netlink error reporting through `netlink_ext_ack`, and IPsec input/output processing.

## Risks
The inline header accessor performs only a cast and does not validate length or header availability. Callers must ensure the skb is pulled far enough and that transport header state points at an IPComp header.

## Test and Build Signals
Build signals come from IPComp/XFRM enabled configurations. Runtime signals include XFRM state creation with IPComp, compressed packet input/output, malformed/truncated packet handling by callers, and transform teardown.
