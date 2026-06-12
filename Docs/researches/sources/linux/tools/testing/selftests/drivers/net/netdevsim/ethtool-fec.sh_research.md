# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/ethtool-fec.sh

## Purpose
This test validates netdevsim FEC configuration and reporting through ethtool, including text output, JSON output when available, case-insensitive encodings, multiple configured encodings, rejected encodings, and get/set error injection.

## Important APIs/data structures
It uses `NSIM_NETDEV` and `NSIM_DEV_DFS` from `ethtool-common.sh`, plus optional `ETHTOOL` environment override. The `configured` variable adapts to ethtool CLI wording changes for the configured/supported FEC line.

## Control flow
The script creates a netdevsim netdev, verifies the initial `None` state, sets encodings (`auto`, `off`, `BaseR`, `RS`, `LLRS`, combinations), checks text output after each operation, validates bad inputs fail, optionally checks JSON config/active arrays, then writes debugfs `get_err` and `set_err` values to force ethtool failures.

## Dependencies
It depends on ethtool FEC support, `jq` for JSON checks, netdevsim debugfs ethtool error controls, and the common helper.

## Integration points
It exercises both user-facing ethtool CLI compatibility and driver error propagation through netdevsim's ethtool FEC callbacks.

## Risks
Text output comparison is exact except for the first word of the configured line. CLI wording beyond that could break the test. Error injection must be reset or later operations would fail unexpectedly.

## Test/build signals
The summary prints pass/error counts. Expected error cases pass through `check ... 1`; unexpected command success or output drift exits nonzero.
