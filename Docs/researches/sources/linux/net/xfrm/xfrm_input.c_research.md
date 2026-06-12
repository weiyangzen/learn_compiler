# Research: sources/linux/net/xfrm/xfrm_input.c

## Purpose
`xfrm_input.c` implements common inbound XFRM/IPsec processing. It parses SPI/sequence fields, looks up inbound states, verifies replay and lifetimes, invokes transform-specific input, removes transport/tunnel/BEET encapsulation, and delivers decapsulated packets to address-family callbacks.

## Important APIs/data structures
- `xfrm_input_register_afinfo()` and `xfrm_input_unregister_afinfo()` manage AF-specific input callbacks.
- `secpath_set()` allocates or copies skb security path extension state.
- `xfrm_parse_spi()` extracts SPI and sequence from AH, ESP, or IPComp headers.
- `xfrm_input()` is the main inbound transform engine.
- `xfrm_input_resume()` resumes after async crypto.
- `xfrm_trans_queue_net()` and `xfrm_trans_queue()` defer transport finish callbacks to per-CPU work.
- `xfrm_input_init()` initializes GRO cells, dummy NAPI device, and per-CPU reinjection queues.

## Control flow
Fresh packets set or create a secpath, parse SPI if needed, choose marks including tunnel keys, and look up states by destination, SPI, protocol, family, and mark. For each state, the code validates direction, state validity, encapsulation type, replay, expiration, and tunnel mode; invokes `x->type->input()` or offload completion; advances replay/lifetime counters; removes inner-mode encapsulation; and either continues stacked transport transforms or breaks on tunnel decapsulation. Final delivery goes through `xfrm_rcv_cb()`, GRO cells for decapsulated traffic, or AF-specific `transport_finish()`.

## Dependencies
The file depends on XFRM state/replay/type callbacks, skb secpath extensions, GRO cells, IPv4/IPv6 tunnel helpers, destination metadata, per-CPU workqueues, and `xfrm_inout.h` header extraction/rebuild helpers.

## Integration points
Protocol receive handlers and XFRM virtual interfaces call `xfrm_input()`. Transform implementations such as ESP, AH, IPComp, and IP-TFS provide `x->type->input()` or mode callbacks. AF modules register callbacks so decapsulated packets can re-enter IPv4/IPv6 receive paths.

## Risks
Replay checks, async resume, offload completion, and secpath depth handling are security-sensitive. Incorrect skb header positioning can break BEET/tunnel/transport decapsulation. Error paths must invoke callbacks and free skbs without leaking device references, especially for async `encap_type == -1`.

## Test/build signals
Runtime signals include successful inbound ESP/AH/IPComp processing, replay drop counters, state-not-found audit events, async crypto resume, tunnel decapsulation through GRO cells, transport finish callbacks, and correct behavior at `XFRM_MAX_DEPTH`.
