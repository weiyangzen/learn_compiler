# Research: sources/linux/drivers/usb/typec/ucsi/debugfs.c

## Purpose
This file provides a debugfs interface for UCSI. It allows privileged users to issue selected raw UCSI commands, read the last response, and inspect UCSI 2.1 power-reading values cached on the first connector.

## Important APIs and Data Structures
The module-level `ucsi_debugfs_root` points to the `/sys/kernel/debug/usb/ucsi` directory. Each UCSI instance gets `struct ucsi_debugfs_entry`, allocated in `ucsi_debugfs_register()`, containing the command response, status, and dentry.

The `command` file is backed by `ucsi_cmd()`, which whitelists supported set/get commands and calls `ucsi_send_command()`. The `response` file prints a 128-bit hex response built from `high` and `low` words. `peak_current`, `avg_current`, and `vbus_voltage` show cached connector power readings.

## Control Flow
Core module init calls `ucsi_debugfs_init()` to create the root. `ucsi_register()` calls `ucsi_debugfs_register()` per instance. Writing a command clears the previous response, dispatches by command opcode, stores a negative status on failure, and returns success for accepted commands. Reading `response` returns the stored error or response value.

## Dependencies
The file depends on debugfs, seq_file show helpers, USB debug root, and the UCSI core structures in `ucsi.h`. It is compiled only when `CONFIG_DEBUG_FS` adds it to `typec_ucsi`.

## Integration Points
The public functions are declared conditionally in `ucsi.h`; stubs are used when debugfs is disabled. The raw command path shares the normal UCSI command engine, so it exercises the same transport, ACK, error, and locking paths as the core.

## Risks
The interface can issue low-level role, connector, alternate-mode, and power-level commands, so it can perturb live hardware state. The current current/voltage files read `ucsi->connector` directly and effectively expose only the first connector's cached readings, which is simple but not multi-connector rich. Command whitelist maintenance must track new UCSI opcodes.

## Test and Build Signals
Build requires `CONFIG_DEBUG_FS`. Runtime signals are the presence of per-device debugfs directories, successful writes to `command`, sensible `response` values for get commands, negative status propagation, and updated power-reading files after connector status events.
