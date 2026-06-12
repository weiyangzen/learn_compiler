# Research: sources/linux/net/tipc/discover.c

## Purpose
`discover.c` manages TIPC bearer discovery. It creates and periodically transmits discovery request messages, processes incoming discovery requests/responses/trial messages, handles address trial uniqueness, detects duplicate node addresses, and drives node destination checks that lead to link creation.

## Important APIs/data structures
- `struct tipc_discoverer` stores bearer ID, destination media address, namespace, domain, discovered node count, discovery skb template, spin lock, timer, and current timer interval.
- `tipc_disc_create()` allocates a discoverer, initializes the discovery skb, starts the timer, and returns an initial clone for immediate send.
- `tipc_disc_delete()` stops the timer and frees skb/state.
- `tipc_disc_reset()` rebuilds the discovery message after bearer or namespace changes and sends a fresh request.
- `tipc_disc_rcv()` is the incoming discovery packet handler.
- `tipc_disc_add_dest()` and `tipc_disc_remove_dest()` update the number of linked nodes and restart faster discovery when the last destination disappears.

## Control flow
`tipc_disc_create()` builds a `DSC_REQ_MSG` with `tipc_disc_init_msg()`. If the node has no assigned address, it enters a short trial period and sends `DSC_TRIAL_MSG` instead. The timer callback `tipc_disc_timeout()` clones and transmits the template skb, doubles the interval until either fast or slow limits, and switches from trial to request messages once the trial window expires.

`tipc_disc_rcv()` linearizes the skb, extracts peer node ID, network hash, capabilities, domain, net ID, signature, media address, and source address, then frees the skb. It rejects corrupt, broadcast, self-originated, wrong-net, trial-only, out-of-scope, and duplicate-address messages. Valid messages are passed to `tipc_node_check_dest()`, which decides whether a response is needed and whether a duplicate address was found. A valid request that needs response is answered with `DSC_RESP_MSG`.

Address trial handling is isolated in `tipc_disc_addr_trial_msg()`. It updates the trial address on trial failure, schedules namespace work when the trial completes, and sends `DSC_TRIAL_FAIL_MSG` if a peer's trial address conflicts with known node identity.

## Dependencies
The file depends on `core.h`, `node.h`, and `discover.h`. It calls TIPC message helpers, bearer transmit helpers, media address conversion callbacks, node address/scope helpers, timers, sk_buff cloning/freeing, and namespace work scheduling.

## Integration points
- Bearer setup owns `b->disc` and calls create/reset/delete.
- Bearer receive passes `LINK_CONFIG` discovery packets to `tipc_disc_rcv()`.
- Node management consumes `tipc_node_check_dest()` decisions and updates discovered destination counts through add/remove calls.
- Media modules provide `addr2msg()` and `msg2addr()` conversions used in discovery messages.

## Risks
- Timer and receive paths share mutable discoverer state under `spin_lock_bh`; missing lock coverage would corrupt timer interval, destination count, or skb template fields.
- Discovery skb templates are cloned and modified during address trial transitions; stale `prevnode` or message type fields can prevent link establishment.
- Duplicate address handling depends on both media address and node ID/capability fields; legacy address format support increases interop edge cases.
- `tipc_disc_remove_dest()` decrements `num_nodes` without local underflow protection, assuming balanced node lifecycle calls.
- Discovery packets are accepted only after `skb_linearize()` and media conversion; malformed packets should stay bounded to warnings and drops.

## Test/build signals
- Exercise bearer creation, reset, and deletion with timers active.
- Functional tests should include no-address trial assignment, trial failure and suggested address update, duplicate address warnings, net ID mismatch drops, legacy and 128-bit node ID peers, and single-destination discovery stopping after the desired node is found.
- Watch for ratelimited corruption warnings and timer interval behavior when links appear and disappear.
