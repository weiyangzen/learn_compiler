# Research: sources/linux/include/linux/netfilter/nfnetlink.h

## Purpose
Declares the nfnetlink kernel subsystem interface used by netfilter components to register netlink message families, dispatch callbacks, send replies/events, and coordinate batched transactions.

## Important APIs/Data Structures
`nfnl_info` packages net namespace, socket, netlink header, nfgenmsg, and extack for callbacks. `nfnl_callback` describes a message handler, attribute policy, locking mode, and attribute count. `nfnetlink_subsystem` registers subsystem callbacks plus optional commit, abort, and generation-ID validation hooks. Helper APIs include subsystem register/unregister, listener checks, send/unicast/broadcast/error functions, message type composition, header filling, and subsystem locking.

## Control Flow
An nfnetlink subsystem registers a callback table. Incoming messages are decoded into `nfnl_info`, attributes are validated against the callback policy, and the selected callback runs under the requested mutex/RCU/batch context. Batched operations may call subsystem commit or abort hooks.

## Dependencies
Depends on netlink core, capabilities, `net/netlink.h`, and UAPI nfnetlink message definitions.

## Integration Points
Used by conntrack, nftables, queue/log/acct, and other netfilter netlink protocols. Extack support integrates with generic netlink diagnostics.

## Risks
Callback locking type must match data-structure expectations. Incorrect `attr_count` or policy definitions can allow malformed messages. Batch abort behavior must clean partial state.

## Test/Build Signals
Builds with nfnetlink-enabled netfilter components. Tests should include subsystem registration, malformed attributes, extack messages, multicast listeners, batched success/failure, and module autoload aliases.
