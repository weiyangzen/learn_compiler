# Research: sources/linux/drivers/bluetooth/btmrvl_debugfs.c

## Purpose
`btmrvl_debugfs.c` provides a debugfs control and status surface for the Marvell Bluetooth driver. It exposes power-save and host-sleep knobs that translate user writes into deferred driver commands handled by the main Marvell service thread.

## Important APIs/data structures
- `struct btmrvl_debugfs_data`: stores the created `config` and `status` debugfs directories.
- Writable file handlers:
  - `btmrvl_pscmd_write()/read()`
  - `btmrvl_hscmd_write()/read()`
  - `btmrvl_hscfgcmd_write()/read()`
- File operation tables:
  - `btmrvl_pscmd_fops`
  - `btmrvl_hscmd_fops`
  - `btmrvl_hscfgcmd_fops`
- Public lifecycle APIs:
  - `btmrvl_debugfs_init()`
  - `btmrvl_debugfs_remove()`

## Control flow
- `btmrvl_debugfs_init()` is called after the HCI device is registered.
- It checks `hdev->debugfs`, allocates `btmrvl_debugfs_data`, creates `config` and `status` subdirectories, then publishes:
  - direct scalar controls like `psmode`, `gpiogap`, `hsmode`,
  - command-trigger files like `pscmd`, `hscmd`, `hscfgcmd`,
  - read-only status files mirroring adapter state.
- Each writable command file:
  - parses a userspace integer with `kstrtol_from_user()`,
  - stores it into `priv->btmrvl_dev`,
  - if nonzero, calls `btmrvl_prepare_command()` and wakes `priv->main_thread.wait_q`.
- `btmrvl_debugfs_remove()` recursively removes the created directories and frees the private debugfs data object.

## Dependencies
- Kernel debugfs APIs.
- Marvell driver state from [`btmrvl_drv.h`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_drv.h:1).
- Control-plane helper `btmrvl_prepare_command()` from [`btmrvl_main.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_main.c:1).
- Bluetooth core for `struct hci_dev` and driver-private lookup.

## Integration points
- Compiled conditionally behind `CONFIG_DEBUG_FS` as declared in [`btmrvl_drv.h`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_drv.h:168).
- Initialized and torn down from [`btmrvl_main.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_main.c:713) during HCI device registration/removal.
- Uses `btmrvl_private`, `btmrvl_device`, and `btmrvl_adapter` fields as both configuration knobs and status mirrors.

## Risks
- Debugfs writes bypass higher-level policy and directly mutate driver state, so they can trigger timing-dependent host-sleep or power-save behavior.
- Commands are only queued by setting flags and waking the service thread; if the thread is blocked or the device is being removed, writes may race with teardown.
- There is no per-write capability validation beyond integer parsing; invalid values can still be stored in device fields and relied on later.
- The status/config split assumes `debugfs_remove_recursive()` is safe for the stored dentries even though both share the same subtree.

## Test/build signals
- Build signal: only active with `CONFIG_DEBUG_FS`.
- Runtime signals:
  - presence of `config/` and `status/` entries under the HCI debugfs node,
  - writes to `pscmd`, `hscmd`, and `hscfgcmd` waking the main thread and causing vendor command traffic,
  - status files reflecting updates in `adapter->psmode`, `ps_state`, `hs_state`, and `tx_dnld_rdy`.
- Failure indicators include allocation failures logged in `btmrvl_debugfs_init()` and missing debugfs nodes after registration.
