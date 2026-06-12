# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/ethtool-features.sh

## Purpose
This script verifies selected netdevsim ethtool feature flags are active and not fixed.

## Important APIs/data structures
The `FEATS` list covers `tx-checksum-ip-generic`, `tx-scatter-gather`, `tx-tcp-segmentation`, `generic-segmentation-offload`, and `generic-receive-offload`. The `check` helper and netdev creation come from `ethtool-common.sh`.

## Control flow
It creates a netdevsim netdev, then for each feature runs `ethtool --json -k` and uses `jq` to check `.active == true` and `.fixed == false`. It accumulates pass/error counts and reports one summary.

## Dependencies
It depends on `ethtool` JSON feature output, `jq`, bash, netdevsim sysfs, and the common helper.

## Integration points
The test verifies that netdevsim feature state is exposed consistently through the ethtool netlink/CLI JSON interface.

## Risks
Feature names are literal JSON keys; ethtool output schema or renamed feature keys would cause false failures. The script does not mutate features, so it only validates default state.

## Test/build signals
Success is `PASSED all N checks` and exit `0`; any mismatch prints `FAILED X/Y checks` and exits `1`.
