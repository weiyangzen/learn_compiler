# Research: sources/linux/drivers/misc/mei/debugfs.c

## Purpose
This file provides debugfs observability and a fixed-address override control for MEI devices.

## Important APIs/Data Structures
Debugfs files include `meclients`, `active`, `devstate`, and `allow_fixed_address`. Show functions use `seq_file` and inspect `struct mei_device`, `struct mei_me_client`, and `struct mei_cl`. The writable bool is backed by `dev->allow_fixed_address` and sets `dev->override_fixed_address`.

## Control Flow
`mei_dbgfs_register()` creates a top-level directory and files. `meclients` takes `me_clients_rwsem`, prints firmware client properties and refcounts when enabled. `active` takes `device_lock` and prints active host clients and queue state. `devstate` prints device/HBM states, negotiated HBM feature bits, power-gating state, and PXP mode. Deregistration recursively removes the directory.

## Dependencies
It depends on `CONFIG_DEBUG_FS`, debugfs helpers, seq_file, MEI state string helpers, client reference helpers, and power-gating helpers.

## Integration Points
The MEI core calls register/deregister during device lifecycle. The information mirrors state maintained by `client.c`, HBM negotiation, and transport power management.

## Risks
Debugfs output is diagnostic and can race with state changes; locking narrows the window for client lists. The writable fixed-address override changes enumeration behavior and should be treated as a debug/testing knob.

## Test/Build Signals
With debugfs enabled, a MEI device should expose the four files. Reading them should not crash during normal operation, reset, or unload. Writing `allow_fixed_address` should flip the bool and mark override active.
