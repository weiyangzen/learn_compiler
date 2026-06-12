# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/ethtool-pause.sh

## Purpose
This script checks optional pause-frame statistics exposure for netdevsim via ethtool JSON pause output.

## Important APIs/data structures
It uses debugfs controls under `$NSIM_DEV_DFS/ethtool/pause/`: `report_stats_tx` and `report_stats_rx`. It inspects JSON fields under `.[].statistics`, including `tx_pause_frames` and `rx_pause_frames`.

## Control flow
The script skips if ethtool lacks `--include-statistics`. It creates a netdevsim netdev, disables RX/TX pause stat reporting, confirms normal JSON has `statistics: null` and included-statistics JSON has `{}`, then enables TX and RX reporting one at a time and verifies statistics length and fixed counter values.

## Dependencies
Dependencies are ethtool with `-I`/`--include-statistics`, `jq`, netdevsim debugfs, and `ethtool-common.sh`.

## Integration points
It ties driver-controlled debugfs reporting switches to the ethtool pause stats ABI, verifying absent, partial, and complete statistic maps.

## Risks
The test assumes netdevsim exposes deterministic counter values `tx=2` and `rx=1`. It also assumes JSON object length directly reflects the enabled stat count.

## Test/build signals
Old ethtool exits with skip code `4`. Otherwise, `PASSED all N checks` with exit `0` signals success; mismatches exit `1`.
