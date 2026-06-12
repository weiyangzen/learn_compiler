# Research: sources/linux/net/tipc/addr.c

## Purpose
`addr.c` implements TIPC node address and identity helpers. It validates whether a peer address is in scope, sets the local node identity/address in a network namespace, derives trial addresses, and formats node IDs for logging and display.

## Important APIs/Data Structures
The file implements `tipc_in_scope()`, `tipc_set_node_id()`, `tipc_set_node_addr()`, and `tipc_nodeid2string()`. It operates on `struct tipc_net` fields from `core.h`: `node_id`, `node_id_string`, `node_addr`, `trial_addr`, `addr_trial_end`, `net_id`, and `legacy_addr_format`.

## Control Flow
`tipc_in_scope()` accepts an empty domain or exact domain/address match, rejects hierarchical matches for non-legacy format, and for legacy format checks cluster and zone masks. `tipc_set_node_id()` copies a 16-byte ID, derives the printable string, hashes the ID into `trial_addr`, and logs node and cluster identity. `tipc_set_node_addr()` sets the numeric node address, synthesizes a node ID if none exists, sets `trial_addr`, ends the address trial immediately, and logs the node number. `tipc_nodeid2string()` keeps an ID as a string when all bytes are printable allowed characters or zero; otherwise it emits a lowercase hex representation and strips trailing zeroes.

## Dependencies
The implementation depends on `addr.h` and `core.h`, including TIPC address masks, `NODE_ID_LEN`, `NODE_ID_STR_LEN`, `tipc_net()`, `tipc_cluster_mask()`, `tipc_own_id()`, `tipc_own_id_string()`, `hash128to32()`, `jiffies`, and kernel logging.

## Integration Points
Bearer setup calls into identity initialization when enabling L2 media. Other TIPC modules use the local node address and node ID for discovery, scope filtering, naming, and peer selection.

## Risks
Legacy address scope behavior differs from non-legacy behavior, so callers must pass the correct format flag. `tipc_set_node_addr()` creates a string with `sprintf(node_id, "%x", addr)` into a fixed 16-byte buffer; this is bounded by a 32-bit address but still relies on the numeric format. `tipc_nodeid2string()` strips trailing zeroes in hex form, so display strings are not fixed-length in all cases.

## Test/Build Signals
Signals include successful TIPC build, logs showing node identity and node number during initialization, tests for legacy versus non-legacy scope matching, printable and binary node ID formatting, and stable trial address derivation from a 128-bit node ID.
