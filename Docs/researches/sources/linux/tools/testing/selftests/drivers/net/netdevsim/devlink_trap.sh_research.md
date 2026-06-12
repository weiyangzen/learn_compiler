# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/devlink_trap.sh

## Purpose
This script tests devlink trap support implemented by netdevsim. It covers trap registration, action mutability, metadata, invalid names/actions, trap and group statistics, trap policers, policer binding, and deletion while traffic or trap accounting is active.

## Important APIs/data structures
Constants include `DEV_ADDR=1337`, `DEV`, `DEBUGFS_DIR`, `DEVLINK_DEV`, `NETDEV`, and `SLEEP_TIME`. It relies on helpers from `devlink_lib.sh` such as trap enumeration, action setters/getters, metadata checks, stats-idle checks, group helpers, and policer getters.

## Control flow
After loading netdevsim, `setup_prepare` creates a device with no initial ports, adds one port, settles udev, and records the netdev. Tests iterate all traps or groups, mutate actions, force netdev up/down, use debugfs failure injection for counter reads and policer operations, and repeatedly delete/recreate ports or devices.

## Dependencies
The script requires `udevadm`, `modprobe`, `devlink`, `jq`, `ip`, debugfs, and forwarding selftest libraries. It expects netdevsim trap debugfs controls such as `fail_trap_drop_counter_get`, `fail_trap_policer_set`, and health-like trap counters.

## Integration points
It bridges devlink trap CLI state with netdevsim debugfs failure knobs and network-device lifecycle operations. It validates both per-trap and per-group ABI behavior.

## Risks
The stats tests depend on generated activity when the netdev is up. NetworkManager or other software may bring the interface up unexpectedly, which the script warns about and corrects. Port/device deletion tests are mostly coverage exercises and may expose timing-sensitive races.

## Test/build signals
Each scenario logs through `log_test`; expected failures use `check_fail`. Overall pass/fail is `EXIT_STATUS` after `tests_run`.
