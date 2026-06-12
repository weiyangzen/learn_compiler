# Research: sources/linux/net/x25/x25_forward.c

## Purpose

`x25_forward.c` implements simple X.25 call and data forwarding between two X.25 devices when no local listener accepts an incoming call and forwarding is enabled.

## Important APIs/Data Structures

- `x25_forward_list` stores active forwarding records.
- `x25_forward_call()` chooses an outgoing route for a call request and records the LCI/device pair.
- `x25_forward_data()` forwards subsequent packets for a known LCI.
- `x25_clear_forward_by_lci()` and `x25_clear_forward_by_dev()` remove forwarding state.

## Control Flow

An unmatched incoming call looks up a route for the destination address, obtains the outgoing neighbour, rejects loops where input and output devices match, optionally records an LCI forwarding entry, clones the call skb, and transmits it on the new neighbour. Later data frames search the forwarding list by LCI, pick the opposite device, copy the skb, and transmit to that neighbour. Clear confirmation removes LCI state; device teardown removes all related forwarding entries.

## Dependencies

The file depends on X.25 route lookup, neighbour lookup/reference handling, sk_buff clone/copy, list locks, and `x25_transmit_link()`.

## Integration Points

`af_x25.c` invokes call forwarding from `x25_rx_call_request()` when no listener exists and `sysctl_x25_forward` is enabled. `x25_dev.c` invokes data forwarding for unknown non-call frames. `x25_kill_by_neigh()` clears forwarding entries for a failed neighbour's device.

## Risks

Forwarding state is keyed only by LCI, so duplicate LCIs across devices are warned about but can still be ambiguous. The code does not deeply rewrite packet contents; it forwards copies as-is. Allocation failures silently prevent forwarding. Loop prevention only compares the routed output device with the input device.

## Test/Build Signals

Runtime signals include forwarded unmatched call requests when `x25_forward` is nonzero, entries visible in `/proc/net/x25/forward`, data forwarding for registered LCIs, and cleanup on clear confirmation or device removal.
