# Research: sources/linux/drivers/soundwire/debugfs.c

## Purpose
This file implements SoundWire debugfs support for bus masters and slave devices. It exposes register dumps and a userspace-triggered command interface for raw Column0 or BPT/BRA read/write testing.

## Important APIs and Data Structures
- `sdw_debugfs_root` is the top-level `soundwire` debugfs directory.
- `sdw_bus_debugfs_init()` and `sdw_bus_debugfs_exit()` create/remove per-master directories.
- `sdw_slave_debugfs_init()` and `sdw_slave_debugfs_exit()` create/remove per-slave entries.
- Debugfs attributes include `registers`, `command`, `command_type`, `start_address`, `num_bytes`, `go`, `read_buffer`, and optional `firmware_file`.
- Static command state includes `cmd`, `cmd_type`, `start_addr`, `num_bytes`, `read_buffer`, and `firmware_file`.

## Control Flow
Core init allocates an empty firmware-file string if none exists and creates the root debugfs directory. Each bus creates `master-<controller>-<link>`, and each slave creates a directory named after its device.

Reading `registers` resumes the slave, reads DP0, SCP, SDCA, banked, PHY, and DP1-DP14 register ranges through no-PM SoundWire reads, formats unavailable values as `XX`, and then releases the PM reference.

The command interface is stateful: users select read/write command, Column0 versus BPT/BRA command type, start address, byte count, and then write `1` to `go`. Writes fetch data from the named firmware file; reads fill the static read buffer. BPT/BRA commands build a one-section `sdw_bpt_msg` and call `sdw_bpt_send_sync()`.

## Dependencies
This file depends on debugfs, firmware loading, runtime PM, SoundWire register helpers from `bus.c`, BPT send APIs, and string helper formatting.

## Integration Points
- Called by SoundWire bus init/exit and slave add/delete paths through debugfs hooks in `bus.h`.
- Uses normal SoundWire read/write APIs, so it exercises the same master transfer paths as drivers.
- BPT debug commands require the active master to implement BPT callbacks.

## Risks
- Command state is file-global, not per slave or per open file, so concurrent debugfs users or multiple slaves can interfere with each other.
- Writing `go` can perform arbitrary register access or BPT transfers and intentionally taints the kernel.
- Firmware writes depend on `firmware_file`; an empty or wrong name fails at runtime.
- `read_buffer` is a static 1 MiB buffer and command size is capped by `MAX_CMD_BYTES`, but outputting it through debugfs can still be expensive.
- Raw no-PM reads and writes assume the explicit runtime PM get around the command or register dump is sufficient.

## Test and Build Signals
- This file is built only when `CONFIG_DEBUG_FS` is enabled.
- Tests should verify directory creation/removal, register dump under attached and unattached devices, invalid command arguments, firmware write failure, Column0 read/write, and BPT read/write when supported.
- Concurrency testing should account for the global command state.
