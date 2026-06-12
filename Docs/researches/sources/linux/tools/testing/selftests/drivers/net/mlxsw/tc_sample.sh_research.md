# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/tc_sample.sh

## Purpose
This selftest verifies tc sample offload and psample metadata for mlxsw. It covers sampling rate accuracy, maximum rates, rule conflicts, ingress/egress ifindex metadata, LAG metadata, output traffic class metadata, output TC occupancy, latency, and flower-based policy sampling.

## Important APIs/Data Structures
The topology uses eight netifs: two routed host pairs, one direct and one LAG-based. `CAPTURE_FILE` stores `psample` output. Test helpers start and stop `psample`, add tc sample actions, generate traffic with `$MZ`, and grep metadata fields.

## Control Flow
Setup creates hosts, bonds, router ports, VRFs, routes, and clsact qdiscs. Tests install sample rules, capture psample output during generated traffic, compare observed sample counts or metadata with expected ifindexes and classes, then remove rules. Spectrum-2-only tests are guarded with `mlxsw_only_on_spectrum 2+`.

## Dependencies
It sources forwarding `lib.sh`, `devlink_lib.sh`, and `mlxsw_lib.sh`. It requires the external `psample` command, mausezahn, tc sample support, bonding, VRF, jq, and mlxsw sample offload.

## Integration Points
The file integrates tc sample actions with psample userspace capture and mlxsw hardware metadata reporting, including LAG and policy-based sampling paths.

## Risks
Sampling is probabilistic, so rate tests allow +/-25%. Capture timing, psample availability, and background traffic can affect counts. Some features are hardware-generation-specific.

## Test/Build Signals
Signals include sample count within tolerance, rejected conflicting or too-large rates, expected metadata strings in `psample` output, and absence of samples for nonmatching flower rules.
