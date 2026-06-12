# Research: sources/linux/drivers/usb/gadget/epautoconf.c

## Purpose
`epautoconf.c` chooses appropriate hardware endpoints for gadget function endpoint descriptors. It lets function drivers describe direction and transfer type while the framework selects a compatible `usb_ep`, assigns endpoint addresses, and records claim state.

## Important APIs and Data Structures
- `usb_ep_autoconfig_ss()` matches an endpoint descriptor and optional SuperSpeed companion descriptor, assigns `bEndpointAddress`, initializes max packet size when needed, marks the endpoint claimed, and returns the chosen `struct usb_ep`.
- `usb_ep_autoconfig()` wraps the SuperSpeed-aware helper without a companion descriptor and caps full-speed bulk maxpacket to 64 bytes.
- `usb_ep_autoconfig_release()` clears one endpoint's claim and driver data during bind-time unwind.
- `usb_ep_autoconfig_reset()` clears all endpoint claims and auto-numbering state on a gadget.
- Uses `struct usb_gadget`, `struct usb_ep`, `struct usb_endpoint_descriptor`, and `struct usb_ss_ep_comp_descriptor`.

## Control Flow
- Endpoint selection first asks `gadget->ops->match_ep()` when the UDC provides custom matching.
- If the UDC does not choose an endpoint, the helper walks `gadget->ep_list` and calls `usb_gadget_ep_match_desc()` for each unclaimed endpoint.
- On success it initializes `wMaxPacketSize` from `ep->maxpacket_limit` if the descriptor left it zero, determines endpoint number from names like `epN...` or from gadget `in_epnum`/`out_epnum` counters, then records the address and claim.
- Release/reset paths clear claim state and driver data so later configurations can reassign endpoint resources.

## Dependencies
- Uses USB chapter 9 and gadget core helpers.
- Relies on endpoint names following common `ep<N>` naming when numeric address extraction is possible; otherwise it uses auto-incremented address counters.
- Depends on UDC endpoint lists and optional matching callbacks being initialized before function bind.

## Integration Points
- Function bind callbacks in ACM, ECM, EEM, and other gadget functions call this to allocate endpoints before assigning descriptors.
- `composite.c` calls `usb_ep_autoconfig_reset()` after config binding and during composite preparation/cleanup so endpoint claims do not leak across configurations.
- The selected endpoint address is later copied into high/super-speed descriptors and consumed by `config_ep_by_speed()` during activation.

## Risks
- Address auto-numbering fails when more than 15 IN or OUT endpoints are assigned.
- Name parsing assumes the endpoint number begins at `ep->name[2]` for numeric names; unusual UDC names fall back to counters.
- Autoconfiguration is heuristic and may choose endpoints that are legal but suboptimal for a given controller.
- Releasing an endpoint invalidates it for the releasing function; drivers must not keep using released endpoints.

## Test/Build Signals
- Build coverage comes from USB gadget function support.
- Runtime tests should bind multiple functions with bulk, interrupt, and isochronous endpoints on several UDCs, confirm unique endpoint addresses, verify SuperSpeed companion matching, and check reset/rebind behavior across multiple configurations.
- Failure tests should exhaust endpoint resources and ensure function bind paths unwind cleanly.
