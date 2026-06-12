# Research: sources/linux/net/netfilter/xt_statistic.c

## Purpose
`xt_statistic.c` implements the `statistic` match, providing random-probability and nth-packet matching.

## Important APIs/data structures
The module consumes `struct xt_statistic_info` and stores mutable nth counters in `struct xt_statistic_priv`. `statistic_mt()` evaluates random or nth mode. Checkentry allocates private counter state for nth mode; destroy frees it.

## Control flow
Rule insertion validates mode and flags, initializes private state for nth rules, and stores a pointer hidden from userspace. Packet matching in random mode compares a generated random value to configured probability. In nth mode it advances a counter and matches at the configured cadence, then applies inversion.

## Dependencies
Dependencies include x_tables, random number generation, counter state, and memory allocation.

## Integration points
Aliases `ipt_statistic` and `ip6t_statistic` expose the match. It supports sampling, simple distribution, and periodic match behavior.

## Risks
Random mode is probabilistic and not flow-stable. Nth mode has shared mutable state across CPUs and resets on rule replacement. Private pointer usersize handling and cleanup are important.

## Test/build signals
Build requires xtables and random APIs. Tests should cover invalid modes/flags, random probability extremes, nth every/packet/count behavior, inversion, concurrent hits, and private state cleanup.
