# Research: sources/linux/net/netfilter/nf_conntrack_timeout.c

## Purpose
This file implements timeout policy attachment and cleanup for conntrack entries. It provides the core glue between conntrack extensions and an external timeout-policy provider registered through RCU hooks.

## Important APIs/Data Structures
- `nf_ct_timeout_hook` is an exported RCU pointer to `struct nf_ct_timeout_hooks`.
- `nf_ct_set_timeout()` finds, validates, references, and attaches a named timeout policy to a conntrack.
- `nf_ct_untimeout()` iterates a network namespace and clears matching timeout policy pointers from conntracks.
- `nf_ct_destroy_timeout()` releases a conntrack's attached timeout policy reference.
- `struct nf_conn_timeout` is the conntrack extension that stores the RCU timeout pointer.

## Control Flow
`nf_ct_set_timeout()` enters an RCU read section, verifies that a timeout hook provider exists, finds the named policy, checks matching L3 and L4 protocol numbers, adds the timeout extension with `GFP_ATOMIC`, and returns. On validation or allocation failure it releases the acquired policy reference through the provider's `timeout_put()`.

`nf_ct_untimeout()` uses `nf_ct_iterate_cleanup_net()` with a callback that clears timeout pointers for all conntracks or only those matching a specific policy. `nf_ct_destroy_timeout()` looks up the extension during conntrack destruction, calls provider `timeout_put()` if needed, and clears the pointer.

## Dependencies
Dependencies include conntrack core iteration, conntrack extensions, L4 protocol structures, RCU, exported timeout hooks, and ratelimited logging.

## Integration Points
Protocol trackers call `nf_ct_timeout_lookup()` elsewhere to use attached timeout arrays. Netlink timeout infrastructure supplies `nf_ct_timeout_hook`. nftables or other policy users call `nf_ct_set_timeout()` by policy name.

## Risks
The hook provider is optional; calls fail with `-ENOENT` when absent. Protocol mismatches are rejected to avoid applying incompatible timeout arrays. Lifetime safety depends on holding/releasing provider references exactly once and clearing RCU pointers before policy teardown.

## Test/Build Signals
Tests should cover missing provider, missing policy name, L3/L4 mismatch, extension allocation failure, successful attach, policy removal via `nf_ct_untimeout()`, conntrack destruction release, and concurrent lookup under RCU.
