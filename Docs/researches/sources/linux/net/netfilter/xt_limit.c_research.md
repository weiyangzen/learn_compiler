# Research: sources/linux/net/netfilter/xt_limit.c

## Purpose
`xt_limit.c` implements the `limit` match, a per-rule token bucket used to throttle how often a rule matches.

## Important APIs/data structures
The match consumes `struct xt_rateinfo` and stores mutable private state for credits, previous timestamp, and cost/capacity. Important functions include the packet matcher, `limit_mt_check()`, `limit_mt_destroy()`, and compatibility conversion helpers for userspace ABI differences.

## Control flow
Rule insertion validates rate/burst arithmetic, initializes the token bucket, and hides kernel-only private pointers from userspace copies. Packet matching recalculates credits from elapsed jiffies, caps the bucket, spends a cost unit when enough credit exists, and fails when over limit. Destroy releases private state.

## Dependencies
Dependencies include x_tables, jiffies, locking around shared per-rule state, allocation helpers, and xtables compat handling.

## Integration points
Aliases `ipt_limit` and `ip6t_limit` expose the match. It is commonly used to throttle logging or expensive match paths.

## Risks
Overflow and scaling compatibility are critical because userspace rates use historical units. Per-rule mutable state is shared across CPUs and resets on rule replacement. It is global per rule, not per source.

## Test/build signals
Build requires xtables and compat support when enabled. Tests should cover rate/burst validation, under-limit and over-limit behavior, concurrent packet hits, 32-bit compat insertion/readback, and cleanup on rule deletion.
