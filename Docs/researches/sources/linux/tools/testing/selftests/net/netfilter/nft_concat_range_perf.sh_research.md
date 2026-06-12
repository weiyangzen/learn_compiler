# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_concat_range_perf.sh

## Purpose
`nft_concat_range_perf.sh` is the extended performance-only wrapper for `nft_concat_range.sh`.

## Important APIs/Data Structures
It checks `KSFT_MACHINE_SLOW` and, unless slow, sets `NFT_CONCAT_RANGE_TESTS="performance"` before execing `./nft_concat_range.sh`.

## Control Flow
The script sources `lib.sh`, skips immediately on slow machines, and otherwise replaces itself with the main concat-range script configured for the performance group.

## Dependencies
It inherits all performance-mode dependencies from `nft_concat_range.sh`, including root, nftables, veth setup, and pktgen availability. It also depends on `lib.sh` for `ksft_skip`.

## Integration Points
The Makefile lists it under `TEST_PROGS_EXTENDED`, keeping performance testing separate from the default run set.

## Risks
Because it uses `exec`, all diagnostics after launch come from the main script. Performance results are environment-sensitive and intentionally skipped on slow machines.

## Test/Build Signals
Exit status is either kselftest skip for slow machines or the performance-mode result from `nft_concat_range.sh`.
