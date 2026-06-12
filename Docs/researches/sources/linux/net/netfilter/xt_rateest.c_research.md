# Research: sources/linux/net/netfilter/xt_rateest.c

## Purpose
`xt_rateest.c` implements the `rateest` match, comparing named rate estimator values against absolute thresholds or another estimator.

## Important APIs/data structures
The match consumes `struct xt_rateest_match_info`, including estimator names, flags, comparison mode, thresholds, and resolved estimator pointers. `xt_rateest_mt()` reads `gnet_stats_rate_est64` samples; check/destroy functions look up and release estimators.

## Control flow
Rule insertion validates absolute/relative mode exclusivity, BPS/PPS selection, comparison mode, and string termination, then resolves `est1` and optionally `est2`. Packet matching reads estimator rates, optionally computes deltas from configured baselines, compares BPS/PPS using LT/GT/EQ, and applies inversion.

## Dependencies
Dependencies include x_tables, generic rate estimator stats, and netfilter rate estimator reference APIs.

## Integration points
Aliases `ipt_rateest` and `ip6t_rateest` expose the match. It integrates firewall rules with rate estimators created elsewhere.

## Risks
Named estimators must exist and be updated externally. Equality comparisons on sampled rates are brittle. Reference cleanup differs between absolute and relative modes.

## Test/build signals
Build requires xt_rateest infrastructure. Tests should cover absolute and relative modes, BPS/PPS comparisons, delta mode, inversion, missing estimator rejection, unterminated names, and estimator reference release.
