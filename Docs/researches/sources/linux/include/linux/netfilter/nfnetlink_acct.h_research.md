# Research: sources/linux/include/linux/netfilter/nfnetlink_acct.h

## Purpose
Declares kernel APIs for nfnetlink accounting objects, including lookup, reference management, counter updates, and quota checks.

## Important APIs/Data Structures
Quota states are `NFACCT_NO_QUOTA`, `NFACCT_UNDERQUOTA`, and `NFACCT_OVERQUOTA`. `struct nf_acct` is opaque. APIs include `nfnl_acct_find_get()`, `nfnl_acct_put()`, `nfnl_acct_update()`, and `nfnl_acct_overquota()`.

## Control Flow
Netfilter users look up an accounting object by name in a net namespace, update it with skb byte/packet data, optionally check quota state, and release the reference.

## Dependencies
Includes UAPI nfnetlink accounting definitions and network namespace declarations.

## Integration Points
Used by netfilter rules/extensions that attach named accounting counters to packet paths and expose those counters over nfnetlink.

## Risks
The object is opaque and reference-counted; missed puts or stale pointers can leak or use freed accounting state. Quota return values include negative and non-negative enum values, so callers must not treat all nonzero values as errors.

## Test/Build Signals
Builds with nfnetlink accounting support. Tests should cover named lookup, update accounting from skbs, quota threshold transitions, and object deletion while references exist.
