# Research: sources/linux/tools/testing/selftests/drivers/net/stats.py

## Purpose
This Python kselftest verifies standard network device statistics APIs. It checks pause and FEC stat availability when configuration is supported, FEC histogram consistency, qstats/interface stat monotonicity, qstats by ifindex, behavior while down, and robustness under concurrent `/proc/net/dev` reads and link/queue churn.

## Important APIs/data structures
Global netlink clients are `EthtoolFamily`, `NetdevFamily`, and `RtnlFamily`. Key tests include `check_pause`, `check_fec`, `check_fec_hist`, `pkt_byte_sum`, `qstat_by_ifindex`, disruptive `check_down`, `procfs_hammer`, and disruptive `procfs_downup_hammer`.

## Control flow
`main` creates `NetDrvEnv(queue_count=100)` and runs all cases. Tests fetch ethtool stats with flags, compare rtnetlink `stats64` and netdev qstats over repeated dumps, validate error handling for bad/unsupported ifindexes, temporarily bring the device down, and spawn shell loops reading `/proc/net/dev` while checking stats remain sane.

## Dependencies
It depends on ethtool, netdev, and rtnetlink Python family wrappers; `ip`, `ethtool -L`, `/proc/net/dev`; and a device environment where disruptive down/up and channel changes are allowed.

## Integration points
The file cross-checks three statistics surfaces: ethtool standard stats, rtnetlink link stats, and netdev qstats. It also stresses procfs readers against driver stats callbacks.

## Risks
The disruptive hammer changes link state and queue counts for about ten seconds. Tests assume stats are monotonic and do not jump by more than `1 << 31`, which could be affected by counter resets or unusual driver behavior.

## Test/build signals
Skips are raised for unsupported pause, FEC, histograms, or qstats. Assertions use kselftest helpers; completed up/down iteration count is printed for the hammer case.
