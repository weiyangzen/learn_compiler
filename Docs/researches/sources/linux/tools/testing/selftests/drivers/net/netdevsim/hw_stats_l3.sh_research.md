# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/hw_stats_l3.sh

## Purpose
This script tests offloaded L3 hardware statistics request/reporting behavior using three netdevsim instances in one namespace. It validates usage reporting, injected enable failure, counter reset/increment behavior, rollback across multiple notifiers, and monitor events.

## Important APIs/data structures
It defines indexed helpers `DEV_ADDR`, `DEV`, `DEVLINK_DEV`, `SYSFS_NET_DIR`, and `DEBUGFS_DIR` for three devices. `nsim_hwstats_enable`, `nsim_hwstats_disable`, and `nsim_hwstats_fail_next_enable` write ifindexes into debugfs `hwstats/l3` controls. Netdev state is read through `ip -j stats show ... group offload`.

## Control flow
Setup creates three netdevsim devices, moves them into `testns1`, and creates `dummy1`. Tests toggle netdevsim and device-side `ip stats set dev dummy1 l3_stats on/off`, then verify `used` and `request` flags. Counter tests sleep to observe simulated 10 pps increments. Rollback injects failure in the middle instance and verifies no partial request remains.

## Dependencies
The script depends on `ip` JSON stats support, `jq`, `devlink`, netdevsim debugfs, namespace support, and forwarding `lib.sh` including `hw_stats_monitor_test`.

## Integration points
It integrates netdev stat configuration, offload stats info, and netdevsim notifier callbacks across multiple simulated drivers.

## Risks
Timing assumptions around 10 pps counters and sleeps can be sensitive on heavily loaded systems. Rollback relies on registration ordering of the three netdevsim instances.

## Test/build signals
Named tests are run through `tests_run`; checks use `check_err` and `check_fail`. Exit status is `EXIT_STATUS`.
