# Research: sources/linux/tools/testing/selftests/net/lib/py/nsim.py

## Purpose
`nsim.py` wraps the Linux `netdevsim` test driver for Python selftests. It creates simulated netdevsim bus devices, exposes their ports as Python objects, supports namespace reloads, and removes devices/ports during cleanup.

## Important APIs/Data Structures
- `NetdevSim` represents one netdevsim port, with `ifname`, `port_index`, `ifindex`, JSON link metadata, and debugfs path.
- `NetdevSimDev` represents a bus device with an address, namespace, debugfs directory, and `nsims` port list.
- `ctrl_write` writes to `/sys/bus/netdevsim/*`; `dfs_write` writes to debugfs under `/sys/kernel/debug/netdevsim/netdevsim<addr>/`.
- `remove` and `remove_nsim` tear down whole devices or individual ports.

## Control Flow
`NetdevSimDev.__init__` loads `netdevsim` if needed, chooses a random address, writes `new_device`, waits for expected netdevs, optionally reloads the devlink device into a namespace, settles udev, reads interface names, then constructs `NetdevSim` port wrappers. Context-manager exit calls `remove`.

## Dependencies
It depends on `netdevsim`, `devlink`, `udevadm`, `ip`, sysfs, debugfs, JSON output from `ip -d -j`, and privileges for module loading and sysfs writes.

## Integration Points
The module is re-exported by `lib/py/__init__.py` for tests requiring synthetic network devices. It overlaps conceptually with Bash `create_netdevsim` helpers in `lib.sh`.

## Risks
Random address allocation can collide, although `ENOSPC` is retried. Udev naming may differ; the code handles one `eni...np...` schema but still validates port ordering. Missing debugfs or unavailable module support breaks setup.

## Test/Build Signals
Runtime success is a populated `nsims` list with valid `ifindex` values and successful removal through `del_device`. Command failures raise through `utils.cmd`.
