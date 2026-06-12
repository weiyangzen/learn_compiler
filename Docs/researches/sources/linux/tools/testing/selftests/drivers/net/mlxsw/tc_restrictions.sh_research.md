# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/tc_restrictions.sh

## Purpose
This selftest verifies mlxsw-specific restrictions for tc blocks, mirror, sample, flower, matchall, and police actions.

## Important APIs/Data Structures
`ALL_TESTS` includes shared block drop, egress redirect, multi-mirror, matchall ordering, matchall protocol matching, police limit, and multi-police tests. Helpers use `check_err` for accepted configurations and `check_fail` for expected rejection.

## Control Flow
Setup initializes two switch ports in a VRF context. Each test creates clsact qdiscs or shared blocks, installs valid baseline rules, attempts prohibited combinations, checks rejection, removes blockers, and confirms valid cases recover.

## Dependencies
It sources `tc_common.sh`, `lib.sh`, `devlink_lib.sh`, and `mlxsw_lib.sh`. It requires tc flower/matchall/mirred/sample/police action support and shared block support.

## Integration Points
The script probes driver extack and validation paths through normal tc commands. Spectrum-specific guards skip some sample behavior when not applicable.

## Risks
The tests intentionally create invalid configurations; if validation policy changes, expected failures must be updated. Shared block state can leak if qdisc deletions fail.

## Test/Build Signals
Signals are successful valid rule insertion, rejected invalid rule insertion or qdisc binding, and final logs for each restriction.
